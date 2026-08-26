# Guía de migración — [X.Y.Z] → [X.Y.Z]

**Esfuerzo estimado:** [minutos/horas por consumidor] · **Automatizable:** [% del cambio]

## Resumen

[Dos frases: qué cambia y por qué merece la pena. Sin relleno.]

## Antes de empezar

- [ ] Estás en la versión [X.Y.Z] o superior
- [ ] Los tests pasan en verde
- [ ] Rama limpia (el codemod modifica archivos en el sitio)

## Paso 1 — Ejecuta el codemod

```bash
[comando]
```

Cubre: [lista de lo que resuelve automáticamente].
No cubre: [lo que exige criterio humano].

## Paso 2 — Cambios manuales

### [Cambio A]

**Antes:**
```
[código]
```

**Después:**
```
[código]
```

**Cómo decidir:** [la regla que aplica quien migra, cuando hay más de una opción]

## Paso 3 — Verifica

```bash
[comando de tests]
[comando de lint del sistema]
```

- [ ] Sin referencias al elemento eliminado: `rg '[patrón]' src/`
- [ ] Auditoría de accesibilidad sin regresiones
- [ ] Revisión visual de las pantallas afectadas: [lista]

## Tabla de equivalencias

| Antiguo | Nuevo | Notas |
|---|---|---|
| | | |

## Problemas conocidos

### [Síntoma]
**Causa:** [por qué pasa]
**Solución:** [qué hacer]

## Si te bloqueas

[Canal o contacto.] Antes de escribir, ten a mano: versión de origen, versión de destino, y el error exacto.

**Referencias:** [RFC-NNN] · [Aviso de deprecación] · [Changelog]
