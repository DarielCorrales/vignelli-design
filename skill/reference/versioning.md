# Versionado y deprecación

## El problema: un token es una API pública

En cuanto un token sale del sistema, alguien lo consume. `{color.action.primary}` está en 340 sitios que no controlas. Cambiarlo es publicar una versión nueva de una API, con las mismas obligaciones — solo que la mayoría de los equipos lo tratan como editar un archivo de configuración.

Todo lo que sigue parte de ahí: **semver no es burocracia importada de npm, es la única forma honesta de decirle a un consumidor cuánto le va a doler actualizar.**

## Semver aplicado a tokens

| Cambio | Versión | Por qué |
|---|---|---|
| Se elimina un token | **major** | Rompe a todo el que lo referencia |
| Se renombra un token | **major** | Eliminación + adición disfrazada |
| Cambia el *significado* del rol | **major** | `action.primary` pasa de "CTA" a "color de marca" |
| Un cambio de valor rompe contraste | **major** | Cambia el contrato de accesibilidad |
| Se añade un token | **minor** | Nadie lo consumía todavía |
| Se añade una variante o modo | **minor** | Aditivo |
| Cambia un valor manteniendo rol y cumplimiento | **patch** | Ajuste fino |
| Cambia `$description` | **patch** | No afecta a la resolución |

### La trampa del `patch`

Esta es la que se cuela en todos los sistemas:

> "Solo he oscurecido un poco el azul primario, es un patch."

Si ese azul pasaba AA sobre `surface.base` con 4.6:1 y ahora da 4.3:1, **no es un patch: es un major.** Has roto el contrato de accesibilidad de todo componente que ponga texto encima. El valor cambió poco; la garantía cambió del todo.

**Regla operativa: todo cambio de valor de color se audita antes de asignarle versión.** Si el cumplimiento WCAG cambia en cualquier par del sistema, es major. Con cooper-design disponible, es un `audit_system` antes y después, comparando fallos.

El mismo razonamiento aplica fuera del color: si `spacing.base` pasa de 4 a 8, todos los múltiplos se mueven — eso no es un patch aunque solo hayas tocado un número.

## Semver aplicado a componentes

| Cambio | Versión |
|---|---|
| Se elimina o renombra una prop | **major** |
| Una prop opcional pasa a obligatoria | **major** |
| Cambia el DOM de forma que rompe selectores o a11y | **major** |
| Se elimina una variante o un tamaño | **major** |
| Se añade una prop opcional | **minor** |
| Se añade variante, tamaño o estado | **minor** |
| Se corrige un bug sin cambiar la API | **patch** |
| Cambia el estilo interno sin cambiar la API ni la métrica | **patch** |

Zona gris honesta: **cambiar el aspecto sin cambiar la API**. Técnicamente es patch; en la práctica, si el botón crece 4px, rompe layouts ajustados a mano. Criterio: si cambian las **dimensiones externas** del componente, trátalo como minor y anúncialo. El consumidor no distingue entre "tu API cambió" y "mi pantalla se rompió".

## El ciclo de deprecación

Nunca se borra directamente. Tres fases, siempre:

```
1. ANUNCIAR  → el token sigue funcionando, se marca como deprecado
2. AVISAR    → funciona, pero emite warning en build/lint
3. ELIMINAR  → desaparece, en un major
```

### Duración mínima

| Cadencia de release | Mínimo entre anuncio y eliminación |
|---|---|
| Semanal | 2 meses |
| Quincenal | 1 trimestre |
| Mensual | 2 trimestres |

Y una regla que manda sobre la tabla: **mínimo dos versiones minor de convivencia.** Si un consumidor se salta una release, tiene que seguir teniendo una ventana para migrar.

### El registro de deprecación

En DTCG, con metadatos de extensión:

```json
{
  "color": {
    "brand": {
      "blue": {
        "$value": "#2563EB",
        "$type": "color",
        "$description": "DEPRECADO — usa color.action.primary",
        "$extensions": {
          "ds.deprecated": {
            "since": "2.4.0",
            "replacement": "{color.action.primary}",
            "removeIn": "3.0.0",
            "reason": "Primitivo expuesto sin rol semántico"
          }
        }
      }
    }
  }
}
```

**Sin `replacement` no hay deprecación, hay abandono.** Si no sabes por qué sustituirlo, el token no está listo para deprecarse — o lo que falta es diseñar el reemplazo primero.

`removeIn` es un compromiso público. Si llega la 3.0.0 y no lo eliminas, has enseñado al equipo que las fechas de deprecación son decorativas, y la próxima nadie migrará.

## Codemods: la obligación del que rompe

**Regla: ningún major sin ruta de migración.** Y la ruta tiene jerarquía:

1. **Codemod automático** — obligatorio si el cambio es mecánico (renombrados, sustituciones 1:1). No es opcional: si puedes escribirlo y no lo escribes, estás trasladando tu trabajo a N equipos.
2. **Guía de migración** — cuando el cambio requiere criterio (un token se parte en dos según el contexto de uso).
3. **Nada** — solo si el token no tuvo consumidores. Compruébalo, no lo supongas: si el motor de auditoría detecta huérfanos, úsalo.

Un renombrado masivo suele ser `sed` con revisión:

```bash
rg -l 'color\.brand\.blue' src/ | xargs sed -i '' 's/color\.brand\.blue/color.action.primary/g'
```

Para cambios con estructura (props de componentes en JSX/TSX), un codemod de AST con jscodeshift es lo correcto; el reemplazo textual genera falsos positivos en strings y comentarios.

## Changelog: agrupado por impacto

El changelog no es el `git log`. Nadie lee "actualizado tokens.json". El consumidor tiene una sola pregunta: **¿qué tengo que hacer yo?**

```markdown
## 3.0.0

### Requiere acción (breaking)
- `color.brand.blue` eliminado → usa `color.action.primary`.
  Codemod: `npx @ds/codemods v3-token-rename`
- `<Button variant="cta">` eliminado → usa `variant="primary"`.

### Mejoras sin acción
- Nuevo `color.feedback.info` para mensajes neutros.
- `<Select>` gana estado `loading`.

### Corregido
- `spacing.lg` daba 23px por redondeo; ahora 24px.
```

Tres bloques: **lo que te obliga a tocar código**, lo que ganas gratis, lo que se arregló. En ese orden, porque ese es el orden en que le importa al que lee.

## Antipatrones

- **Cambio silencioso de valor.** Se ajusta un color "porque se veía mejor" sin versión ni nota. Es la vía más rápida a que nadie confíe en el sistema.
- **El big-bang v2.** Se acumulan breaking changes durante un año y se sueltan juntos. Nadie migra: se quedan en la v1 para siempre y el equipo mantiene dos sistemas.
- **Deprecar sin reemplazo.** Convierte el warning en ruido que todo el mundo aprende a ignorar — y con él, todos los demás warnings.
- **`removeIn` que nunca llega.** Deprecaciones de hace tres años todavía vivas. El coste real no es el token muerto: es que las fechas dejan de significar nada.
- **Versionar el repo pero no los tokens.** El paquete va por la 4.2.0 y los tokens no declaran desde cuándo existe cada uno. Imposible saber qué versión mínima necesita un consumidor.
- **Major por conveniencia del mantenedor.** Romper porque "así queda más limpio" sin que ningún consumidor gane nada. El coste lo pagan otros; que la limpieza les sirva a ellos también.
