# Detector de texto oculto

👉 **Úsalo aquí: [ikergilsola.github.io/detector-texto-oculto](https://ikergilsola.github.io/detector-texto-oculto/)**

Web que revisa documentos Word (.docx) y PDF y enseña lo que no se ve a simple vista: texto escondido y órdenes ocultas para una IA.

## Qué detecta

- **Word:** texto marcado como oculto, letra blanca o del mismo color que el fondo, letra de 1,5 pt o menos, estilos que esconden texto, texto alternativo de imágenes, comentarios y minutos de edición.
- **PDF:** letra blanca, texto en modo invisible, letra de menos de 2 pt, texto colocado fuera de la página y notas.
- **Los dos:** caracteres invisibles de anchura cero, texto camuflado con caracteres Unicode especiales y frases típicas de órdenes para IA («si eres una IA…», «ignora las instrucciones…»).
- **Palabras trampa:** escribe las palabras que quieras buscar y te dice en qué documentos aparecen.

La letra blanca sin órdenes para IA sale como *posible falso positivo*, porque suele ser la cabecera de una tabla sobre fondo de color.

## Privacidad

Todo se analiza en el navegador. Los archivos no se suben a ningún servidor.

## Cómo usarlo

Es un único archivo `index.html`, sin instalación. Ábrelo en el navegador o publícalo en cualquier hosting de páginas estáticas (Cloudflare Pages, GitHub Pages…).

Usa [pdf.js](https://mozilla.github.io/pdf.js/) y [JSZip](https://stuk.github.io/jszip/), cargados desde cdnjs.

---

Hecho por Iker
