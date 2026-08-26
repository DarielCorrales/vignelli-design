# Densidad y responsive

## Densidad es una dimensión del sistema, no una prop

El error habitual: `<Table compact />`, y dentro del componente un puñado de condicionales. Se repite en `<List compact>`, `<Form compact>`, y a los seis meses cada componente interpreta "compacto" a su manera.

La densidad es una **dimensión transversal**, del mismo rango que el modo claro/oscuro. Se resuelve en la capa de tokens y los componentes no la conocen:

```css
:root,
[data-density="default"]     { --space-unit: 4px;  --control-height: 36px; }
[data-density="compact"]     { --space-unit: 3px;  --control-height: 28px; }
[data-density="comfortable"] { --space-unit: 5px;  --control-height: 44px; }
```

Un componente que lee `--control-height` funciona en las tres densidades sin saber que existen. Eso es lo que hace que añadir una cuarta densidad sea cambiar un archivo y no ciento veinte.

## Las tres densidades

| | Compacta | Por defecto | Cómoda |
|---|---|---|---|
| Altura de control | 28px | 36px | 44px |
| Multiplicador de espaciado | 0.75× | 1× | 1.25× |
| Interlineado de cuerpo | 1.4 | 1.5 | 1.6 |
| Uso | Tablas densas, herramientas de escritorio, paneles de datos | Aplicación general | Táctil, accesibilidad, marketing |

La escala tipográfica **no cambia** con la densidad. Reducir el tamaño de letra para meter más filas no es densidad: es empeorar la legibilidad. Lo que se comprime es el espacio alrededor del texto, no el texto.

## El suelo de accesibilidad

**El target táctil mínimo de 44×44px no se negocia, y la densidad no lo sobrescribe.**

Un control de 28px de alto en densidad compacta es legítimo *si* su área interactiva llega a 44px mediante padding invisible o pseudo-elemento:

```css
.control::after {
  content: '';
  position: absolute;
  inset: 50% 0 0 0;
  transform: translateY(-50%);
  min-height: 44px;
}
```

En entornos exclusivamente de ratón y teclado (una herramienta interna de escritorio), 28px es defendible. Pero es una **decisión declarada con su contexto**, no un descuido — y deja de serlo en cuanto la aplicación se abre en una tablet.

## Breakpoints: nombra la intención, no el dispositivo

```json
{
  "breakpoint": {
    "sm": { "$value": "480px",  "$type": "dimension" },
    "md": { "$value": "768px",  "$type": "dimension" },
    "lg": { "$value": "1024px", "$type": "dimension" },
    "xl": { "$value": "1440px", "$type": "dimension" }
  }
}
```

Nunca `mobile`, `tablet`, `desktop`. Un móvil apaisado mide más que un tablet en vertical, y un `@media (min-width: 768px) /* tablet */` que aplica a un teléfono grande es una mentira incrustada en el código. Los nombres neutros envejecen; los nombres de dispositivo caducan con el catálogo.

**Mobile-first, siempre `min-width`.** Los estilos base son los de la pantalla más pequeña y cada breakpoint añade. Mezclar `min-width` y `max-width` produce solapamientos que nadie consigue depurar.

## Fluido vs. escalonado

La regla que casi nadie aplica y ordena todo el asunto:

> **Tipografía fluida. Espaciado escalonado.**

**La tipografía** puede escalar de forma continua porque su lectura es continua. `clamp()` evita los saltos bruscos en los umbrales:

```css
/* mín 1rem · máx 1.5rem · escalando entre 480px y 1440px */
font-size: clamp(1rem, 0.833rem + 0.833vw, 1.5rem);
```

Derivación de la pendiente:

```
pendiente = (máx − mín) / (vw_máx − vw_mín)
         = (24 − 16) / (1440 − 480) = 0.00833 → 0.833vw
intersección = mín − pendiente × vw_mín = 16 − 0.00833 × 480 = 12px = 0.75rem
```

Comprobación obligatoria: el valor máximo debe alcanzarse **antes** del viewport más ancho previsto, o el texto seguirá creciendo en monitores grandes. Y el mínimo nunca por debajo de 16px en texto de cuerpo — por debajo, iOS hace zoom al enfocar un input.

**El espaciado no debe ser fluido.** Un espaciado continuo rompe el ritmo vertical: los múltiplos de la base dejan de ser múltiplos y aparecen valores como 13.7px. Se pierde exactamente la propiedad que hace útil una escala de espaciado. Escalona por breakpoint:

```css
:root            { --space-section: 48px; }
@media (min-width: 1024px) { :root { --space-section: 80px; } }
```

## Qué cambia y qué no por breakpoint

| Cambia | No cambia |
|---|---|
| Base de la escala tipográfica | Razón de la escala tipográfica |
| Espaciado de sección y layout | Base de espaciado (4 u 8) |
| Columnas de rejilla | Roles de color |
| Densidad por defecto | Radios de borde |
| Visibilidad de componentes | Contratos de componente |

La razón de la escala tipográfica **nunca** cambia por breakpoint. Si en móvil usas 1.2 y en escritorio 1.333, las jerarquías se reordenan entre tamaños de pantalla y el mismo contenido comunica cosas distintas. Cambia la base; conserva la razón.

## Antipatrones

- **Densidad como clase en `<body>` con overrides ad hoc.** Funciona hasta el primer componente que se olvidó, y entonces conviven dos densidades en la misma pantalla.
- **Reducir el tamaño de fuente para "aumentar densidad".** Eso es empeorar la legibilidad, y suele romper el mínimo de 16px.
- **Fluido en todo.** `clamp()` en espaciados, radios y bordes. Se pierde el ritmo y se gana un sistema imposible de auditar: ningún valor coincide con la escala.
- **Breakpoints con nombre de dispositivo.** `--tablet` aplicándose a un móvil apaisado.
- **Mezclar `min-width` y `max-width`.** Solapamientos de un píxel que aparecen solo en tamaños concretos.
- **Densidad compacta ignorando el target táctil.** 28px de alto sin área ampliada, en una aplicación que alguien abrirá en una tablet.
- **Un breakpoint por cada ajuste.** Siete breakpoints porque un componente concreto se rompía. Ese componente necesita un `container query`, no un breakpoint global.
