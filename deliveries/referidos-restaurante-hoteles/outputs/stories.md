# Historias refinadas — Sistema de referidos hoteles-restaurante

> **Orden de construccion:** US-08 se lista primero porque es el enabler del que
> dependen US-01, US-04, US-06 y US-07. Pertenece a E-02 pero debe construirse
> en primera iteracion para desbloquear todas las demas historias.

---

### US-08 · Configurar hotel aliado (codigo + % fijo)   ·   E-02   ·   3 pts

**Como** administrador del restaurante, **quiero** dar de alta cada hotel aliado con un codigo unico y su porcentaje de comision, **para** que el cajero pueda seleccionarlo de una lista y el sistema calcule comisiones con datos configurados, sin escribir nombres a mano.

Criterios de aceptacion:
- Dado que el administrador crea un hotel aliado, cuando guarda el registro, entonces el sistema almacena el nombre del hotel, un codigo unico no repetido y su porcentaje de comision fijo, y el hotel queda disponible en la lista de seleccion de caja.
- Dado que el administrador define el porcentaje de comision de un hotel, cuando lo configura, entonces el sistema almacena un unico porcentaje fijo por hotel y no admite reglas escalonadas ni por tramos (supuesto de simplicidad comercial del MVP, segun mvp-canvas.md).
- Dado que el administrador edita el porcentaje de comision de un hotel, cuando guarda el cambio, entonces el nuevo porcentaje aplica solo a registros futuros y no altera los referidos ya registrados.
- Dado que ya existe un hotel con un codigo, cuando el administrador intenta crear otro con el mismo codigo, entonces el sistema lo rechaza con un mensaje claro.

Origen: mvp:funcionalidad-1, req:R-02, req:R-04, us:US-04, us:US-06

---

## E-01 · El cajero registra el referido sin frenar la caja

### US-01 · Registrar referido en caja (seleccion de lista)   ·   E-01   ·   5 pts

**Como** cajero / personal operativo, **quiero** seleccionar el hotel aliado de una lista al cerrar una cuenta y asociarlo al valor consumido sin escribir nada manualmente, **para** registrar el referido en menos de 30 segundos y no perder el dato al cierre por olvido o error de tipeo.

Criterios de aceptacion:
- Dado que hay una cuenta abierta, cuando el cajero inicia el registro del referido, entonces el sistema muestra la lista completa de hoteles aliados con su codigo sin requerir texto libre.
- Dado que el cajero selecciona un hotel, cuando confirma la seleccion, entonces el sistema asocia ese hotel a la cuenta/mesa actual y registra el valor consumido de la transaccion.
- Dado que el cajero ejecuta el flujo de registro, cuando se mide el tiempo desde que inicia el paso hasta la confirmacion, entonces este se completa en menos de 30 segundos (req:R-10); este umbral es el criterio de rendimiento aceptable para alta demanda.
- Dado que es la primera version del sistema, cuando el cajero registra un referido, entonces no se le exige iniciar sesion con una cuenta de usuario individual por empleado (req:R-12).

Origen: us:US-01, req:R-01, req:R-02, req:R-03, req:R-10, req:R-12, mvp:funcionalidad-2

---

### US-02 · Confirmacion visual del referido registrado   ·   E-01   ·   2 pts

**Como** cajero / personal operativo, **quiero** ver una confirmacion visual inmediata despues de registrar el referido, **para** saber que el dato quedo guardado correctamente y no quedarme con dudas al cierre.

Criterios de aceptacion:
- Dado que el cajero completo el registro del referido, cuando el sistema lo guarda, entonces muestra un mensaje de confirmacion con el nombre del hotel, el valor de la cuenta y la fecha.
- Dado que el registro falla, cuando ocurre el error, entonces el sistema muestra un mensaje de error claro y no cierra el formulario ni pierde lo ingresado.

Origen: us:US-02, req:R-05, mvp:funcionalidad-3

---

### US-03 · Reporte diario de referidos para el cajero   ·   E-01   ·   3 pts

**Como** cajero / personal operativo, **quiero** ver al cierre del dia una lista de todos los referidos registrados en la jornada, **para** revisar si falta alguno antes de terminar el turno y no perder informacion al cierre.

