# Decisiones de arquitectura (ADR)

Cada archivo recoge una decisión que condiciona el trabajo futuro: por qué se
tomó, qué se descartó y qué consecuencias tiene. Sirven para que nadie las
deshaga después de buena fe, ni siquiera nosotros dentro de un año.

| Nº | Decisión | Estado |
|---|---|---|
| [1](0001-arquitectura.md) | Arquitectura: descarga en el navegador con proxy de respaldo | aceptada |
| [2](0002-sin-estadisticas.md) | Sin estadísticas de uso | aceptada |

Para añadir una, se copia [la plantilla](0000-plantilla.md) con el número
siguiente, o se ejecuta `nuevo-adr "Título"` desde la raíz del repositorio, y se
anota aquí. Una decisión que deje de valer no se borra: se marca como
«sustituida por» la nueva, para que quede el rastro.
