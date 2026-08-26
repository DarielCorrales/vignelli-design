# Deprecación — `[nombre.del.token o <Componente>]`

| | |
|---|---|
| **Deprecado desde** | [X.Y.Z] |
| **Se elimina en** | [X.Y.Z] |
| **Fecha límite de migración** | [AAAA-MM-DD] |
| **Reemplazo** | `[nombre.del.reemplazo]` |
| **Consumidores afectados** | [número medido] |

> Sin reemplazo no hay deprecación: hay abandono. Si esta tabla no puede completarse, el elemento no está listo para deprecarse — falta diseñar su sustituto.

## Por qué

[Motivo concreto. "Limpieza" no es un motivo: di qué problema causa hoy o qué impide mañana.]

## Qué hacer

**Antes:**
```
[código actual]
```

**Después:**
```
[código nuevo]
```

### Migración automática

```bash
[comando del codemod]
```

[Si el cambio es mecánico y no hay codemod, explica por qué. Un renombrado 1:1 sin codemod traslada tu trabajo a N equipos.]

### Casos que el codemod no cubre

- [Caso que requiere criterio humano y cómo resolverlo]

## Equivalencia

| Aspecto | Antiguo | Nuevo | ¿Idéntico? |
|---|---|---|---|
| Valor resuelto | | | |
| Contraste (WCAG) | | | |
| Métricas externas | | | |

[Si algo cambia de verdad, esta tabla lo dice. Una deprecación que además cambia el valor son dos cambios, y hay que anunciarlos por separado.]

## Calendario

| Fase | Versión | Fecha | Qué ocurre |
|---|---|---|---|
| Anuncio | | | Sigue funcionando; aparece marcado como deprecado |
| Warning | | | Sigue funcionando; el lint avisa |
| Eliminación | | | Deja de existir |

**Contacto:** [@usuario o canal] · **Referencia:** [RFC-NNN]
