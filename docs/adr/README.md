# Decisiones de arquitectura (ADR)

Cada archivo recoge una decisión que condiciona el trabajo futuro: por qué se
tomó, qué se descartó y qué consecuencias tiene. Sirven para que nadie las
deshaga después de buena fe, ni siquiera nosotros dentro de un año.

| Nº | Decisión | Estado |
|---|---|---|
| [1](0001-arquitectura.md) | El visor descarga y sirve los recursos en el navegador, con proxys de respaldo | aceptado |
| [2](0002-sin-estadisticas.md) | El visor no recoge estadísticas de uso | aceptado |

Para añadir una, se copia [la plantilla](0000-plantilla.md) con el número
siguiente, o se ejecuta `nuevo-adr "Título"` desde la raíz del repositorio, y se
anota aquí. Una decisión que deje de valer no se borra: se marca como
«sustituida por» la nueva, para que quede el rastro.
