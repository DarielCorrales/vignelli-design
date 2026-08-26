# vignelli-design

> La disciplina de sostener un sistema — multi-marca, versionado, gobernanza y conformidad para design systems que ya existen.

**vignelli-design** es una Claude Skill que gobierna lo que pasa *después* de que un design system existe. Inspirada en Massimo Vignelli y en el *NYCTA Graphics Standards Manual* (1970), el documento fundacional de la gobernanza de sistemas: un manual escrito para que gente que su autor nunca conocería aplicara el sistema sin traicionarlo.

Es la skill hermana de [**cooper-design**](https://github.com/DarielCorrales/cooper-design). Cooper **funda** el sistema; Vignelli lo **opera** en el tiempo.

## La premisa

Ningún design system falla en el lanzamiento. Todos fallan por erosión.

Cada sprint alguien escribe `#3B82F6` en vez de `{color.action.primary}`. Cada trimestre llega una marca que "solo necesita un par de excepciones". Ninguna decisión es incorrecta por sí sola; sumadas, en dieciocho meses el sistema es un fósil que el producto rodea.

**El sistema no se mantiene solo, y la buena voluntad no es un mecanismo.** Todo lo que dependa de que alguien se acuerde ya ha fallado.

## Qué cubre

| Referencia | Qué resuelve |
|---|---|
| `multi-brand.md` | N marcas sobre un núcleo, **presupuesto de divergencia** con umbrales, tres arquitecturas de tema |
| `versioning.md` | Semver de tokens y componentes, ciclo de deprecación, codemods, changelog por impacto |
| `governance.md` | Modelos de decisión por tamaño, disparador de RFC, niveles de evidencia, métricas de adopción, madurez |
| `conformance.md` | Deriva en código/diseño/docs, auditoría de **uso** (≠ auditoría de sistema), guardarraíles con caducidad |
| `motion-system.md` | Escala de duración derivada del recorrido, easings semánticos, `prefers-reduced-motion` bien entendido |
| `density-responsive.md` | Densidad como dimensión de token, breakpoints por intención, tipografía fluida y espaciado escalonado |
| `content-system.md` | Taxonomía de mensajes, contrato de error de tres partes, presupuestos de longitud, expansión por idioma |

Más plantillas de RFC, aviso de deprecación y guía de migración.

## Algunas reglas que impone

- **Un cambio de valor que rompe contraste es `major`, no `patch`.** El píxel cambió poco; la garantía cambió del todo.
- **Sin `replacement` no hay deprecación, hay abandono.**
- **Toda excepción caduca.** Un escape hatch sin fecha es una decisión permanente disfrazada de temporal.
- **Los literales sin token equivalente no son infracciones, son huecos del sistema.** Contarlos como fallo castiga al producto por una carencia que no es suya.
- **Tipografía fluida, espaciado escalonado.** El espaciado fluido rompe el ritmo vertical.
- **El botón nunca trunca.** Si la etiqueta no cabe en alemán, la etiqueta está mal elegida.

## Instalación

Copia la carpeta `skill/` a tu directorio de skills:

```bash
cp -R skill ~/.claude/skills/vignelli-design
```

Funciona sola, pero rinde más junto a [cooper-design](https://github.com/DarielCorrales/cooper-design) y su servidor MCP: Vignelli decide *qué* auditar y *con qué criterio*; el motor de cooper-design *lo computa* (`audit_system`, `check_contrast`, `generate_tokens`).

## Relación con cooper-design

Comparten el sustrato de tokens en tres capas del W3C DTCG. **Ese sustrato es propiedad de cooper-design** — vignelli-design lo cita y construye encima, nunca lo redefine.

| Pregunta | Skill |
|---|---|
| ¿Qué escala tipográfica? ¿Pasa AA? ¿Cómo genero la paleta? | cooper-design |
| ¿Cómo meto la segunda marca? ¿Cómo deprecio esto? ¿Dónde derivó el producto? | vignelli-design |

## Límites

No funda sistemas — si no hay tokens todavía, el trabajo es de cooper-design. No escribe el copy, no hace la investigación y no juzga la estética: gobierna la *forma sistémica* de esas disciplinas y delega la artesanía.

Y no convierte el proceso en el producto. Un sistema con RFC, comité y siete plantillas pero sin adopción ha fracasado igual que uno sin ninguna regla.

## Licencia

MIT — ver [`LICENSE`](LICENSE).
