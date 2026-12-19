# El Escondite

Juego de objetos escondidos en habitaciones isométricas. Se instala en el celular como app (PWA) y funciona sin conexión.

- `index.html`: el juego completo.
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: lo que lo vuelve instalable y usable sin internet.
- `database.rules.json`: reglas de la tabla de récords compartida (Firebase Realtime Database).

Los récords compartidos se activan poniendo la URL de la base en la constante `RTDB` de `index.html`.
