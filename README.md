# El Escondite

Juego de objetos escondidos en habitaciones isométricas. Se instala en el celular como app (PWA) y funciona sin conexión.

- `index.html`: el juego completo.
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: lo que lo vuelve instalable y usable sin internet.
- `firestore.rules`: reglas de la tabla de récords compartida (Firebase Firestore).

Los récords compartidos se activan completando `projectId` y `apiKey` en la constante `FB` de `index.html`.
