# Gobernanza — quién decide, con qué evidencia, y cómo se mide

## Modelos de decisión

No hay un modelo correcto: hay uno que corresponde al tamaño y la madurez del equipo. Elegir el de una organización más grande de la que tienes es la causa más común de que un design system se perciba como burocracia.

### Centralizado — un equipo dueño

Un equipo de DS decide y construye; los productos consumen y piden.

- **Cuándo:** menos de ~30 consumidores, o sistema en su primer año.
- **Fuerza:** coherencia máxima, decisiones rápidas.
- **Fallo característico:** el equipo de DS se convierte en cuello de botella y los productos empiezan a construir en paralelo "mientras tanto". Ese "mientras tanto" no vuelve nunca.
- **Señal de que se te quedó pequeño:** la cola de peticiones crece más rápido de lo que la vacías durante dos trimestres seguidos.

### Federado — un núcleo con contribuyentes designados

El equipo de DS mantiene el núcleo y revisa; personas concretas de cada producto tienen derecho a contribuir.

- **Cuándo:** 30-150 consumidores. Es el modelo por defecto de un sistema maduro.
- **Fuerza:** escala sin perder revisión; los contribuyentes traen problemas reales.
- **Fallo característico:** contribuyentes nombrados pero sin tiempo asignado. La federación sobre papel es centralización con más reuniones.
- **Requisito no negociable:** el tiempo de contribución sale del presupuesto del producto, explícitamente.

### Abierto — cualquiera propone, el núcleo cura

Cualquier persona abre un PR; un grupo pequeño mantiene el criterio.

- **Cuándo:** >150 consumidores, cultura de code review fuerte, sistema estable.
- **Fuerza:** cobertura de casos que el núcleo nunca vería.
- **Fallo característico:** deriva por acumulación de aportaciones razonables. Cada PR tiene sentido; el conjunto pierde coherencia.
- **Requisito no negociable:** criterio escrito y público. Sin él, la revisión se percibe como arbitraria y los contribuyentes se van.

## Cuándo hace falta un RFC

El proceso solo se justifica donde el coste de equivocarse es alto. Ser exigente con esto es lo que evita que la gobernanza se convierta en el producto.

| Cambio | Proceso |
|---|---|
| Token semántico nuevo | **RFC** |
| Eliminar o renombrar token | **RFC** |
| Componente nuevo | **RFC** |
| Cambiar la arquitectura de capas | **RFC** |
| Marca nueva | **RFC** |
| Variante o tamaño en componente existente | PR con revisión |
| Primitivo nuevo dentro de una escala existente | PR con revisión |
| Corrección de bug | PR |
| Documentación | PR |

La prueba: **¿este cambio es difícil de revertir, o afecta a consumidores que no están en la conversación?** Si ambas son no, es un PR.

Plantilla en `templates/rfc.md`.

## Evidencia: declara en qué te apoyas

Toda decisión de sistema se apoya en algo. El problema no es apoyarse en preferencia — a veces es lo único que hay — sino **no decir que es preferencia**.

Cuatro niveles, de más a menos fuerte:

| Nivel | Qué es | Ejemplo |
|---|---|---|
| **Medición** | Dato del propio producto o cálculo verificable | "El 78% de los usos de `Button` son `primary`" · "Este par da 3.9:1" |
| **Investigación** | Estudio con usuarios, propio o publicado | "En pruebas de usabilidad, 4 de 6 no vieron el estado deshabilitado" |
| **Convención** | Práctica establecida y contrastable | "Los targets táctiles de 44px son el mínimo de las HIG de Apple" |
| **Preferencia** | Criterio del equipo, sin respaldo externo | "Preferimos esquinas de 8px; encaja con la personalidad de marca" |

**Una preferencia etiquetada como preferencia es legítima.** Una preferencia presentada como dato envenena la conversación: nadie puede discutirla y, cuando se descubre, se pierde credibilidad sobre todo lo demás.

Regla de escritura: cuando cites investigación o medición, cita la fuente. "Los estudios dicen" sin referencia es preferencia con disfraz.

## Trazabilidad — de la evidencia a la decisión

cooper-design ya registra cada cambio de token como evento inmutable con timestamp, autor y origen. Eso responde *quién cambió qué y cuándo*. Falta el **porqué**, que es lo que hace falta dieciocho meses después, cuando alguien pregunta si se puede tocar.

