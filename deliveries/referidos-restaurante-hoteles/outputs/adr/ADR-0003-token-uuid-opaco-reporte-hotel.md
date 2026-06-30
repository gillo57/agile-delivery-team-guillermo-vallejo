# ADR-0003 · Token UUID opaco permanente para acceso al reporte del hotel
**Estado:** aceptado
**Fecha:** 2026-06-30

## Contexto y fuerza

US-07 exige que el recepcionista de hotel pueda consultar un reporte de visitas confirmadas y comisión acumulada sin crear una cuenta de usuario individual (R-12) y sin solicitar datos personales (R-11). El acceso debe ser tan simple como abrir una URL: el recepcionista imprime o guarda el enlace una sola vez y lo consulta cuando quiere.

El MVP no cuenta con equipo de IT local. La gestión de tokens JWT con renovación periódica requiere que alguien entienda el ciclo de vida de los tokens y tome acciones cuando expiran — eso es una carga operativa inaceptable para el contexto.

R-12 prohíbe cuentas individuales por empleado. El recepcionista no puede autenticarse con usuario/contraseña.

## Decisión

El administrador genera un UUID v4 opaco por hotel al configurarlo (junto al QR de US-06). Este UUID se almacena en la columna `token_reporte` de la tabla `hoteles`. La URL del reporte es: `/hotel?token=<UUID>`.

Características del token:
- **Opaco:** no contiene información codificada (no es JWT); el servidor lo valida buscando el UUID en la base de datos.
- **Por hotel, no por recepcionista:** un solo token identifica al hotel, no a una persona (R-11 — sin datos personales).
- **Sin expiración automática:** es permanente durante el MVP. Si el token se filtra, el administrador puede regenerarlo manualmente desde la Vista Admin; el nuevo UUID invalida el anterior.
- **Generado junto al QR (US-06):** cuando el administrador configura un hotel aliado, el sistema genera simultáneamente el QR imprimible y la URL con token para el reporte. Son dos caras del mismo artefacto.

El reporte accedido por este token muestra solo métricas de negocio agregadas del hotel (visitas, consumo total, comisión acumulada). No expone datos de ningún huésped.

## Alternativas consideradas

- **JWT firmado con expiración (ej. 30 días)** — mayor seguridad técnica, pero requiere lógica de renovación; el recepcionista no tiene cuenta, así que no puede renovar; el administrador debería regenerar y redistribuir el QR periódicamente; añade complejidad sin beneficio proporcional dado el nivel de sensibilidad de los datos (métricas de negocio, no datos personales).
- **Enlace firmado con expiración por tiempo (HMAC)** — similar al JWT en complejidad; el vencimiento obliga al administrador a regenerar periódicamente el QR del hotel, lo que genera fricciones con los recepcionistas que ya tienen el QR impreso.
- **Login con usuario/contraseña por hotel** — viola R-12 (sin cuentas individuales por empleado) y añade fricción operativa incompatible con la fuerza de que el recepcionista entregue el código "sin entrar a ninguna plataforma en cada recomendación" (US-06).
- **Token de sesión con expiración corta (1 h)** — el recepcionista consulta el reporte esporádicamente; un token de corta duración implicaría regenerar constantemente, lo que destruye la usabilidad.

## Consecuencias

**Ganamos:** acceso sin fricción para el recepcionista (abre URL, ve datos); ningún dato personal se expone (R-11 cumplido); sin gestión de sesiones ni renovación; operación posible sin conocimientos técnicos de IT.

**Costo aceptado:** el token no expira automáticamente. Si se filtra, alguien puede ver las métricas de negocio del hotel (número de visitas, consumo, comisión) — no datos personales de huéspedes. El daño de filtración es bajo en el contexto del MVP. La revocación es manual y requiere redistribuir el QR impreso. Este riesgo operativo es aceptable para la etapa piloto.

**Trazabilidad:** US-07, US-06, R-11, R-12.
