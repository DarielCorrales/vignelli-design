# Contenido como sistema

## El límite: forma, no redacción

Esta referencia **no enseña a escribir microcopy**. Eso es artesanía y se delega en las skills de copywriting del entorno.

Lo que sí es territorio del sistema: **la forma sistémica del contenido** — qué tipos de mensaje existen, dónde aparece cada uno, cuánto puede medir, y qué registro le corresponde a cada rol semántico. Es la diferencia entre *"escribe un buen mensaje de error"* (redacción) y *"todo error inline cabe en 120 caracteres y tiene tres partes obligatorias"* (sistema).

Sin esta capa, cada equipo inventa su taxonomía, el alemán rompe los botones y `Toast` se usa para cosas que exigen una decisión.

## Taxonomía: qué canal para qué mensaje

Dos ejes: **severidad** (qué tipo de información) × **canal** (dónde aparece). La matriz decide, no el gusto.

| | Inline | Toast | Modal | Página |
|---|---|---|---|---|
| **Error** | Validación de campo | Fallo de acción en segundo plano | Fallo destructivo o bloqueante | 404, 500, sin permiso |
| **Aviso** | Consecuencia de un campo | Estado degradado | Confirmación de acción irreversible | Mantenimiento |
| **Éxito** | Confirmación en el sitio | Acción completada | — | Fin de flujo |
| **Info** | Ayuda contextual | — | Cambio importante primera vez | Estado vacío |

Tres reglas que salen de la matriz:

**El error va donde se puede arreglar.** Un error de validación en un toast obliga al usuario a recordarlo mientras busca el campo. Va inline, junto al campo, y persiste hasta corregirse.

**El toast nunca lleva algo que exija decisión.** Desaparece. Si el usuario debe elegir, es modal o inline.

**El éxito modal casi nunca existe.** Bloquear la interfaz para decir "ha ido bien" penaliza el camino feliz. La excepción: fin de un flujo largo donde el siguiente paso no es obvio.

## El contrato del mensaje de error

Tres partes. Las tres obligatorias.

```
1. QUÉ pasó        — en términos del usuario, no del sistema
2. POR QUÉ         — la causa, si se conoce
3. QUÉ HACER       — la acción siguiente, concreta
```

| Mal | Bien |
|---|---|
| "Algo ha ido mal" | "No se pudo guardar el proyecto — se perdió la conexión. Los cambios están en local; reintenta cuando vuelvas a tener red." |
| "Error 422" | "El archivo supera los 10 MB. Comprímelo o divídelo en partes." |
| "Entrada no válida" | "El teléfono necesita prefijo de país, por ejemplo +34 600 000 000." |

Si la parte 3 no se puede escribir, **el problema no es de copy: es de producto.** Un error del que el usuario no puede salir es un callejón, y el sistema debe señalarlo como defecto en vez de maquillarlo con una frase amable.

El código de error puede aparecer, siempre **secundario** y para soporte — nunca como el mensaje.

## Presupuestos de longitud

Un componente que se rompe con texto largo no está terminado. El presupuesto es una propiedad del componente, igual que su altura.

| Componente | Presupuesto (es) | Comportamiento al exceder |
|---|---|---|
| Etiqueta de botón | 20 car. | No truncar — rediseñar la etiqueta |
| Chip / tag | 24 car. | Truncar con tooltip |
| Título de card | 60 car. | 2 líneas, luego elipsis |
| Error inline | 120 car. | Ajustar a varias líneas |
| Toast | 140 car. | Ajustar, máx. 3 líneas |
| Tooltip | 180 car. | Ajustar |
| Estado vacío | 240 car. | Ajustar |

**El botón nunca trunca.** Un botón que dice "Guardar y contin…" es un fallo de diseño, no de contenido. Si no cabe, la etiqueta está mal elegida.

## Expansión por idioma

El presupuesto se define en el idioma de origen y se verifica en el peor caso. Factores de expansión frente al español:

| Idioma | Factor | Sobre 20 car. |
|---|---|---|
| Alemán | ×1.35 | 27 |
| Finés | ×1.40 | 28 |
| Ruso | ×1.15 | 23 |
| Francés | ×1.15 | 23 |
| Inglés | ×0.85 | 17 |
| CJK | ×0.50 | 10 |

**Regla: el componente se prueba con el factor 1.4 y con CJK.** El primero revela desbordamientos; el segundo, layouts que dependían de que el texto ocupara espacio — un botón dimensionado por su etiqueta se ve raquítico en japonés.

Tres trampas de i18n que son responsabilidad del sistema:

- **Concatenación.** `"Se han borrado " + n + " elementos"` no traduce: el orden cambia y la pluralización de cada idioma es distinta. Usa cadenas con marcadores y reglas de plural (ICU MessageFormat).
- **Truncar como estrategia.** El alemán no cabe → elipsis. La traducción se vuelve inútil justo donde más se necesita.
- **Ancho fijo dimensionado por el idioma de origen.** El contenedor se calculó con la etiqueta en español y revienta en cuanto se traduce.

## Registro por rol semántico

El tono no es global: **cada rol semántico tiene su registro**, y la coherencia del sistema depende de mantenerlo.

| Rol | Registro | Nunca |
|---|---|---|
| `action.primary` | Directo, verbo en infinitivo | Preguntas, condicionales |
| `action.danger` | Explícito sobre la consecuencia | Eufemismos ("¿Continuar?") |
| `feedback.error` | Sereno, factual, accionable | Humor, disculpas, culpa al usuario |
| `feedback.warning` | Preciso sobre el riesgo | Alarmismo |
| `feedback.success` | Breve, confirmatorio | Celebración excesiva |
| `feedback.info` | Neutro, informativo | Vender, persuadir |

Dos reglas duras:

**Nada de humor en estados de error.** El usuario ha perdido trabajo; el chiste convierte la frustración en enfado. El error es el peor momento posible para tener personalidad.

**`action.danger` nombra la consecuencia.** No "¿Estás seguro?" sino "Borrar 47 archivos permanentemente". El botón dice lo que hace: "Borrar 47 archivos", no "Aceptar".

## Terminología: un concepto, una palabra

El equivalente en contenido de *un token por concepto*. Si el sistema llama "proyecto" a algo, no puede llamarlo "espacio de trabajo" en otra pantalla y "tablero" en una tercera.

Mantén un glosario con el mismo rigor que la lista de tokens: término canónico, definición, sinónimos prohibidos, traducción fijada por idioma. Es auditable — buscar los sinónimos prohibidos en el código y en las cadenas es una comprobación de CI.

## Antipatrones

- **"Algo ha ido mal."** No dice qué, ni por qué, ni qué hacer. Falla las tres partes del contrato.
- **Código de error como mensaje.** "Error 500" traslada al usuario un problema que no puede resolver.
- **Culpar al usuario.** "Has introducido un correo no válido" → "El correo necesita un @".
- **Truncar como estrategia de i18n.** Convierte la traducción en decoración.
- **Concatenar cadenas.** Rompe en cuanto el orden gramatical cambia.
- **Toast con decisión dentro.** El mensaje desaparece antes de que el usuario decida.
- **Terminología sin glosario.** Tres palabras para el mismo objeto, cada equipo con la suya.
- **Presupuesto de longitud sin verificar.** Definirlo en el Figma en español y no probarlo nunca en alemán.
