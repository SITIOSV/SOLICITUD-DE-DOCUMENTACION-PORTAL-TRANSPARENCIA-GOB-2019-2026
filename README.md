# Solicitud de información al IAIP (generador de PDF)

Dos páginas web de un solo archivo que replican el formulario oficial "Solicitud de información" del IAIP y lo descargan como PDF A4.

| Archivo | Para qué sirve |
|---|---|
| `index2.html` | Viene con tu nombre y 9 solicitudes modelo (ANDA, ANSP, AAC, AMP, BCR, MINSAL, MINED, Justicia, CECOT). Elige una en "Elegir solicitud modelo" y se llenan institución, oficial, correo, consulta y razón. |
| `index.html` | Todo vacío; es la página principal. En la sección "1. Solicitante" tiene un botón que, con doble clic, abre `index2.html`. Solo ofrece un directorio opcional con los oficiales de información de ANDA, ANSP, AAC, AMP y BCR. |

## Contenido del PDF

- Página 1: datos del solicitante, datos estadísticos y medio de notificación.
- Página 2: información que solicita, medio de entrega, firma, recuadro del oficial del IAIP y "Recuerde".
- Página 3: hoja de la Parte II del docente (5 preguntas).
- Página 4 (solo si subes imagen): captura de evidencia del portal.

Cada página se convierte por separado, así que ningún bloque se corta entre hojas.

## Uso local

1. Abre el archivo con doble clic en Chrome, Edge o Firefox (necesita internet para cargar html2canvas y jsPDF desde cdnjs).
2. Completa los datos del solicitante (documento, edad, departamento, municipio, nivel educativo).
3. Pulsa **Instrucciones para entrar al portal y hacer la captura**, haz la captura y súbela en la sección 5.
4. Pulsa **Descargar PDF**.

## Despliegue

**GitHub Pages:** sube `index.html`, `index2.html` y este README a la raíz de un repositorio (los dos HTML deben quedar en la misma carpeta), activa *Settings → Pages* con la rama `main` y carpeta `/ (root)`, y abre `https://TU-USUARIO.github.io/REPO/`.

**Firebase Hosting:** `firebase init hosting` (public directory `.`), luego `firebase deploy`.

**Cualquier hosting estático:** sube los HTML a la raíz; no hay backend ni base de datos.

## Notas

- Las solicitudes de MINSAL, MINED, Justicia y Gobierno no traen oficial ni correo porque no estaban en la lista del docente: complétalos antes de descargar.
- Para trabajar sin internet, descarga `html2canvas.min.js` (1.4.1) y `jspdf.umd.min.js` (2.5.1) y apunta las etiquetas `<script>` a los archivos locales.
- Verifica que la consulta no sea de alcaldías, que el rango sea 2024 o anterior y que no pida opiniones.
