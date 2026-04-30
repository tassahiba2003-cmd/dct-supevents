## §8 — Interfaces & contrats d'API
> **Dernière mise à jour** : 30 avril 2026
...

## §8 — Interfaces & contrats d'API

### Tableau synoptique des endpoints REST

Tous les endpoints sont versionnés en `/api/v1/`[cite: 3].

| Méthode | Chemin | Description | Auth | Codes retour |
| :--- | :--- | :--- | :--- | :--- |
| **GET** | `/api/v1/events` | Catalogue des événements | Public | 200, 400 |
| **POST** | `/api/v1/events/{id}/tickets` | Réservation d'une place | JWT | 201, 409 |
| **POST** | `/api/v1/payments/webhook` | Webhook de confirmation Stripe | **HMAC** | 200, 401 |

### Conventions transverses
*   **Erreurs** : Format RFC 7807 (Problem Details)[cite: 3, 4].
*   **Rate limiting** : Géré via Redis pour protéger les pics de charge (ENF-01)[cite: 3, 4].

### Événements asynchrones

#### `ticket.confirmed`
Publié après confirmation du paiement pour déclencher l'envoi du billet[cite: 3].
*   **Producteur** : TicketService[cite: 3].
*   **Consommateur** : NotificationService[cite: 3].
*   **Garantie** : At-least-once avec idempotence via `ticketId`[cite: 4].