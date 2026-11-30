# Pulse Music 2.0
React + Vite + Lucide. Requiere Node.js 20.19+ o 22.12+.

1. `npm install`
2. `npm run dev`
3. Abre la URL que Vite muestra (normalmente http://localhost:5173).

`npm run build` genera dist. `npm run preview` permite revisar la compilación.

La biblioteca de archivos locales dura durante la sesión; no se suben archivos. Los enlaces de YouTube se guardan en localStorage. Los favoritos duran durante la sesión. Los controles inferiores son para audio local; YouTube utiliza su reproductor visible oficial. No incluye búsqueda mediante API: el filtro busca en la colección y el enlace externo abre YouTube. La reproducción requiere una red autorizada. No contiene mecanismos para evitar filtros de red. Error 153: verifica la integración en una red autorizada y no abras index.html directamente.
