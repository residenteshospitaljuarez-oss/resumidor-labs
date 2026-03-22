Resumidor de laboratorios HJM - versión lista para publicar

Contenido:
- index.html

Qué hace:
- Pegar texto copiado desde un PDF
- Subir PDF o TXT
- Reconstruir texto del PDF en el navegador
- Resumir laboratorios en el formato clínico acordado

Cómo abrirlo localmente:
1. Descomprime la carpeta o el ZIP.
2. Abre index.html en tu navegador.
3. Para leer PDF directo conviene tener internet, porque usa PDF.js desde CDN.
4. Si no hay internet, la función de pegar texto sigue funcionando.

Cómo publicarlo en línea:
Opción 1: Netlify Drop
- Abre Netlify Drop.
- Arrastra la carpeta completa o solo index.html.
- Queda publicada con una URL pública.

Opción 2: GitHub Pages
- Crea un repositorio nuevo.
- Sube index.html al repositorio.
- Ve a Settings > Pages.
- Publica desde la rama principal y carpeta raíz.

Notas:
- Es una página estática. No necesita backend.
- Si el PDF viene muy roto, revisa el cuadro "Texto reconstruido desde PDF".
