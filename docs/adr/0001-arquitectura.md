# ADR 0001. Arquitectura: descarga en el navegador con proxy de respaldo

- Estado: aceptada
- Fecha: 24-09-2026. Redactada después de las decisiones, a partir del código de la versión 3.7.4 y del historial del repositorio.

## Contexto

El profesorado necesita compartir webs empaquetadas (eXeLearning, H5P, SCORM, carpetas, documentos) sin contratar un alojamiento. El archivo ya está en su nube (Drive, Dropbox, GitHub, Nextcloud…) con un enlace público. El navegador no puede descargarlo directamente de muchos de esos servicios por la política CORS.

## Decisión

1. **Todo ocurre en el navegador.** El visor descarga el ZIP, lo descomprime con fflate, guarda los archivos en IndexedDB y los sirve con un Service Worker (`sw.js`). No hay servidor propio que guarde recursos ni datos de quien los usa.
2. **La descarga intenta primero la vía más directa** (`downloads.js`): el enlace público; si CORS lo impide, los proxys públicos `corsproxy.io` y `cors.eu.org`; y, si fallan, el Google Apps Script del autor (`gas/Code.js`), que descarga por trozos con HTTP Range. Box pasa siempre por Apps Script.
3. **El enlace para compartir es autocontenido** desde la versión 3.7.0: la dirección del ZIP va comprimida en el propio enlace (`?d=`). Los enlaces cortos antiguos (`?key=`) se siguen resolviendo mediante Apps Script, en `shortlinks.json` de Drive, para no romper lo ya compartido.
4. **El Apps Script del autor solo atiende al sitio oficial.** `config.js` lo desactiva en cualquier otro dominio y pide a quien publique una copia que despliegue el suyo, para no consumir la cuota de Google del autor.
5. **Las bibliotecas de los visores se cargan de CDN** (jsDelivr, unpkg) en el momento de usarlas, y la tipografía, de Google Fonts. Así el repositorio no incluye código de terceros, salvo `qrcode-generator.js`.

## Consecuencias

- Los recursos quedan en el navegador de cada persona. Si se borran los datos del navegador, hay que volver a descargarlos.
- La dirección del ZIP puede pasar por los proxys públicos o por Google. El archivo ya es público, así que no debe contener datos personales. Se declara en la ayuda y en el README.
- Si caen los CDN o los proxys, fallan las funciones que dependen de ellos. La lista completa está en el apartado «Servicios externos» del README.
