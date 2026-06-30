# ADR-0004 · Esquema canónico de la tabla de referidos
**Estado:** aceptado
**Fecha:** 2026-06-30

## Contexto y fuerza

Los registros de referido son el núcleo de datos de todo el sistema. Deben soportar:

- **US-01:** registro en caja con selección de hotel y valor consumido.
- **US-03:** reporte diario para el cajero — hotel, mesa/cuenta, valor consumido, comisión estimada.
- **US-04:** cálculo automático de comisión aplicando el porcentaje del hotel; los registros históricos no deben cambiar si el porcentaje cambia en el futuro.
- **US-05:** reporte mensual consolidado por hotel — cantidad de referidos, ventas totales, ticket promedio, comisión acumulada, estado de actividad.
- **US-07:** reporte del hotel vía token — visitas confirmadas, consumo total, comisión/beneficio acumulado.

R-03 exige asociar el referido a la cuenta/mesa y al valor total consumido. R-11 prohíbe almacenar datos personales del huésped. US-08 establece explícitamente que "el nuevo porcentaje aplica solo a registros futuros y no altera los referidos ya registrados".

## Decisión

Esquema canónico de la tabla `referidos`:

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | UUID | Identificador único del registro |
| `hotel_id` | UUID (FK → hoteles.id) | Hotel aliado que originó el referido |
| `mesa_cuenta` | varchar | Referencia a la cuenta o mesa del restaurante al momento del cobro |
| `valor_consumido` | decimal(10,2) | Monto total de la cuenta en la moneda local (USD) |
| `porcentaje_aplicado` | decimal(5,2) | Snapshot del porcentaje de comisión vigente al momento del registro — inmutable |
| `comision_calculada` | decimal(10,2) | Comisión en valor absoluto calculada al guardar (= valor_consumido × porcentaje_aplicado / 100) |
| `fecha_hora` | timestamp (UTC) | Fecha y hora del registro en el servidor o en el dispositivo de caja |
| `sincronizado` | boolean | true si el registro llegó desde la API; false si está en cola offline pendiente |

Esquema complementario de la tabla `hoteles` (campos relevantes para los referidos):

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | UUID | Identificador único del hotel |
| `nombre` | varchar | Nombre del hotel aliado |
| `codigo` | varchar (unique) | Código único alfanumérico del hotel |
| `porcentaje_comision` | decimal(5,2) | Porcentaje vigente — solo afecta registros futuros |
| `token_reporte` | UUID (unique) | Token opaco para acceso al reporte del hotel (ADR-0003) |
| `activo` | boolean | Indica si el hotel está activo como aliado |

**Regla de inmutabilidad:** el campo `porcentaje_aplicado` en `referidos` se escribe una sola vez al guardar el registro. No se recalcula si `hoteles.porcentaje_comision` cambia en el futuro. Esto garantiza que los reportes históricos sean auditables y que la liquidación de comisiones sea exacta (US-04, US-05).

**Ausencia deliberada de datos del huésped:** ningún campo de la tabla `referidos` almacena nombre, documento, correo u otro dato personal del huésped. El hotel solo se identifica por `hotel_id`; el huésped no existe como entidad en el esquema (R-11).

## Alternativas consideradas

- **Calcular la comisión en tiempo de consulta (sin almacenarla)** — más flexible si el porcentaje cambia, pero genera inconsistencias históricas si `porcentaje_comision` del hotel se modifica retroactivamente; viola el criterio explícito de US-08 y US-04 ("los registros anteriores no se modifican").
- **Almacenar solo `hotel_id` y `valor_consumido`, sin `porcentaje_aplicado`** — suficiente para los reportes actuales, pero pierde el historial auditado cuando el porcentaje del hotel cambia; inaceptable para liquidación de comisiones con "datos reales" (outcome del Canvas).
- **Tabla separada `comisiones` (un registro por referido)** — normalización más pura, pero añade una JOIN obligatoria en todas las consultas de reporte sin ventaja para el volumen del MVP; la comisión y el porcentaje aplicado son datos del evento de registro, no una entidad independiente.

## Consecuencias

**Ganamos:** los reportes históricos son inmutables y correctos aunque cambie el porcentaje del hotel; la comisión calculada al guardar elimina recálculos en tiempo de consulta (favorece R-10 — velocidad en caja); el campo `sincronizado` permite auditar el estado de la cola offline (ADR-0002); `porcentaje_aplicado` hace que cada registro sea autoexplicativo para una auditoría.

**Costo aceptado:** `comision_calculada` es redundante (se puede derivar de los otros dos campos), lo que es una redundancia calculada consciente a favor de la velocidad de consulta sobre la normalización pura. El campo `sincronizado` requiere lógica de actualización cuando el Service Worker envía la cola — no es gratuito.

**Trazabilidad:** R-01, R-03, R-04, R-11, US-01, US-03, US-04, US-05, US-07, US-08.
