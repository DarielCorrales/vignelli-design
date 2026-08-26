# Conformidad y deriva

## Dos auditorías distintas

cooper-design audita **el sistema**: ¿están bien los tokens, cubren los componentes sus estados, pasa el contraste? Es una pregunta sobre la biblioteca.

Esta audita **el uso**: ¿el producto usa lo que el sistema ofrece? Es una pregunta sobre la realidad.

```
Score de cooper-design:  92/100  ← el sistema está muy bien
Conformidad de uso:      41%     ← y casi nadie lo usa
```

Ese par de números es el diagnóstico más útil que puedes producir, y casi nadie lo calcula. Un sistema excelente con 41% de adopción no tiene un problema de diseño: tiene un problema de fricción, de comunicación o de gobernanza. Seguir puliendo el sistema no lo arregla — y es exactamente lo que suele hacerse.

## Las tres superficies de deriva

### 1. Código

La más medible. Busca valores literales donde debería haber referencias:

```bash
# Hex fuera de la paleta
rg -n '#[0-9a-fA-F]{3,8}\b' src/ --glob '!**/tokens/**'

# Píxeles literales en estilos
rg -n ':\s*-?\d+px' src/ --glob '!**/tokens/**'

# Duraciones literales
rg -n ':\s*\d+m?s\b' src/ --glob '!**/tokens/**'
```

Clasifica los resultados en tres cubos: **literal sustituible** (existe el token, no se usó), **literal sin token** (el sistema no cubre ese caso — es un hueco, no una infracción) y **excepción legítima** (un `1px` de borde hairline, un `100%`).

El segundo cubo es el más valioso. Cada literal sin token equivalente es el sistema diciéndote qué le falta.

### 2. Archivos de diseño

- **Instancias desligadas** (detached) — el equivalente en Figma a copiar y pegar código.
- **Estilos locales** en vez de variables.
- **Componentes locales** que duplican uno del sistema con otro nombre.

Si tienes acceso a la API de Figma, es contable. Si no, es una revisión manual por archivo — y conviene decir que es una muestra, no un censo.

### 3. Documentación

La deriva más silenciosa: el componente cambió y el ejemplo de la doc muestra la API anterior. Un dev nuevo copia el ejemplo, no compila, y concluye que el sistema no funciona.

Comprobable: extraer los bloques de código de la documentación y compilarlos en CI. Si un ejemplo no compila, la doc está rota.

## Qué es computable y qué es juicio

Mantener esta línea es lo que da autoridad al informe. Heredado de cooper-design: *separa argumento de gusto*.

**Computable — dilo como hecho:**
- Un hex que no está en la paleta
- Un espaciado que no es múltiplo de la base
- Un tamaño de fuente fuera de la escala
- Una instancia desligada
- Un contraste por debajo del umbral
- Un target táctil menor de 44px

**Juicio — etiquétalo como tal:**
- Si una composición nueva es extensión legítima o deriva
- Si una excepción está justificada por el contexto
- Si un componente local debería absorberse al sistema
- Si la jerarquía visual de una pantalla funciona

Formato al reportar:

> **Hecho** — `Card.tsx:34` usa `#F3F4F6`; el token equivalente es `color.surface.sunken` (`{gray.100}`, mismo valor).
> **Juicio** — este `Card` con cabecera fija y cuerpo con scroll aparece en 4 pantallas con implementación distinta cada vez. Propongo absorberlo como variante `Card scrollable`. Evidencia: medición (4 duplicados); la decisión de si merece entrar al sistema es del núcleo.

## Puntuar la conformidad

```
conformidad = referencias_a_tokens / (referencias_a_tokens + literales_sustituibles)
```

Los literales **sin token equivalente** quedan fuera del denominador: no son infracciones, son huecos del sistema. Contarlos como fallo castiga al producto por una carencia que no es suya, y hace que el número deje de ser accionable.

Reporta siempre las dos cifras juntas:

```
Conformidad:  87%  (412 referencias / 61 literales sustituibles)
Huecos:       23 literales sin token equivalente
```

La segunda cifra es la lista de trabajo del equipo de sistema.

## Guardarraíles

La conformidad no se sostiene con buena voluntad. Necesita mecanismo.

### Escalera de aplicación

Súbela un peldaño cada vez, nunca dos:

1. **Informar** — el número aparece en el PR como comentario. Sin bloqueo.
2. **Avisar** — lint con warning sobre valores literales.
3. **Bloquear lo nuevo** — CI falla si el PR *introduce* literales nuevos. La deuda existente no bloquea.
4. **Bloquear todo** — solo cuando la deuda ya está cerca de cero.

El peldaño 3 es donde vive la mayoría de los sistemas sanos, y donde más rinde: detiene la hemorragia sin exigir que nadie arregle el pasado antes de poder trabajar.

### Escape hatches con caducidad

Prohibir sin salida garantiza que alguien desactive el lint entero. Da la salida, pero con fecha:

```js
// ds-ignore-next-line: valor de marca de terceros pendiente de tokenizar
// owner: @dcorrales · expires: 2026-06-30 · ref: DS-412
background: '#FF6B00';
```

Tres campos obligatorios: **dueño**, **caducidad**, **referencia**. Un job periódico lista las excepciones vencidas.

**Una excepción sin fecha es una decisión permanente disfrazada de temporal.** Y tres excepciones idénticas no son tres infracciones: son un hueco del sistema pidiendo un token.

## Revisar una pantalla contra el sistema

Procedimiento, en este orden:

1. **Inventaria** los valores usados: colores, espaciados, tamaños, radios, duraciones.
2. **Resuelve** cada uno contra el sistema: ¿existe token? ¿se usó?
3. **Clasifica** en los tres cubos (sustituible / hueco / legítimo).
4. **Verifica accesibilidad** del resultado real, no del sistema: contraste en contexto, targets, foco visible.
5. **Cuenta duplicaciones** — patrones que aparecen varias veces sin ser componente.
6. **Reporta** hechos y juicios por separado, con la conformidad y los huecos.

No empieces por la estética. Si la pantalla usa el sistema correctamente y aun así no funciona, eso es crítica visual — y se delega.

## Antipatrones

- **Perseguir el 100%.** Hay excepciones legítimas. Un sistema que exige conformidad perfecta obliga a mentir en los comentarios de ignore.
- **Bloquear CI sin escape hatch.** Garantiza que alguien desactive la regla globalmente, y pierdes toda la señal en vez de una parte.
- **Auditar el sistema y no el uso.** Es la trampa cómoda: el score del sistema sube, la adopción baja, y el informe trimestral se ve bien.
- **Reportar deriva sin ofrecer el token.** "Esto está mal" sin decir qué usar convierte la auditoría en reproche.
- **Tratar los huecos como infracciones.** Culpa al producto de una carencia del sistema y destruye la relación que hace que el sistema se use.
- **Auditoría manual de una sola vez.** Un informe precioso en un documento que nadie reabre. Si no corre solo y de forma periódica, la deriva vuelve al nivel anterior en un trimestre.
