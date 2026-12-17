# Lista de compras

App web para el celular: lista de compras, recetas (foto, ingredientes, cantidades, porciones y pasos) y ayuda con IA.

- Al agregar una receta a la lista eliges las porciones y desmarcas lo que ya tienes en casa.
- IA (Gemini, plan gratis): agregar por texto libre, ordenar la lista por pasillo, importar recetas desde texto o foto, ideas de platos.
- Datos en la nube con Firebase (plan gratis), en el mismo proyecto que los juegos (`dungeon-in-one-card`) y con el mismo usuario y contraseña. Sin sesión, se guardan en el dispositivo.
- Se instala en la pantalla de inicio y abre sin conexión.

## Puesta en marcha

1. GitHub: Settings → Pages → Branch `main`, carpeta `/ (root)`.
2. Firebase (proyecto `dungeon-in-one-card`): si al entrar la app dice que la nube rechazó el acceso, pega `firestore.rules` en Firestore → Reglas. Cubre también el progreso de los juegos.
3. Gemini: crea una clave gratis en https://aistudio.google.com/apikey y pégala en Ajustes dentro de la app (queda solo en ese dispositivo).
