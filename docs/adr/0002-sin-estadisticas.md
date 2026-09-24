# ADR 0002. Sin estadísticas de uso

- Estado: aceptada
- Fecha: 24-09-2026 (versión 3.7.4)

## Contexto

Desde marzo de 2026 el visor enviaba cada visita a un contador propio en bilateria.org (`track.php`). Con la visita iban la dirección de la página, la página de procedencia y los parámetros UTM. No usaba cookies ni guardaba la IP, y un aviso de privacidad del pie lo explicaba.

La evaluación con la rúbrica VCER de la guía «Vibe coding responsable» puntúa con 0 el punto de datos personales si el recurso lleva analítica, sea propia o ajena. Además, la dirección de la página contiene el enlace al recurso del docente, y la de procedencia puede delatar el aula virtual desde la que se abre.

## Decisión

Se retira toda la analítica: el código de `app.js`, las etiquetas `meta` de `index.html`, el aviso de privacidad del pie y la carpeta `analytics/`. En el pie, el enlace «Privacidad» se sustituye por «Créditos». La respuesta sobre privacidad de la ayuda describe ahora las comunicaciones reales del visor.

## Consecuencias

- Ya no hay cifras de uso del visor.
- Los archivos del contador siguen en el alojamiento de IONOS (`/app/estadistica/visor-webzip/`) y en el panel central de estadísticas. Retirarlos de allí es una tarea aparte.
