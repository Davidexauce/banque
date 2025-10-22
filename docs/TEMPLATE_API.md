# Nom de l’API

- **Endpoint**: `METHOD /v1/ressource`
- **Description**: Phrase courte expliquant le but.
- **Auth**: Aucune / API Key / OAuth2 / JWT
- **Permissions**: Rôles/Scopes requis

## Paramètres
- **Query**:
  - `limit` (integer, optionnel): Nombre d’éléments à retourner. Défaut: 20
  - ...
- **Path**:
  - `id` (string, requis): Identifiant de la ressource
- **Body** (JSON):
```json
{
  "champ": "valeur"
}
```

## Réponses
- **200 OK**
```json
{
  "data": [
    {
      "id": "...",
      "name": "..."
    }
  ]
}
```
- **4xx / 5xx**
```json
{
  "error": {
    "code": "not_found",
    "message": "Ressource introuvable"
  }
}
```

## Exemples d’utilisation
- cURL
```bash
curl -H "Authorization: Bearer <token>" \
  -X GET "https://api.exemple.com/v1/ressource?limit=10"
```
- JavaScript (fetch)
```javascript
const res = await fetch("https://api.exemple.com/v1/ressource?limit=10", {
  headers: { Authorization: `Bearer ${token}` },
});
const json = await res.json();
```

## Notes
- Pagination, limites de débit, idempotence, horodatage.
