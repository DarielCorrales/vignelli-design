# Multi-marca — N marcas sobre un núcleo

## El principio: la capa semántica es el contrato

La arquitectura de tres capas de cooper-design (primitivos → semánticos → de componente) ya contiene la respuesta al multi-marca. No hace falta inventar nada nuevo:

```
Marca A:  blue-600  ─┐
Marca B:  green-700 ─┼─→ color.action.primary ──→ button.primary.bg
Marca C:  crimson-500┘        (idéntico)              (idéntico)
```

**Las marcas divergen en primitivos. La capa semántica es idéntica en todas.** Si `color.action.primary` existe en la marca A pero no en la B, no tienes multi-marca: tienes dos sistemas que comparten carpeta.

Esa es la regla dura de la que cuelga todo lo demás.

## Qué puede divergir y qué no

| Nunca diverge | Puede divergir |
|---|---|
| Nombres de rol semántico | Valores primitivos (hue, croma) |
| Contratos de componente (props, estados, variantes) | Familia tipográfica |
| Base de espaciado (4 u 8) | Radios de borde |
| Umbrales de accesibilidad | Estilo de elevación (sombra vs. luminosidad) |
| Nombres de breakpoint | Personalidad de motion (duraciones base) |
| Taxonomía de mensajes | Densidad por defecto |

Un caso límite frecuente: *"la marca B quiere botones cuadrados y la A redondeados"*. Eso es divergencia de primitivo (`radius.base`), legítima. Pero *"la marca B quiere un botón con un icono a la derecha que la A no tiene"* es divergencia de **contrato**, y eso no es tema: es una variante que debe existir en el sistema para todos, o no existir.

## El presupuesto de divergencia

La pregunta que nadie hace a tiempo: *¿en qué momento dejan de ser dos temas del mismo sistema y pasan a ser dos sistemas?*

Necesitas un número. Calcula:

```
divergencia = tokens_con_valor_distinto / tokens_semánticos_totales
```

| Divergencia | Lectura | Acción |
|---|---|---|
| < 15% | Temas del mismo sistema | Sigue así |
| 15-30% | Tensión sana | Revisa si algún primitivo debería ser semántico |
| 30-50% | Zona de alarma | Congela nuevas marcas hasta refactorizar el núcleo |
| > 50% | Son dos sistemas | Sepáralos y comparte solo la capa de primitivos |

El error caro es no medirlo: se llega al 60% marca a marca, cada paso justificado, y un día el "sistema compartido" tiene más `if` que tokens.

Ojo con el numerador: cuenta tokens **semánticos** con valor distinto, no primitivos. Que las marcas tengan azules distintos es el propósito del ejercicio. Que la marca B necesite `color.surface.sunken` y la A no, es lo que mide.

## Tres arquitecturas de tema

### 1. Tema como override (2-3 marcas, divergencia baja)

Un núcleo con la capa semántica completa, y por marca un archivo que reasigna solo lo que cambia.

```json
// core/semantic.json
{ "color": { "action": { "primary": { "$value": "{color.blue.600}" } } } }

// brands/acme/overrides.json
{ "color": { "action": { "primary": { "$value": "{color.crimson.500}" } } } }
```

Ventaja: mínima ceremonia, el diff entre marcas es legible de un vistazo.
Coste: no escala — con seis marcas nadie sabe qué hereda qué.

### 2. Tema como colección de modos (3-8 marcas, la opción por defecto)

Es el modelo de **Figma Variables**: una colección con un modo por marca, y cada token resuelve según el modo activo. Se mapea directo a CSS con atributos de datos:

```css
:root                    { --color-action-primary: #2563EB; }
[data-brand="acme"]      { --color-action-primary: #DC2626; }
[data-brand="globex"]    { --color-action-primary: #059669; }
```

Ventaja: es lo que Figma y Style Dictionary entienden de forma nativa, así que diseño y código comparten estructura. Marca × modo (claro/oscuro) es una matriz de dos ejes, no un árbol de herencia.
Coste: la matriz crece multiplicativamente. Seis marcas en dos modos son doce columnas que mantener.

### 3. Marca como paquete (>8 marcas, o marcas con dueños distintos)

Cada marca es un paquete versionado que depende del núcleo:

```
@ds/core        1.4.0
@ds/brand-acme  2.1.0  → depende de @ds/core ^1.4
@ds/brand-globex 1.0.3 → depende de @ds/core ^1.4
```

Ventaja: cada marca versiona a su ritmo y puede quedarse atrás sin bloquear a las demás. Imprescindible cuando las marcas pertenecen a equipos o clientes distintos (white-label).
Coste: infraestructura real — publicación, matriz de compatibilidad, y el riesgo de que una marca se quede tres majors atrás.

## Verificación: la matriz completa

**Cada marca × cada modo es una paleta independiente que debe pasar la auditoría completa.** Tres marcas en claro y oscuro son seis paletas, y seis oportunidades de que un contraste falle.

El fallo típico: se genera la marca A con WCAG garantizado por construcción, y para la B alguien "solo cambia el hue". Pero cambiar el tono a croma constante mueve la luminosidad — un amarillo y un azul con la misma lightness OKLCH no dan el mismo contraste contra blanco. La marca B falla AA y nadie lo mira porque "el sistema ya estaba validado".

Regla: **ninguna marca entra en producción sin su auditoría propia.** Si cooper-design está disponible, es `audit_system` por marca y modo, o `check_contrast` par a par.

Automatízalo: la matriz de N×2 auditorías es exactamente el tipo de comprobación que debe correr en CI, no en la cabeza de alguien.

## Antipatrones

- **`if (brand === 'acme')` dentro de un componente.** El componente no debe saber qué marca lo renderiza. Si lo sabe, la abstracción está rota y cada marca nueva toca todos los componentes.
- **Variantes de componente específicas de marca** (`button-acme-special`). O la variante es del sistema, o no existe.
- **Forkear la capa semántica.** El momento en que la marca B tiene su propio `semantic.json` completo en vez de overrides, el sistema compartido murió — solo que nadie firmó el acta.
- **Marca nueva sin presupuesto de divergencia medido.** Se acepta "solo necesita tres excepciones" sin comprobar cuántas excepciones acumulan ya las otras.
- **Un solo hue distinto como toda la diferenciación.** Si tus marcas se distinguen únicamente por el primario, no tienes marcas: tienes un producto con temas de color. Dilo en vez de fingir un problema de multi-marca.
