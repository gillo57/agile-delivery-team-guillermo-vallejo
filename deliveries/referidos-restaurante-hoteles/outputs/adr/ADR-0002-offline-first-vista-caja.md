# ADR-0002 · Vista Caja opera offline-first con Service Worker e IndexedDB
**Estado:** aceptado
**Fecha:** 2026-06-30

## Contexto y fuerza

El sistema opera en Galápagos, donde la conectividad a internet es intermitente (fuerza explícita del brief de arquitectura). R-10 exige que el registro del referido se complete en menos de 30 segundos desde que el cajero inicia el paso. Esto incluye la confirmación visual (US-02).

El supuesto de adopción #1 del Canvas es el punto más frágil del MVP: "el cajero registra el referido aunque el restaurante esté lleno". Si la caja requiere siempre conexión y la red falla en hora punta, el cajero vuelve al método verbal. Eso elimina el valor del sistema por completo — no hay datos para liquidar comisiones y el outcome del MVP no se cumple.

Esta es la decisión con mayor impacto sobre la viabilidad del MVP, y no puede dejarse abierta.

## Decisión

La Vista Caja es una PWA (Progressive Web App) con Service Worker activo. El comportamiento es:

1. **Al iniciar la sesión (con red):** la lista completa de hoteles aliados se descarga y cachea en IndexedDB. La app queda lista para operar sin conexión.
2. **Al registrar un referido (sin red):** el registro se guarda localmente en IndexedDB con estado `pendiente`. El cajero recibe la confirmación visual inmediata (US-02) sin esperar al servidor.
3. **Al recuperar la red:** el Service Worker detecta la reconexión y sincroniza los registros pendientes con la API REST en orden cronológico. El estado cambia de `pendiente` a `sincronizado`.
4. **Al registrar un referido (con red):** el registro se envía directamente a la API; si falla en < 2 s, cae al modo offline automáticamente.

## Alternativas consideradas

- **Online-required con UI optimizada para velocidad** — más simple de implementar, pero expone el flujo crítico de adopción a fallos de red en una isla con conectividad limitada; inaceptable para el supuesto de adopción #1 del Canvas.
- **Sincronización manual (botón "sincronizar" explícito)** — añade un paso extra al cajero en alta demanda; va directamente contra R-10 (< 30 s) y contra la fuerza de simplicidad operativa; el cajero en hora punta no puede recordar presionar otro botón.
- **Sin confirmación offline (registrar solo cuando hay red)** — idéntico al online-required; si el sistema no confirma, el cajero no sabe si registró o no, lo que genera dobles registros o abandonos.

## Consecuencias

**Ganamos:** el cajero registra referidos independientemente del estado de la red; el tiempo de respuesta en caja no depende de la latencia del servidor; el supuesto de adopción #1 es técnicamente sostenible; R-10 se puede cumplir en cualquier condición de red.

**Costo aceptado:**
- La cola offline puede generar una inconsistencia temporal: el administrador ve datos incompletos en el reporte hasta que la caja sincroniza. El estado `pendiente` debe ser visible en el reporte diario (US-03) para que el cajero sepa qué aún no sincronizó.
- El Service Worker añade complejidad al ciclo de actualizaciones de la app: las versiones nuevas del código requieren invalidación explícita del caché.
- Si la desconexión dura más de un turno, la cola puede crecer; esto es un riesgo operativo abierto (ver open questions en architecture.md).

**Trazabilidad:** Conectividad limitada Galápagos (fuerza del brief), R-10, US-01, US-02, US-03, Supuesto de adopción #1 del Canvas.
