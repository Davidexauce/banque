# Utilisateurs API

- **Endpoint**: `GET /v1/utilisateurs`
- **Description**: Liste paginée des utilisateurs
- **Auth**: Bearer JWT

## Paramètres
- **Query**: `limit` (int, opt), `cursor` (string, opt)

## Réponses
- **200 OK**
```json
{
  "data": [{ "id": "u_123", "email": "alice@example.com" }],
  "nextCursor": "abc"
}
```

## Exemples
- cURL
```bash
curl -H "Authorization: Bearer $TOKEN" "https://api.exemple.com/v1/utilisateurs?limit=10"
```
- JavaScript
```javascript
const res = await fetch("https://api.exemple.com/v1/utilisateurs?limit=10", {
  headers: { Authorization: `Bearer ${token}` },
});
const { data } = await res.json();
```

---

- **Endpoint**: `POST /v1/utilisateurs`
- **Description**: Crée un utilisateur
- **Auth**: Bearer JWT

## Corps
```json
{ "email": "new@example.com", "name": "New" }
```

## Réponses
- **201 Created**
```json
{ "id": "u_456", "email": "new@example.com" }
```
