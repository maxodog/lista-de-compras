# Lista de compras — notas para Claude

- Max escribe en español; responder en español, corto.
- App de un solo `index.html` (JS inline, sin build) publicada con GitHub Pages desde `main`. Archivos: `config.js` (firebaseConfig o null), `sw.js` (sube `VERSION` en cada cambio), `manifest.webmanifest`, íconos, `firestore.rules`.
- Firebase: el mismo proyecto de los juegos (`dungeon-in-one-card`, ver D6 Crawler). Login usuario+contraseña con el mismo correo interno (`emailOf`, `@usuarios.dioc.juego`), así sirve la misma cuenta. No tocar el documento `users/{uid}` (es de los juegos).
- Datos: Firestore en `users/{uid}/compras-lista/{id}` y `users/{uid}/compras-recetas/{id}`; sin sesión o sin config, `localStorage` (`lc:list`, `lc:recipes`), que se sube al iniciar sesión.
  - Ítem: `{name, qty, unit, section, done, recipes[], created}`. Receta: `{name, desc, servings, photo (dataURL JPEG ≤720px), ingredients[{name,qty,unit}], steps[], created, updated}`.
  - Fotos en el documento porque Cloud Storage de Firebase exige plan pagado.
- IA: Gemini REST desde el navegador con la clave que el usuario pega en Ajustes (`lc:geminiKey`), modelo `gemini-flash-latest` con respaldo `gemini-flash-lite-latest`. Nada de API pagada.
- Probar en viewport 390×844 con Playwright (`/usr/bin/google-chrome`) antes de publicar.
