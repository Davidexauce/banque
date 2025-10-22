# Button

- **Type**: React
- **Props**:
  - `variant` ("primary"|"secondary", opt): Style visuel
  - `disabled` (boolean, opt): Désactive le bouton
  - `onClick` (() => void, req): Gestionnaire de clic

## Exemples
```jsx
import { Button } from "@app/ui";

export function Example() {
  return (
    <>
      <Button variant="primary" onClick={() => alert("ok")}>Envoyer</Button>
      <Button variant="secondary" disabled>En cours…</Button>
    </>
  );
}
```

## A11y
- Utiliser `aria-busy` pour l’état loading.
- Focus visible, contraste suffisant.
