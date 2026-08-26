# Sistema de motion

cooper-design enumera motion en su inventario de tokens (`duration`, `cubicBezier`) pero no lo desarrolla. Es el pilar más flaco de la mayoría de los design systems: todo el mundo tiene escala de color y escala tipográfica, casi nadie tiene escala de movimiento — y sin ella cada componente inventa su duración.

## El principio: el movimiento comunica o sobra

Toda animación debe responder a una de estas tres preguntas. Si no responde a ninguna, elimínala.

| Función | Qué comunica | Ejemplo |
|---|---|---|
| **Origen** | De dónde viene esto | Un menú que se despliega desde su botón |
| **Relación** | Qué pertenece a qué | Una fila que se expande en su detalle |
| **Respuesta** | Te he oído | El hundimiento de un botón al pulsar |

El movimiento decorativo tiene un coste que no se ve en la demo: se paga en cada uso, todos los días, por usuarios que ya saben lo que va a pasar. Lo que en la primera exposición es agradable, en la número doscientos es una espera.

## Escala de duración

```json
{
  "duration": {
    "instant":   { "$value": "0ms",   "$type": "duration" },
    "fast":      { "$value": "120ms", "$type": "duration" },
    "base":      { "$value": "200ms", "$type": "duration" },
    "slow":      { "$value": "320ms", "$type": "duration" },
    "deliberate":{ "$value": "480ms", "$type": "duration" }
  }
}
```

**La duración se deriva del recorrido, no del gusto.** Un elemento que se mueve 8px y otro que cruza la pantalla no pueden durar lo mismo: el primero parece lento, el segundo brusco.

| Recorrido / superficie | Duración | Casos |
|---|---|---|
| Sin desplazamiento (color, opacidad) | `fast` | Hover, foco, cambio de estado |
| Pequeño (< 100px) o elemento pequeño | `fast`–`base` | Tooltip, checkbox, chip |
| Medio (100-400px) | `base` | Dropdown, popover, acordeón |
| Grande (> 400px) o pantalla completa | `slow` | Modal, hoja lateral, transición de ruta |
| Onboarding, celebración, primera vez | `deliberate` | Solo donde la atención es el objetivo |

Dos reglas que corrigen la mayoría de los sistemas de motion mal calibrados:

**Salir más rápido que entrar.** Entrar informa (el usuario necesita ver qué apareció); salir solo confirma algo ya decidido. Al cerrar, usa ~70% de la duración de apertura.

**Techo de 400ms en interacciones frecuentes.** Cualquier cosa que un usuario haga decenas de veces al día debe estar por debajo. `deliberate` es para lo que ocurre una vez.

## Conjunto de easings

```json
{
  "easing": {
    "standard":   { "$value": [0.2, 0, 0, 1],    "$type": "cubicBezier" },
    "decelerate": { "$value": [0, 0, 0, 1],      "$type": "cubicBezier" },
    "accelerate": { "$value": [0.3, 0, 1, 1],    "$type": "cubicBezier" },
    "emphasized": { "$value": [0.2, 0, 0, 1.2],  "$type": "cubicBezier" }
  }
}
```

| Easing | Cuándo | Por qué |
|---|---|---|
| `standard` | Movimiento dentro de la pantalla | Arranca y para con naturalidad |
| `decelerate` | Algo **entra** en escena | Llega rápido y se posa; el ojo lo alcanza |
| `accelerate` | Algo **sale** de escena | Se va acelerando; no exige seguimiento |
| `emphasized` | Confirmación, aparición destacada | Sobrepasa levemente y vuelve; da materialidad |

**`linear` solo para lo que no tiene inercia:** barras de progreso, spinners, cambios de opacidad puros. Un elemento que se desplaza en `linear` parece mecánico porque nada en el mundo físico se mueve así.

Emparejamiento por defecto: **entrar** = `decelerate`, **salir** = `accelerate`, **moverse** = `standard`.

## Tokens compuestos

Lo que consume el componente no es una duración suelta, sino la pareja:

```json
{
  "motion": {
    "enter": {
      "$type": "transition",
      "$value": { "duration": "{duration.base}", "timingFunction": "{easing.decelerate}" }
    },
    "exit": {
      "$type": "transition",
      "$value": { "duration": "{duration.fast}", "timingFunction": "{easing.accelerate}" }
    }
  }
}
```

Igual que en color, la capa semántica es la que se consume. Un componente que referencia `{duration.base}` suelta está usando un primitivo — el equivalente a poner `blue-500` en un botón.

## `prefers-reduced-motion`

**No significa "sin animación".** Significa sin **movimiento vestibular**: desplazamientos grandes, zooms, paralaje, rotaciones. Eliminar toda transición deja la interfaz saltando entre estados, que es peor para todo el mundo — incluida la persona que activó la preferencia.

La traducción correcta: **conserva la transición, quita el recorrido.**

| Normal | Con reduced-motion |
|---|---|
| Deslizar + fundido | Solo fundido |
| Escalar desde 0.9 | Solo fundido |
| Paralaje al scroll | Estático |
| Fundido de color | Igual, sin cambios |
| Spinner | Igual (es feedback, no decoración) |

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

Ese bloque es la red de seguridad global, no la solución. La solución por componente es sustituir `translate` por `opacity` manteniendo la duración: el cambio sigue siendo perceptible como cambio, sin desplazamiento.

Excepción: los indicadores de carga se conservan siempre. Sin ellos, la interfaz parece congelada.

## Rendimiento

Solo dos propiedades se animan sin coste de layout ni paint:

- `transform` (translate, scale, rotate)
- `opacity`

Todo lo demás — `width`, `height`, `top`, `left`, `margin`, `padding`, `box-shadow`, `filter` — fuerza recálculo en cada fotograma. En una lista larga o un móvil modesto, eso son fotogramas perdidos.

**Regla: animar cualquier otra propiedad es una decisión con coste, y se justifica.** Alternativas habituales: `scaleY` en vez de `height`, una capa con `opacity` en vez de `box-shadow`, `translate` en vez de `top/left`.

`will-change` solo sobre elementos que van a animarse de inmediato, y se retira al terminar. Dejarlo permanente reserva memoria de GPU por cada elemento.

## Antipatrones

- **Duraciones por gusto.** `250ms` aquí, `300ms` allá, `180ms` en el otro. Sin escala, el sistema no tiene ritmo.
- **La misma duración para todo.** El extremo opuesto: `200ms` para el tooltip y para el modal a pantalla completa. Uno de los dos está mal.
- **`linear` en desplazamientos.** Delata que nadie eligió el easing.
- **Animar layout.** `height: auto` animado es la causa número uno de acordeones que van a tirones.
- **Motion sin significado.** Que aparezca con rebote porque queda bien. Pasa la prueba de origen/relación/respuesta o se va.
- **Ignorar `prefers-reduced-motion`** — o aplicarlo como `animation: none` global, que produce una interfaz que parpadea entre estados.
- **Motion en primitivos.** Componentes referenciando `{duration.base}` en vez de `{motion.enter}`. La misma deuda que un hex suelto en un botón.
