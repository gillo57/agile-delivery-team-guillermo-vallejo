# Arquitectura — Sistema de referidos hoteles-restaurante

**Visión:** Una webapp ligera con capacidad offline para la caja, un backend monolítico REST y acceso diferenciado por rol sin cuentas individuales de empleados.

> Fuerza de la visión: R-10 (< 30 s), R-12 (sin login por empleado), conectividad intermitente en Galápagos y supuesto de adopción #1 del Canvas ("el cajero registra el referido aunque el restaurante esté lleno").

---

## Diagrama de componentes

```mermaid
graph TB
    classDef teal fill:#0D9488,color:#fff,stroke:#0F766E
    classDef morado fill:#7C3AED,color:#fff,stroke:#6D28D9
    classDef gris fill:#6B7280,color:#fff,stroke:#4B5563

    subgraph PRESENTACION["Capa de presentación"]
        FC["Vista Caja\n(PWA · offline-first)\nsin login por empleado"]:::teal
        FA["Vista Admin\n(autenticación administrador)"]:::morado
        FH["Vista Hotel\n(token UUID en URL · solo lectura)"]:::teal
    end

    subgraph OFFLINE["Almacenamiento local — solo Vista Caja"]
        SW["Service Worker + IndexedDB\n(caché de hoteles · cola de referidos pendientes)"]:::gris
    end

    subgraph BACKEND["Backend — monolito REST"]
        API["API REST\n(único punto de entrada)"]:::teal
        AUTH["Módulo Auth\n(solo rutas de admin)"]:::morado
        QRG["Módulo QR/Token\n(genera QR imprimible + UUID)"]:::gris
    end

    subgraph DATOS["Almacenamiento persistente"]
        DB[("Base de datos SQL\nhoteles · referidos")]:::morado
    end

    FC <--> SW
    SW -->|"sync al recuperar red"| API
    FA -->|"HTTPS autenticado"| API
    FH -->|"HTTPS + ?token=UUID"| API
    API --> AUTH
    API --> QRG
    API <--> DB
```

---

## Descripción de componentes

### Vista Caja (PWA · offline-first)
Interfaz para el cajero. Sin login de usuario (R-12). Flujo de registro: seleccionar hotel de lista → confirmar valor → guardar → confirmación visual (US-01, US-02). Opera offline: si no hay red, el referido se encola en IndexedDB y se sincroniza al recuperar la conexión. La lista de hoteles se cachea localmente al iniciar. Cita: R-10 (< 30 s), R-12 (sin login), conectividad limitada Galápagos, US-01, US-02, US-03.

### Vista Admin (autenticación del administrador)
Interfaz del administrador del restaurante. Requiere autenticación con credenciales del administrador — no hay cuentas por empleado de caja. Funciones: configurar hoteles aliados (US-08), generar QR/token UUID del hotel (US-06, US-07), ver reporte diario (US-03) y reporte mensual consolidado (US-05). Cita: US-05, US-06, US-07, US-08.

### Vista Hotel (acceso por token UUID · solo lectura)
Página pública de solo lectura accedida mediante URL con token UUID en el query string (`/hotel?token=UUID`). Sin login, sin cuenta de usuario. Muestra: número de visitas confirmadas, consumo total y comisión/beneficio acumulado del hotel. El token UUID es generado por el administrador junto al QR. No expone datos personales del huésped. Cita: US-07, R-11 (sin datos personales), R-12 (sin cuentas individuales).

### Service Worker + IndexedDB (solo en Vista Caja)
Almacenamiento local en el navegador del dispositivo de caja. Cachea la lista de hoteles aliados para operar sin red. Mantiene una cola de referidos pendientes de sincronizar; al recuperar la conexión, los envía a la API en orden. Cita: conectividad limitada Galápagos, R-10 (< 30 s — el tiempo de registro no puede depender de la latencia del servidor).

### API REST (monolito)
Único backend que sirve a los tres frontends. Módulo Auth integrado protege las rutas de administración. Módulo QR/Token genera el código imprimible y el UUID del reporte del hotel. Endpoints principales: hoteles (CRUD), referidos (registro y consulta), reportes (diario, mensual, hotel), generación de QR/token. Cita: simplicidad operativa para una operación pequeña en Galápagos.

