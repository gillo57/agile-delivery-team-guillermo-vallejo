# ADR-0005 · Backend único monolítico REST
**Estado:** aceptado
**Fecha:** 2026-06-30

## Contexto y fuerza

La operación es una PyME con un restaurante en Galápagos: un administrador, un cajero y recepcionistas de hoteles aliados. El MVP tiene ocho historias de usuario distribuidas en tres épicas. No hay equipo de IT dedicado. La conectividad es limitada.

El Canvas excluye explícitamente integración con sistemas externos (POS, contabilidad) y gestión multirestaurante — los dos escenarios que normalmente justificarían separar servicios. El sistema completo tiene cuatro recursos: hoteles, referidos, reportes y tokens/QR.

## Decisión

Un único servidor REST (monolito) que gestiona todos los recursos del sistema:
- Hoteles: CRUD con validación de código único (US-08).
- Referidos: registro, consulta por fecha, consulta por hotel (US-01, US-03, US-04).
- Reportes: diario para cajero, mensual consolidado para administrador, reporte del hotel por token (US-03, US-05, US-07).
- QR/Token: generación de QR imprimible y UUID de reporte al configurar cada hotel (US-06, US-07).
- Auth: protege únicamente las rutas de administración; la Vista Caja y la Vista Hotel no pasan por Auth (ADR-0001, ADR-0003).

Un solo proceso para desplegar, un solo log para depurar, una sola base de datos para respaldar.

## Alternativas consideradas

- **Microservicios (hoteles-service, referidos-service, reportes-service, qr-service)** — justificado cuando equipos independientes trabajan en paralelo sobre dominios distintos o cuando las cargas de trabajo difieren radicalmente; ninguna de estas condiciones aplica en el MVP; añadiría orquestación, comunicación inter-servicio, múltiples deploys y múltiples logs — complejidad operativa inaceptable para el contexto de la isla.
- **Serverless (funciones por endpoint)** — reduce la carga de gestión de servidores pero introduce latencia de arranque en frío (cold start); en Galápagos, donde la latencia de red ya es un factor real, no es el trade-off correcto para cumplir R-10.
- **Backend for Frontend (BFF por rol)** — tres APIs separadas (una por vista); añade tres artefactos para desplegar sin ventaja funcional en el MVP; la separación de rutas en el frontend (ADR-0001) ya resuelve el aislamiento entre roles.

## Consecuencias

**Ganamos:** un solo artefacto para desplegar y actualizar; ciclos de release simples sin coordinación entre servicios; sin necesidad de orquestación ni descubrimiento de servicios; operación posible con conocimientos técnicos básicos en el contexto de una isla; depuración directa con un único log.

**Costo aceptado:** si el sistema crece a multirestaurante (explícitamente fuera del alcance del Canvas), o si los reportes mensuales generan carga que afecta el tiempo de respuesta de la caja, habrá que evaluar la separación en ese momento mediante un nuevo ADR. En el MVP, ese momento no ha llegado.

**Trazabilidad:** Simplicidad operativa (fuerza del brief de arquitectura), mvp-canvas.md ("Fuera de alcance: integración con sistemas contables o POS, gestión multirestaurante"), R-10.
