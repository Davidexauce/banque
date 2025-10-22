# sum

- **Signature**: `sum(a: number, b: number): number`
- **Description**: Additionne deux nombres.
- **Entrées**: `a`, `b` (number)
- **Retour**: `number`
- **Erreurs**: Lance si les arguments ne sont pas numériques.

## Exemples
```ts
// JavaScript/TypeScript
function sum(a, b) { if (typeof a!=="number"||typeof b!=="number") throw new TypeError(); return a+b; }

sum(2, 3); // 5
```

## Bonnes pratiques
- Valider les entrées.
- Gérer la précision flottante si nécessaire.
