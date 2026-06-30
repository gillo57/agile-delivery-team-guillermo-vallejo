# Épicas y backlog — Sistema de referidos hoteles-restaurante

> Descomposición del MVP en épicas orientadas a **outcome** (qué comportamiento
> cambia, para qué persona), no a módulos técnicos. Trazabilidad total al `inbox/`.
> Toda historia cita su origen; los supuestos del Canvas sin respaldo viajan como
> preguntas abiertas, no como hechos.

**Cadena de valor (del MVP Canvas):** Output (registro del referido en caja) →
Outcome (el cajero registra antes del cierre y el administrador liquida con datos
reales) → Impact (el restaurante sabe qué alianzas generan ventas y escala las
efectivas).

**Orden de las épicas (por valor, output→outcome→impact, no por facilidad técnica):**

1. **E-01** primero porque sin registro en caja **no hay dato** y porque ahí vive
   el supuesto más riesgoso del Canvas ("adopción operativa en caja"): si el
   cajero no registra, todo lo demás se construye sobre vacío.
2. **E-02** segundo porque convierte el dato crudo en el outcome económico
   (comisión trazable y visibilidad de alianzas), que es lo que el administrador
   compra; incluye la configuración de hoteles, enabler que debe existir antes que
   el registro.
3. **E-03** tercero porque habilita el canal de entrada (hotel) y su retención;
   aporta impact y valida supuestos de motivación/valor para el hotel, pero
   depende de que el ciclo interno ya capture y mida datos reales.

---

## E-01 · El cajero registra el referido sin frenar la caja
**Valor (outcome):** El cajero registra el hotel en ≥ 70 % de las cuentas de
clientes referidos antes del cierre (línea base 0 %), eliminando el olvido y los
errores de registro manual, sin afectar la velocidad de atención.
**Origen:** `mvp:funcionalidad-2` (registro en caja < 30 s), `mvp:funcionalidad-3`
(confirmación visual), `mvp:funcionalidad-4` (reporte diario del cajero);
`req:R-01`, `req:R-02`, `req:R-03`, `req:R-05`, `req:R-06`, `req:R-10`, `req:R-12`.
Dolores: `olvido-registro-referido`, `errores-registro-manual`,
`perdida-informacion-post-cierre`, `sin-vista-referidos-cierre`.
**Prioridad:** 1
**Historias:** US-01, US-02, US-03

## E-02 · El administrador liquida comisiones con datos reales
**Valor (outcome):** El administrador configura las alianzas y liquida comisiones
con respaldo del sistema, sin reconstruir de memoria ni recibir reclamos, y
detecta qué hoteles generan ventas y cuáles están inactivos.
**Origen:** `mvp:funcionalidad-1` (configuración de hoteles aliados con código y
% de comisión), `mvp:funcionalidad-5` (reporte mensual consolidado por hotel);
`req:R-04`, `req:R-07`.
Dolores: `falta-trazabilidad-referidos`, `calculo-comisiones-impreciso`,
`riesgo-reclamos-hoteles`, `sin-visibilidad-alianzas`.
**Prioridad:** 2
**Historias:** US-08, US-04, US-05

## E-03 · El hotel activa y mide el canal de referido
**Valor (outcome):** El recepcionista entrega un código/QR en menos de un minuto,
sin login ni datos personales del huésped, y el hotel ve su beneficio acumulado;
así el canal de entrada se mantiene activo y el hotel decide seguir recomendando.
**Origen:** `mvp:funcionalidad-6` (QR/código imprimible por hotel, sin login del
recepcionista); `req:R-08`, `req:R-09`, `req:R-11`.
Dolores: `recomendaciones-sin-seguimiento`, `hotel-no-sabe-si-huesped-visito`,
`comision-poco-clara`, `sistema-lento-complicado-barrera`,
`riesgo-percepcion-interesada`.
**Prioridad:** 3
**Historias:** US-06, US-07

---

## Nota sobre el enabler de configuración (US-08)

`mvp:funcionalidad-1` (configuración de hoteles con código y % de comisión) no
tenía una user story propia en el inbox: estaba implícita en US-04 (el
administrador actualiza el %) y US-06 (el administrador configura el hotel y
genera el código). Para no perder ese ítem del Canvas ni inventar alcance, se
explicita como **US-08**, ubicada en E-02 (el administrador es su dueño) pero con
**prioridad de construcción 1**: es dependencia dura de US-01 (lista de hoteles),
US-04 (% de comisión) y US-06 (código/QR). Debe entregarse primero aunque su
épica sea la 2.

## Requisitos no funcionales (no son historias; viajan como criterios)

- `req:R-10` (registro en caja < 30 s) → criterio de aceptación de **US-01**.
- `req:R-11` (sin datos personales del huésped; entrega < 1 min) → criterios de
  aceptación de **US-06**.
- `req:R-12` (sin cuentas de usuario por empleado en la v1) → criterio de
  aceptación de **US-01** y supuesto de diseño del registro en caja.

---

## Diagrama del backlog (épicas → historias)

```mermaid
flowchart LR
  classDef epic   fill:#0E7C86,color:#fff,stroke:#0A5C63;
  classDef refine fill:#6D4AA6,color:#fff,stroke:#4A3173;

  E1["E-01 · Cajero registra el referido<br/>sin frenar la caja · P1"]:::epic
  E2["E-02 · Administrador liquida<br/>comisiones con datos reales · P2"]:::epic
  E3["E-03 · Hotel activa y mide<br/>el canal de referido · P3"]:::epic

  E1 --> US01["US-01 Registro de referido en caja"]:::refine
  E1 --> US02["US-02 Confirmación visual inmediata"]:::refine
  E1 --> US03["US-03 Reporte diario del cajero"]:::refine

  E2 --> US08["US-08 Configurar hotel aliado (código + %)"]:::refine
  E2 --> US04["US-04 Cálculo automático de comisión"]:::refine
  E2 --> US05["US-05 Reporte mensual por hotel"]:::refine

  E3 --> US06["US-06 Código/QR imprimible del hotel"]:::refine
  E3 --> US07["US-07 Reporte de resultados del hotel"]:::refine

  US08 -.->|habilita| US01
  US08 -.->|habilita| US04
  US08 -.->|habilita| US06
  US01 -.-> US02
  US01 -.-> US03
  US04 -.-> US03
  US01 -.-> US05
  US04 -.-> US05
  US01 -.-> US07
```

> Leyenda de color (sección 7 de la skill): **teal** = épica/prioridad base;
> **morado** = historia candidata que aún necesita refinamiento (lo hará el
> Developer y pasará por el gate DoR/INVEST). Líneas punteadas = dependencias.
