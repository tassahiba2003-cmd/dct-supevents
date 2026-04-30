
## §7 — Conception détaillée par module
> **Dernière mise à jour** : 30 avril 2026
...
# TP — §7 Conception détaillée par module

*Conversion depuis `tp-1.pdf`.*

---

## §7 — Conception détaillée par module

Cette section présente la conception interne de trois modules critiques de SupEvents. Chaque fiche est conçue pour permettre à un développeur de démarrer l’implémentation sans ambiguïté en définissant les responsabilités, les contrats et la gestion des erreurs.

### §7.1 — TicketModule

#### 1. Responsabilité

Le TicketModule est responsable de l’allocation sécurisée des places sur une jauge limitée, de la gestion de la machine à états des billets (réservé, confirmé, annulé) et de la génération des preuves d’accès (QR Code).

#### 2. Contrat d’interface

**Endpoints REST exposés** (alignés §8) :

- `POST /api/v1/events/{id}/tickets` : Réservation d’une place (201, 400, 409).
- `GET /api/v1/tickets/{id}` : Consultation du statut et accès au billet (200, 404).

**Événements publiés** (RabbitMQ) :

- `ticket.reserved` (Topic : `tickets.events.v1`).
- `ticket.confirmed` (Topic : `tickets.events.v1`).

**Événements consommés** (RabbitMQ) :

- `payment.captured` : Provoque le passage du ticket au statut CONFIRMED.
- `payment.failed` : Provoque l’annulation de la réservation et la libération de la jauge.

**Appels sortants** :

- S3 (HTTPS) : Stockage et récupération des billets PDF/QR Codes.

#### 3. Diagramme d’états

```mermaid
stateDiagram-v2
    [*] --> PENDING : Réservation créée
    PENDING --> CONFIRMED : payment.captured reçu
    PENDING --> CANCELLED : payment.failed ou expiration (10 min)
    CONFIRMED --> USED : Scan du QR Code à l’entrée
    CONFIRMED --> CANCELLED : event.cancelled (remboursement)
    CANCELLED --> [*]
```

#### 4. Algorithme : Gestion de la concurrence sur la jauge

Le module utilise un verrouillage optimiste pour garantir l’intégrité de la jauge sans bloquer les performances de la base de données.

```
fonction reserverTicket(eventId, userId):
  # 1. Vérification de la jauge en lecture seule
  jauge = database.getJauge(eventId)
  si jauge.placesRestantes <= 0:
      lever ConflictError("EVENT_FULL")

  # 2. Tentative de réservation avec versioning (Optimistic Lock)
  succes = database.execute("""
  UPDATE event_jauges
  SET placesRestantes = placesRestantes - 1, version = version + 1
  WHERE event_id = :eventId AND version = :currentVersion AND placesRestantes > 0
  """, eventId, jauge.version)

  si non succes:
      # Concurrence détectée : une autre personne a pris la place entre-temps
      reessayer(max_attempts=3) sinon lever ConflictError("CONCURRENT_UPDATE")

  # 3. Création du ticket au statut PENDING
  ticket = Ticket.create(eventId, userId, status="PENDING")
  retourner ticket
```

#### 5. Gestion des erreurs

| Code interne | Cause | Comportement | Code HTTP |
| --- | --- | --- | --- |
| EVENT_FULL | Plus de places disponibles | Annulation de la transaction et alerte client | 409 Conflict |
| CONCURRENT_UPDATE | Concurrence sur la dernière place | Échec après épuisement des retries internes | 409 Conflict |
| TICKET_NOT_FOUND | ID de ticket invalide | Message d’erreur standard | 404 Not Found |
| S3_STORAGE_FAIL | Échec dépôt QR Code | Notification admin, ticket conservé | 502 Bad Gateway |

#### 6. Cas limites

- **Double-clic sur « S’inscrire »**  
  - *Description* : L’utilisateur clique deux fois rapidement avant la fin de la requête.  
  - *Décision retenue* : Utilisation d’une clé d’idempotence basée sur `userId` + `eventId` pour ignorer la seconde requête.

- **Annulation après paiement capturé**  
  - *Description* : L’événement est annulé alors que le paiement est déjà validé.  
  - *Décision retenue* : Passage automatique au statut CANCELLED et déclenchement d’un événement `refund.requested` vers le PaymentModule.

---

### §7.2 — NotificationModule

#### 1. Responsabilité

Le NotificationModule assure l’envoi multi-canal des communications (email, notifications in-app) en utilisant des templates et un traitement asynchrone pour ne pas ralentir le flux principal.

