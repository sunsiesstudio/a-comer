# A comer

Tu nevera, tus recetas: qué hago con lo que tengo.

Web app de una sola página (Three.js), instalable en el móvil. Los datos se guardan en el navegador de cada persona.

## Guardar recetas desde redes y blogs

- **Android (Chrome):** instala la app ("Añadir a pantalla de inicio"). Desde Instagram, TikTok, YouTube o un blog: Compartir → A comer.
- **iPhone:** Safari no deja que una web app salga en el menú Compartir. Se usa un atajo:
  1. Abre Atajos → + → Añadir acción → "Abrir URL".
  2. En la URL escribe `https://sunsiesstudio.github.io/a-comer/?url=` y después añade la variable "Entrada del atajo".
  3. En los ajustes del atajo activa "Mostrar en la hoja de compartir" y acepta URLs y texto.
  4. Llámalo "Guardar en A comer".
- **En cualquier sitio:** copia el enlace y en A comer pulsa "+ Receta" → "Pegar".

La app abre la ficha de nueva receta con el enlace, la fuente detectada (Instagram, TikTok, YouTube, Pinterest o el blog) y el nombre si viene en lo compartido. La lectura automática de ingredientes llegará con un pequeño servidor más adelante.

## Archivos

- `index.html`: la app entera.
- `manifest.webmanifest`: nombre, iconos y "Compartir → A comer" (share target).
- `sw.js`: guarda la app para abrirla sin conexión.
- `icons/`: iconos de la app.
