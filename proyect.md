# Proyecto — documentación específica

> **Qué es este archivo.** Documenta **este proyecto en particular**: qué módulos tiene, qué decisiones propias tomó y cómo se despliega. Se completa/edita en cada fork.
> `AGENTS.md` contiene las convenciones **genéricas** del stack (iguales en todos los proyectos): no hace falta tocarlo acá.
> OpenCode carga este archivo automáticamente porque está listado en `opencode.jsonc` (`instructions`).
> Si una decisión de este proyecto contradice a `AGENTS.md`, gana este archivo (se carga después).

## Identidad

- **Nombre:** _(completar)_
- **Descripción:** _(qué hace, para quién)_
- **Estado:** _(prototipo / en desarrollo / producción)_
- **Repositorio:** _(URL de GitHub/GitLab)_

## Stack

- **PHP:** _(versión)_
- **Base de datos:** _(SQLite / MySQL / …)_
- **Frontends:** _(ninguno / Vue 3 + PrimeVue / Astro / …)_
- **Hosting / deploy:** _(InfinityFree / VPS / XAMPP local / …)_

## Módulos

| Módulo | Ruta base | Entidad principal | Estado |
| --- | --- | --- | --- |
| _Auth_ | `/api/auth` | – | _pendiente_ |
| _…_ | _…_ | _…_ | _…_ |

## Autenticación

_(cómo se autentica: JWT, quién emite el token, qué rutas protege, dónde se guarda en el front)_

## Frontends / apps

_(si hay apps separadas: rutas, build, cómo consumen la API, dónde compilan)_

## Base de datos y migraciones propias

_(decisiones de esquema, FKs, datos semilla, migraciones particulares, cómo se migra en el deploy)_

## Decisiones y patrones propios

_(cosas que este proyecto hizo distinto de la base: módulos extra, patrones nuevos, excepciones a las reglas. Si el patrón es reutilizable, conviene subirlo también a `AGENTS.md`.)_

## Deploy

_(pasos concretos: build, qué se sube, qué no, cómo se actualiza la base, variables de entorno)_

## Gotchas

_(trampas conocidas de este proyecto: puertos, rutas, encoding, límites del hosting, etc.)_

## Pendientes

- [ ] _(…)_
