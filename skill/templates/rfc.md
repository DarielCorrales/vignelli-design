# RFC-[NNN] — [Título en una línea]

| | |
|---|---|
| **Estado** | Borrador · En revisión · Aceptado · Rechazado · Superado por RFC-NNN |
| **Autor** | [@usuario] |
| **Fecha** | [AAAA-MM-DD] |
| **Versión objetivo** | [X.Y.Z] |
| **Impacto** | major · minor · patch |

## Problema

[Qué no funciona hoy. En términos observables, no de solución. Si no puedes describir el problema sin nombrar tu solución, todavía no lo entiendes.]

**Evidencia:**

| Nivel | Dato | Fuente |
|---|---|---|
| medición / investigación / convención / preferencia | [el dato] | [enlace o referencia] |

[Si el nivel más alto que tienes es "preferencia", dilo aquí sin adornos. Una preferencia declarada es legítima; disfrazada de dato, no.]

## Alcance

**Afecta a:** [tokens, componentes, marcas y equipos concretos]
**No afecta a:** [lo que queda explícitamente fuera]

## Propuesta

[La solución. Con nombres de token, valores exactos y firmas de componente — no descripciones.]

```json
// antes / después
```

## Alternativas consideradas

| Alternativa | Por qué no |
|---|---|
| [Opción B] | [Motivo concreto] |
| No hacer nada | [Qué pasa si esto no se aprueba] |

[La fila "no hacer nada" es obligatoria. Si el coste de no actuar es bajo, quizá no haga falta el RFC.]

## Impacto en consumidores

- **Consumidores afectados:** [número, medido — no estimado]
- **¿Rompe?** Sí / No
- **Ruta de migración:** codemod · guía · ninguna (justifica)
- **Esfuerzo estimado por consumidor:** [minutos / horas]

## Verificación

- [ ] Auditoría de accesibilidad pasada en todas las marcas y modos afectados
- [ ] Sin regresión de contraste (`audit_system` antes/después)
- [ ] Presupuestos de longitud verificados con factor ×1.4 y CJK, si hay contenido
- [ ] Documentación y ejemplos actualizados
- [ ] Changelog redactado por impacto

## Plan de despliegue

| Fase | Versión | Fecha |
|---|---|---|
| Anuncio / deprecación | | |
| Warning en lint | | |
| Eliminación | | |

## Decisión

**Resultado:** [Aceptado / Rechazado] · **Fecha:** [AAAA-MM-DD] · **Decidido por:** [quién]

[Motivo de la decisión. Si se rechaza, qué haría falta para reconsiderarlo.]
