# Lista de compras

App web para el celular: lista de compras, recetas (foto, ingredientes, cantidades, porciones y pasos) y ayuda con IA.

- Al agregar una receta a la lista eliges las porciones y desmarcas lo que ya tienes en casa.
- IA (Gemini, plan gratis): agregar por texto libre, ordenar la lista por pasillo, importar recetas desde texto o foto, ideas de platos.
- Datos en la nube con Firebase (plan gratis), con inicio de sesión de Google. Sin Firebase configurado, se guardan en el dispositivo.
- Se instala en la pantalla de inicio y abre sin conexión.

## Puesta en marcha

1. **Firebase** (console.firebase.google.com): crea un proyecto, agrega una app Web y copia su `firebaseConfig` en `config.js`.
2. En **Authentication > Método de acceso**, activa Google. En **Authentication > Configuración > Dominios autorizados**, agrega `maxodog.github.io`.
3. En **Firestore Database**, crea la base de datos y pega en **Reglas** el contenido de `firestore.rules`.
4. **Gemini**: crea una clave gratis en https://aistudio.google.com/apikey y pégala en Ajustes dentro de la app (queda solo en ese dispositivo).
