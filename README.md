# Visor Web-ZIP

![Release](https://img.shields.io/github/v/release/visor-webzip/visor-webzip.github.io?label=version&sort=semver)

Versión actual: v3.7.5

Este proyecto permite mostrar contenidos web (eXeLearning, recursos IA, webs interactivas, etc.) empaquetados en un ZIP, sin tener que publicar en un hosting tradicional.

Este repositorio lo contiene todo:
- `gas/` contiene el backend de Google Apps Script.
- La web publica esta en la raiz del repositorio (GitHub Pages).

La solucion actual es:

- **Backend en Google Apps Script**: actua como proxy para descargar el ZIP y devolverlo al navegador.
- **Frontend en GitHub Pages**: descarga el ZIP, lo descomprime, guarda los archivos en el navegador (IndexedDB) y los sirve con Service Worker.

Enlaces:

- GitHub Pages: https://visor-webzip.github.io
- Repositorio: https://github.com/visor-webzip/visor-webzip.github.io
- Web App (Apps Script): (tu URL de despliegue)

## 1) Backend en Google Apps Script

### Pasos de despliegue

1. Entra en https://script.google.com y crea un nuevo proyecto.
2. Copia el contenido de `gas/Code.js` y pegalo en el editor.
3. Copia `gas/appsscript.json` en la vista de manifest.
4. Despliega como **Web app**:
   - Ejecutar como: **yo**
   - Quien tiene acceso: **Cualquiera**
5. Guarda la URL de despliegue (termina en `/exec`).

### Endpoints principales

- `?url=...&bundle=1`: devuelve el ZIP en base64 (solo para ZIPs pequenos/medianos).
- `?url=...&bundle=1&meta=1`: devuelve metadatos (`size`, `acceptRanges`, `name`) para descarga por trozos.
- `?url=...&bundle=1&part=N&chunkSize=...`: devuelve un trozo del ZIP (usa `Range`).
- `?url=...&json=1`: devuelve el `siteId` y el `indexPath` (legacy).

## 2) Frontend en GitHub Pages

1. Publica la raiz del repositorio en GitHub Pages.
2. Edita `config.js` y pega la URL de tu Web App.
3. Abre la pagina, pega el enlace al ZIP y se generara una URL fija con `?url=...`.
4. Al abrir esa URL, el navegador descarga el ZIP, lo guarda y muestra la web.

## Notas

- Para que el alumnado vea la web directamente en pantalla completa, comparte la URL con `&view=full`.

- Para **insertar el recurso en otra web (iframe)**, el visor incluye un modo `embed=1` que carga el material dentro de un iframe interno y envía la altura al contenedor mediante `postMessage` (autoajuste si la página permite scripts).

  - **Opción recomendada**: usar el botón **“Insertar en una web”** que aparece al generar el enlace (y también el icono equivalente en el gestor). Ese botón genera un código listo para copiar y pegar.
  - **Manual**: el modo embed se activa con:
    - `?url=...&embed=1`

  - **Ejemplo** (mínimo):

    ```html
    <iframe
      src="https://visor-webzip.github.io/?url=URL_DEL_ZIP_ENCODEADA&embed=1"
      style="width:100%;height:80vh;border:0"
      loading="lazy"
      allow="fullscreen"></iframe>
    ```

  - **Importante sobre iframes**:
    - En algunos navegadores/plataformas, un iframe de terceros puede limitar `IndexedDB`/service worker y la persistencia puede fallar (especialmente en entornos con privacidad estricta). En ese caso el visor mostrará un botón de **“Abrir en pestaña nueva”** como alternativa fiable.
    - Si la plataforma añade `sandbox` al iframe, puede romper scripts/navegación interna del recurso. Evítalo o configura permisos adecuados.

- El ZIP debe estar compartido publicamente (Drive con "Cualquiera con el enlace").
- El primer acceso descarga y descomprime el ZIP en el navegador.
- Para ZIPs grandes, el modo `bundle=1` en una sola respuesta puede fallar por el tamano del base64. La solucion es la **descarga por trozos** (`meta=1` + `part=`), ya incluida en `gas/Code.js` y con fallback automatico en el frontend.
- Si cambias el ZIP pero mantienes el mismo enlace, los alumnos deben volver a abrir la URL para actualizar el cache.
- El visor intenta detectar cambios en el ZIP (tamaño/ETag/fecha) y mostrará un aviso de “Nueva versión disponible” cuando sea posible.
- Si el ZIP contiene solo PDF:
  - con un unico PDF, se abre directamente;
  - con varios PDF, se genera un indice con lista lateral replegable.
- El indice/lateral del visor PDF usa el idioma activo de la interfaz (es, ca, gl, eu, en, de, it, fr, pt), incluyendo textos como el titulo de la lista y los botones de mostrar/ocultar.
- El visor incluye ajustes de visibilidad por fechas (inicio/fin) y permisos durante el acceso (compartir, insertar y descargar).
- El gestor de recursos permite revisar materiales guardados localmente, comprobar actualizaciones y forzar recarga del ZIP cuando haya cambios en la nube.

## Servicios externos

El visor no recoge datos personales ni estadísticas de uso. Se comunica con estos servicios:

| Servicio | Cuándo | Qué recibe |
|---|---|---|
| Servidor donde está el ZIP (Drive, GitHub, Dropbox, Nextcloud…) | Al abrir un recurso | La petición de descarga |
| `corsproxy.io` y, si falla, `cors.eu.org` | Si el servidor del ZIP no permite la descarga directa desde el navegador | La dirección del ZIP |
| Google Apps Script del autor (`gas/Code.js`) | Si fallan la descarga directa y los proxys anteriores; siempre con Box; para comprobar si hay versiones nuevas; para resolver los enlaces cortos antiguos (`?key=`) | La dirección del ZIP |
| Google Fonts | Al abrir la página | La petición de las tipografías |
| jsDelivr | Al abrir la página (fflate) y en los visores de documentos y de H5P | La petición de las bibliotecas |
| unpkg | En el visor de documentos (PDF) y en el de carpetas | La petición de las bibliotecas |
| `api.h5p.org` | Si un paquete H5P no incluye alguna de sus bibliotecas | El nombre de la biblioteca |

El motivo de cada decisión está en [`docs/adr/`](docs/adr/).

## Licencia, créditos y uso de IA

- Autoría: Juan José de Haro. Código con licencia [GNU AGPL v3](LICENSE).
- Uso de IA: creado con ayuda de inteligencia artificial, en el [nivel 4 del MIAE (cocreación)](https://jjdeharo.github.io/miae/es/?nivel=4). El autor ha dirigido el desarrollo, ha decidido las funciones y la interfaz, y ha probado cada versión con recursos reales en distintos navegadores antes de publicarla.
- Componentes de terceros: se detallan en la ventana «Créditos» del pie de la aplicación.
- Archivos de ejemplo: autoría y licencia en [`ejemplos/README.md`](ejemplos/README.md).
