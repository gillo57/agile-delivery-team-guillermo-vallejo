# Sprint 1 — El restaurante opera el ciclo completo de referidos: el cajero registra hoteles en menos de 30 segundos, el sistema calcula la comision automaticamente y cada hotel tiene un codigo/QR imprimible para activar el canal desde el primer dia

**Capacidad:** 20 pts · **Comprometido:** 19 pts

| Historia | Titulo | Pts | Epica | Prioridad |
|----------|--------|-----|-------|-----------|
| US-08 | Configurar hotel aliado (codigo + % fijo) | 3 | E-02 | 1 |
| US-01 | Registrar referido en caja (seleccion de lista) | 5 | E-01 | 2 |
| US-02 | Confirmacion visual del referido registrado | 2 | E-01 | 3 |
| US-04 | Calculo automatico de comision por referido | 3 | E-02 | 4 |
| US-03 | Reporte diario de referidos para el cajero | 3 | E-01 | 5 |
| US-06 | QR o codigo imprimible por hotel (sin login del recepcionista) | 3 | E-03 | 6 |

---

## Analisis de seleccion

### Ciclo minimo de valor (16 pts)

La cadena de valor del MVP Canvas define el outcome como: "el cajero registra el hotel en >= 70% de las cuentas de clientes referidos antes del cierre" y "el administrador puede liquidar comisiones con datos del sistema". El ciclo minimo que cierra ese loop es:

US-08 → US-01 → US-02 → US-04 → US-03 = 3 + 5 + 2 + 3 + 3 = **16 pts**

Este ciclo es no negociable: sin US-08 no hay lista de hoteles; sin US-01 no hay dato; sin US-02 el cajero no tiene certeza de que el registro quedo guardado; sin US-04 la comision es manual; sin US-03 el cajero no puede verificar al cierre.

### Uso de la capacidad restante (4 pts disponibles)

| Candidato | Pts | Resultado total | Veredicto |
|-----------|-----|-----------------|-----------|
| US-05 (reporte mensual) | 5 | 16 + 5 = 21 | Excede capacidad. Descartado. |
| US-06 (QR/codigo hotel) | 3 | 16 + 3 = 19 | Cabe. Activa el canal de entrada. Entra. |
| US-07 (reporte hotel via token) | 3 | 16 + 3 = 19 | Cabe tecnicamente, pero requiere datos acumulados para ser util. Diferido. |

**Decision: US-06 entra al Sprint 1. US-07 pasa a Sprint 2.**

Sin el codigo/QR imprimible (US-06), el hotel no tiene ningun artefacto fisico para entregar al huesped. Esto impide que entren referidos al sistema y hace imposible medir el supuesto mas riesgoso del Canvas (adopcion operativa del cajero, riesgo #1). US-06 activa el canal de entrada y cierra el ciclo end-to-end: hotel entrega codigo → huesped lo presenta en restaurante → cajero lo registra → sistema calcula comision → cajero verifica al cierre.

---

## Historias fuera del sprint (backlog restante)

| Historia | Titulo | Pts | Motivo de exclusion |
|----------|--------|-----|---------------------|
| US-05 | Reporte mensual consolidado por hotel aliado | 5 | Excede la capacidad: 16 + 5 = 21 pts > 20 pts. Sus dependencias (US-01, US-04) estaran entregadas en Sprint 1. Entra en Sprint 2 sin blockers. |
| US-07 | Reporte del hotel via token unico (sin cuenta personal) | 3 | Desplazado por US-06 (mismo coste, mayor prioridad de activacion del canal). US-07 requiere datos acumulados de visitas para ser util; en Sprint 1 estaria vacio. Entra en Sprint 2 junto con US-05. |

---

## Riesgos del sprint

**Riesgo 1 — Adopcion del cajero bajo presion operativa (alta probabilidad, impacto critico)**
El supuesto mas riesgoso del MVP Canvas (riesgo #1). Si el flujo de US-01 toma mas de 30 segundos bajo alta demanda, el cajero lo abandonara. Mitigacion: criterio de aceptacion de US-01 exige < 30 s (req:R-10) y ADR-0002 (offline-first en caja) reduce la latencia de red.

**Riesgo 2 — Hoteles aliados sin acuerdos comerciales cerrados al inicio del sprint**
US-08 requiere porcentajes de comision acordados. Si los contratos con hoteles no estan firmados, la validacion del ciclo completo ocurrira con datos ficticios. El PO debe confirmar al menos un hotel aliado con porcentaje estable antes de iniciar el sprint.

**Riesgo 3 — Entorno tecnico de la caja puede limitar la interfaz web (ADR-0001)**
Si el dispositivo de caja tiene un navegador desactualizado o restricciones de red, el flujo de US-01 puede no funcionar en produccion. Debe probarse en el dispositivo real de caja al menos una vez antes del cierre del sprint.

---

## Definition of Done del sprint

- Todas las historias comprometidas (US-08, US-01, US-02, US-04, US-03, US-06) estan implementadas, probadas y desplegadas en el entorno de produccion.
- Cada criterio de aceptacion Gherkin de las 6 historias fue ejecutado y aprobo en el entorno real o equivalente de produccion.
- El administrador configuro al menos un hotel aliado real con codigo unico y porcentaje de comision acordado (US-08).
- El cajero registro al menos un referido de prueba y verifico la confirmacion visual (US-02) y el reporte diario (US-03).
- La comision calculada por el sistema (US-04) coincide con el porcentaje configurado para el hotel en US-08.
- El hotel tiene disponible su codigo/QR imprimible generado por el sistema (US-06), listo para entregar al recepcionista.
- El tiempo de registro de US-01 fue medido en el dispositivo real de caja y quedo por debajo de 30 segundos.
- No existe deuda tecnica bloqueante para que US-05 y US-07 entren en Sprint 2.
- El PO acepto formalmente cada historia comprometida en la Sprint Review.