Criterios de aceptacion:
- Dado que es el cierre del dia, cuando el cajero consulta el reporte diario, entonces el sistema muestra para cada referido del dia: hotel, mesa/cuenta, valor consumido y comision estimada.
- Dado que no hay referidos registrados en el dia, cuando el cajero consulta el reporte, entonces el sistema lo indica claramente y no muestra una pantalla vacia sin contexto.

Origen: us:US-03, req:R-06, mvp:funcionalidad-4

---

## E-02 · El administrador liquida comisiones con datos reales

### US-04 · Calculo automatico de comision por referido   ·   E-02   ·   3 pts

**Como** administrador del restaurante, **quiero** que el sistema calcule automaticamente la comision de cada referido aplicando el porcentaje acordado con cada hotel, **para** eliminar el calculo manual y evitar errores o reclamos al liquidar.

Criterios de aceptacion:
- Dado que se registra un referido con hotel y valor consumido, cuando el sistema guarda el registro, entonces calcula y muestra la comision aplicando el porcentaje fijo configurado para ese hotel.
- Dado que el porcentaje de comision de un hotel cambia, cuando el administrador lo actualiza, entonces los registros futuros usan el nuevo porcentaje y los anteriores no se modifican.

Origen: us:US-04, req:R-04

---

### US-05 · Reporte mensual consolidado por hotel aliado   ·   E-02   ·   5 pts

**Como** administrador del restaurante, **quiero** ver un reporte mensual consolidado por hotel con numero de referidos, ventas totales, ticket promedio, comision acumulada y estado de actividad, **para** liquidar cuentas con evidencia real y detectar alianzas inactivas para tomar accion.

Criterios de aceptacion:
- Dado que el administrador abre el reporte mensual, cuando selecciona el periodo, entonces el sistema muestra por cada hotel aliado: cantidad de referidos, ventas totales, ticket promedio y comision total del periodo.
- Dado que un hotel no genero ningun referido en el periodo, cuando aparece en el reporte, entonces se marca como 'sin actividad' para que el administrador pueda actuar.

Origen: us:US-05, req:R-07, mvp:funcionalidad-5

---

## E-03 · El hotel activa y mide el canal de referido

### US-06 · QR o codigo imprimible por hotel (sin login del recepcionista)   ·   E-03   ·   3 pts

**Como** recepcionista de hotel, **quiero** contar con un codigo fijo o QR descargable e imprimible de mi hotel para entregarlo al huesped sin entrar a ninguna plataforma en cada recomendacion, **para** dar la recomendacion en menos de un minuto con el minimo esfuerzo operativo.

Criterios de aceptacion:
- Dado que el administrador configura un hotel aliado, cuando genera el codigo del hotel, entonces el sistema produce un QR o codigo alfanumerico unico e imprimible sin requerir login del recepcionista.
- Dado que el recepcionista tiene el QR o codigo impreso, cuando se lo entrega al huesped, entonces el huesped puede mostrarlo en el restaurante sin dar ningun dato personal sensible (cedula, pasaporte, correo) (req:R-11).
- Dado que el recepcionista entrega el codigo, cuando se mide el esfuerzo, entonces el proceso no toma mas de un minuto ni requiere ingresar a una plataforma (req:R-11).

Origen: us:US-06, req:R-08, req:R-11, mvp:funcionalidad-6

---

### US-07 · Reporte del hotel via token unico (sin cuenta personal)   ·   E-03   ·   3 pts

**Como** recepcionista de hotel, **quiero** consultar un reporte simple de visitas confirmadas y beneficio acumulado de mi hotel, **para** saber si la alianza esta generando resultados y si vale la pena seguir recomendando.

Criterios de aceptacion:
- Dado que el administrador configura un hotel aliado, cuando genera el acceso al reporte del hotel, entonces el sistema produce una URL con token unico por hotel que el recepcionista puede usar sin crear una cuenta de usuario individual (req:R-12); este token es generado junto con el QR del hotel.
- Dado que el recepcionista accede al reporte mediante la URL con token unico, cuando lo consulta, entonces ve: numero de huespedes que fueron al restaurante, consumo total y comision/beneficio acumulado a favor del hotel.
- Dado que no hay visitas registradas aun, cuando el recepcionista consulta el reporte, entonces ve un estado 'sin visitas registradas' y no una pantalla de error.

Origen: us:US-07, req:R-09