Extiende el evento:

```json
{
  "type": "TokenValueChanged",
  "token": "color.action.primary",
  "from": "#2563EB",
  "to": "#1D4ED8",
  "at": "2026-03-14T10:22:00Z",
  "author": "dcorrales",
  "rationale": "Contraste insuficiente sobre surface.raised en modo claro",
  "evidence": { "level": "medición", "ref": "audit-2026-03-12#a11y-04" },
  "decision": "RFC-041"
}
```

El valor real aparece cuando alguien propone revertirlo. Sin `rationale`, la discusión es de gustos y suele ganarla quien más insiste. Con `rationale` y `evidence`, la pregunta es concreta: *¿sigue siendo cierto el motivo?*

**Regla mínima:** todo token semántico y todo componente llevan `rationale`. Los primitivos no lo necesitan — su razón es la escala de la que salen.

## Métricas de adopción

Un sistema perfecto que nadie usa ha fracasado. Estas son las cinco que importan, y cómo obtenerlas.

| Métrica | Definición | Cómo se mide | Diana |
|---|---|---|---|
| **Cobertura de tokens** | % de valores de diseño en código que salen de tokens | Lint: valores literales vs. referencias | >90% |
| **Deuda de hardcodeo** | Nº absoluto de literales fuera del sistema | `rg` de hex, px, ms literales | Tendencia a la baja |
| **Adopción de componentes** | % de pantallas usando el componente del sistema en vez de uno local | Análisis de imports | >80% |
| **Tiempo al primer uso** | De release de un componente a su primer uso en producto | Fecha de release vs. primer import | <2 semanas |
| **Tasa de deriva** | Literales nuevos introducidos por sprint | Diff de la deuda entre releases | ≈0 |

Dos advertencias:

**La tendencia importa más que el valor absoluto.** Un 60% de cobertura subiendo 5 puntos por trimestre es un sistema sano. Un 85% cayendo 2 puntos por trimestre es un sistema que se está muriendo despacio.

**Métrica que nadie ve, métrica que no existe.** Si estos números no aparecen donde el equipo mira ya (el canal del equipo, el README, el dashboard de siempre), no cambian ninguna decisión. Automatiza la publicación o no los midas.

## Modelo de madurez

Sirve para una sola cosa: **saber cuál es el siguiente paso**, no para poner nota.

| Nivel | Criterio observable |
|---|---|
| **1 · Inventario** | Existe una lista de colores y componentes. Sin roles, sin versiones. |
| **2 · Sistema** | Capa semántica sobre primitivos. Componentes documentados. Un solo tema. |
| **3 · Versionado** | Semver real, deprecaciones con fecha, changelog por impacto. |
| **4 · Gobernado** | Proceso de contribución explícito, RFC para cambios estructurales, decisiones con evidencia declarada. |
| **5 · Medido** | Adopción y deriva instrumentadas; los guardarraíles corren en CI; multi-marca con presupuesto de divergencia vigilado. |

Se sube de uno en uno. Intentar el 5 desde el 2 produce ceremonia sin sustancia: RFC para un sistema que todavía no versiona es teatro.

## Antipatrones

- **El DS como cola de tickets.** Si la única forma de que algo entre es pedirlo y esperar, los productos construyen en paralelo. El sistema se vuelve opcional sin que nadie lo decida.
- **Adopción por mandato.** "A partir de ahora es obligatorio" sin migración, sin tiempo y sin resolver por qué no se estaba usando. Genera cumplimiento formal: envuelven el componente del sistema y lo sobrescriben con CSS.
- **Comité sin dueño.** Cinco personas revisan, ninguna decide. Los RFC se quedan abiertos meses y la gente deja de escribirlos.
- **Proceso que pesa más que el trabajo.** RFC de tres páginas para añadir un tamaño de botón. Cada peso de proceso debe pagarse con un error evitado; si no, quítalo.
- **Evidencia inventada.** "Los estudios dicen que el azul convierte más." Sin referencia, es preferencia — y cuando alguien lo comprueba, cae la credibilidad de todo el sistema.
- **Métricas sin diana.** Medir cobertura sin decir qué es aceptable convierte el número en decoración.