### Base de datos SQL
Almacenamiento persistente de hoteles aliados y registros de referidos. Esquema mínimo: tabla `hoteles` y tabla `referidos` (ver ADR-0004). Soporta consultas de reporte mensual (US-05) y filtros por fecha/hotel (US-03, US-07).

---

## Decisiones de simplicidad — qué se decidió NO hacer

| Descartado | Razón |
|---|---|
| App móvil nativa | Fuera del alcance del MVP (mvp-canvas.md · "Fuera de alcance") |
| Integración con POS o sistema contable | Fuera del alcance del MVP (mvp-canvas.md · "Fuera de alcance") |
| Pagos automáticos de comisiones desde el sistema | Fuera del alcance del MVP (mvp-canvas.md · "Fuera de alcance") |
| Gestión multirestaurante | Fuera del alcance del MVP (mvp-canvas.md · "Fuera de alcance") |
| Cuentas de usuario individuales por empleado de caja | Contra R-12; el MVP lo prohíbe explícitamente |
| Microservicios o arquitectura distribuida | Innecesario para el volumen de una PyME; añade complejidad operativa en un contexto sin IT dedicado (ver ADR-0005) |
| JWT con expiración automática para reporte del hotel | UUID opaco permanente es suficiente y más simple; los datos expuestos son métricas de negocio, no datos sensibles de personas (ver ADR-0003) |
| Reglas de comisión escalonadas o por tramos | El Canvas asume porcentaje fijo como supuesto de simplicidad comercial del MVP (US-08) |
| Funciones de marketing o fidelización | Fuera del alcance del MVP (mvp-canvas.md · "Fuera de alcance") |
| Servidor local on-premise en la isla | Decisión abierta — ver open questions |

---

## Open questions de arquitectura

Las siguientes preguntas no pueden resolverse con la información disponible en el inbox y el backlog. No se convierten en componentes técnicos hasta que tengan respuesta.

1. **Dispositivo de caja:** ¿El cajero opera en tablet, smartphone o PC fija? Afecta el tamaño de los elementos táctiles de la Vista Caja y las restricciones del Service Worker según el OS. El inbox no lo especifica. (Supuesto operativo sin respuesta técnica disponible.)

2. **Duración máxima de desconexión aceptable:** El diseño offline-first encola referidos en IndexedDB. Si la desconexión dura más de un turno completo (8 h) sin sincronizar, el administrador ve datos incompletos al cierre. El inbox no define ningún SLA de conectividad en Galápagos.

3. **Alojamiento del backend:** ¿La API REST se despliega en la nube (latencia variable desde Galápagos) o en un servidor local en la isla (latencia baja, pero requiere mantenimiento técnico local)? Afecta la estrategia de sincronización offline y el tiempo de respuesta percibido. El Canvas no lo especifica.

4. **Revocación del token UUID del hotel:** Si el token se pierde o comparte accidentalmente, el MVP no define un mecanismo de revocación automática. El administrador puede regenerarlo manualmente (lo cual invalida el QR impreso del recepcionista). Este flujo de emergencia no está diseñado en el MVP y queda como riesgo operativo aceptado.

---

## Trazabilidad de decisiones

| Decisión | Fuerza / Origen |
|---|---|
| Sin login en caja | R-12, US-01 |
| Offline-first para Vista Caja | Conectividad limitada Galápagos · R-10 (< 30 s) · Supuesto adopción #1 del Canvas |
| Token UUID opaco para reporte hotel | US-07, R-11, R-12 |
| Frontend único SPA con rutas por rol | R-12 (caja sin login), US-07 (hotel sin cuenta), simplicidad de despliegue |
| Monolito REST | Simplicidad operativa · PyME · fuera del alcance: integración/multirestaurante |
| Snapshot del % de comisión en cada referido | US-08, US-04 (cambios futuros no alteran histórico) |
| No hay datos personales del huésped en ningún componente | R-11 |

---

*ADRs relacionados: ADR-0001 (frontend único), ADR-0002 (offline-first), ADR-0003 (token UUID), ADR-0004 (esquema referido), ADR-0005 (monolito REST)*
