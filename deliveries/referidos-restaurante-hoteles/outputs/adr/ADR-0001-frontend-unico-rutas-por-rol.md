# ADR-0001 · Frontend único (SPA) con rutas diferenciadas por rol
**Estado:** aceptado
**Fecha:** 2026-06-30

## Contexto y fuerza

El sistema tiene tres tipos de usuario con necesidades radicalmente distintas en cuanto a autenticación:

- **Cajero** — no puede requerir login individual (R-12: "la primera versión no debe requerir cuentas de usuario por empleado"); la Vista Caja es la ruta crítica de adopción (Supuesto #1 del Canvas).
- **Administrador** — sí necesita autenticación para configurar hoteles, ver reportes y generar tokens (US-08, US-05, US-06, US-07).
- **Recepcionista de hotel** — accede solo mediante URL con token UUID, sin crear cuenta (US-07, R-12); el reporte es de solo lectura.

Hay que decidir si estos tres perfiles se sirven desde una sola webapp o desde aplicaciones independientes.

## Decisión

Una sola SPA (Single Page Application) con tres rutas diferenciadas:

- `/caja` — pública, sin login; para el cajero (R-12).
- `/admin` — protegida por credenciales del administrador; solo el administrador del restaurante las conoce.
- `/hotel?token=UUID` — pública de solo lectura; el token UUID en el query string autentica el acceso al reporte del hotel (US-07).

El administrador genera el token del hotel desde la misma Vista Admin, sin cambiar de aplicación.

## Alternativas consideradas

- **Tres aplicaciones separadas (caja / admin / hotel)** — mayor aislamiento de código pero triplica el esfuerzo de despliegue, mantenimiento y actualización; innecesario para el volumen y el equipo de una PyME; el token UUID ya garantiza el aislamiento funcional entre el recepcionista y el administrador.
- **Dos apps (caja + admin) y enlace externo para hotel** — reduce el aislamiento sin ventaja real; el token UUID cumple el mismo rol de aislamiento con menos piezas.

## Consecuencias

**Ganamos:** un solo artefacto para desplegar y mantener; el administrador opera todo desde un mismo dominio; el patrón de rutas diferenciadas es suficiente para el nivel de seguridad del MVP.

**Costo aceptado:** si en el futuro la Vista Caja necesita un ciclo de release diferente al de la Vista Admin, habrá que separar la aplicación (un nuevo ADR lo decidirá en ese momento). En el MVP, esa necesidad no existe.

**Trazabilidad:** R-12, US-01, US-07, Supuesto de adopción #1 del Canvas.