#### 2. Contrat d’interface

**Événements consommés** (RabbitMQ) :

- `ticket.confirmed` : Envoi du mail de confirmation avec le billet.
- `event.cancelled` : Alerte immédiate des participants par mail.

**Appels sortants** :

- SendGrid (HTTPS) : API d’expédition d’emails transactionnels.

#### 3. Architecture interne

Le module suit une architecture hexagonale pour isoler la logique des templates du fournisseur d’email (SendGrid).

#### 4. Algorithme : Stratégie de Retry avec Dead Letter Queue (DLQ)

En cas d’échec du service tiers (SendGrid), le module applique une stratégie de résilience.

```mermaid
flowchart TD
    A[Message Reçu] --> B{Appel SendGrid}
    B -- Succès --> C[Acquittement message]
    B -- Échec Temporaire --> D{Nombre retries < 5?}
    D -- Oui --> E[Réinsérer avec délai croissant]
    D -- Non --> F[Envoyer vers Dead Letter Queue - DLQ]
    F --> G[Alerte équipe Ops]
```

#### 5. Gestion des erreurs

| Code interne | Cause | Comportement | Code HTTP |
| --- | --- | --- | --- |
| TEMPLATE_NOT_FOUND | ID de template inexistant | Log erreur critique, arrêt envoi | N/A (Async) |
| PROVIDER_DOWN | SendGrid indisponible | Mise en file d’attente (Retry) | N/A (Async) |
| INVALID_EMAIL | Format email rejeté | Abandon du message et log | N/A (Async) |
| USER_PREF_DENY | Désinscription utilisateur | Blocage de l’envoi | N/A (Async) |

#### 6. Cas limites

- **Utilisateur sans email dans le SSO**  
  - *Description* : Un utilisateur OIDC n’a pas d’adresse email valide renseignée.  
  - *Décision retenue* : Log de l’erreur et affichage d’une notification in-app uniquement au prochain login.

- **SendGrid indisponible de manière prolongée**  
  - *Description* : Le stock de messages en retry sature la mémoire.  
  - *Décision retenue* : Bascule automatique vers la DLQ après 5 tentatives pour préserver les ressources du broker.

---

### §7.3 — AuthModule

#### 1. Responsabilité

L’AuthModule gère l’authentification déléguée OIDC via le SSO école, le provisioning automatique des comptes locaux et la gestion des rôles applicatifs.

#### 2. Contrat d’interface

**Endpoints REST exposés** :

- `GET /api/v1/auth/callback` : Réception du code OIDC et échange contre JWT (200, 401).
- `POST /api/v1/auth/refresh` : Renouvellement du token de session (200, 403).

**Appels sortants** :

- OIDC Provider (HTTPS) : SSO institutionnel pour la validation d’identité.

#### 3. Algorithme : Flow OIDC et Provisioning

```
fonction handleSSOCallback(code, state):
  # 1. Validation du state (anti-CSRF)
  si non validation(state): lever SecurityError()

  # 2. Échange du code contre ID_Token et Access_Token auprès du SSO
  tokens = ssoClient.exchangeCode(code)
  userProfile = oidc.decode(tokens.id_token)

  # 3. Provisioning automatique (Cas limite)
  user = userRepository.findByEmail(userProfile.email)
  si non user:
      user = userRepository.create(userProfile, role="STUDENT")

  # 4. Génération du JWT applicatif
  appToken = jwt.sign({userId: user.id, role: user.role})
  retourner appToken
```

#### 4. Gestion des erreurs

| Code interne | Cause | Comportement | Code HTTP |
| --- | --- | --- | --- |
| OIDC_AUTH_FAIL | Credentials SSO invalides | Redirection vers page login | 401 Unauthorized |
| INVALID_STATE | Attaque CSRF suspectée | Blocage immédiat de la requête | 403 Forbidden |
| PROVISIONING_ERROR | Échec création compte local | Log erreur, accès refusé | 500 Error |
| TOKEN_EXPIRED | JWT expiré | Demande de refresh ou re-login | 401 Unauthorized |

#### 5. Cas limites

- **Token JWT révoqué côté SSO mais valide localement**  
  - *Décision retenue* : Durée de vie courte des JWT applicatifs (15 min) + vérification systématique du `refresh_token` à chaque cycle.

- **Utilisateur inconnu se connectant via le SSO**  
  - *Décision retenue* : Provisioning automatique au premier login réussi avec attribution par défaut du rôle STUDENT.
