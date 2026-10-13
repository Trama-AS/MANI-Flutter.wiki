# Arquitectura de MANI-Flutter y Conexión SOA

## 1. Visión General de la Macroarquitectura

En el marco del refactor hacia una **arquitectura orientada a servicios (SOA) distribuida y políglota (ADR-0019)**, **`MANI-Flutter`** actúa exclusivamente como la capa de **Frontend (Presentación)** para clientes Web y dispositivos móviles.

La aplicación delega toda la lógica pesada, las reglas de negocio y los algoritmos de despacho a microservicios independientes, comunicándose a través de un único punto de entrada: el **API Gateway (NGINX)**.

```mermaid
flowchart TD
    Client["MANI-Flutter (Web / Móvil)"]
    Gateway["MANI-APIGateway (NGINX :80)"]

    Core["MANI-Node (:3000)<br/>Core, Usuarios, KYC, Tenants"]
    Rules["MANI-Rules-Java (:8080)<br/>Motor de Reglas y Tarifas"]
    Dispatch["MANI-Dispatch-DotNet (:5000)<br/>Despacho y Concurrencia"]

    DB[("Supabase / PostgreSQL")]

    Client -->|HTTP REST| Gateway
    Gateway -->|/api/v1/core/*| Core
    Gateway -->|/api/v1/rules/*| Rules
    Gateway -->|/api/v1/dispatch/*| Dispatch

    Core --> DB
    Rules -.-> Core
    Dispatch -.-> Core
```

---

## 2. Mapa de Integración vía API Gateway

`MANI-Flutter` **no realiza peticiones directas** a los puertos internos de los microservicios (`:3000`, `:8080`, `:5000`). Todas las llamadas viajan dirigidas a la URL base del Gateway (`http://<gateway-host>:80`) utilizando los siguientes prefijos:

| Prefijo de Ruta | Microservicio Destino | Capacidades Consumidas por Flutter |
| :--- | :--- | :--- |
| **`/api/v1/core/*`** | **`MANI-Node`** | Autenticación, perfiles, gestión de KYC de aliados, catálogo de categorías y detalle de tenants. |
| **`/api/v1/rules/*`** | **`MANI-Rules-Java`** | Cotización en vivo, cálculo de tarifas con recargos dinámicos y ranking de aliados para asignación. |
| **`/api/v1/dispatch/*`** | **`MANI-Dispatch-DotNet`** | Lanzamiento de órdenes, matching geográfico y confirmación atómica de aceptación (`200 OK` vs `409 Conflict`). |

---

## 3. Estándares de Petición HTTP desde Flutter

Cada solicitud originada desde el cliente frontend debe respetar las siguientes convenciones:

1. **Autenticación (JWT emitido por Supabase Auth):**
   * **Supabase Auth:** Actúa como Proveedor de Identidad (IdP). Tras `signInWithPassword()`, entrega al cliente un **JWT firmado** con claims de `sub` (usuario), `tenant_id` y `user_role`.
   * **Canalización hacia el Gateway (ADR-0027):** Flutter no invoca PostgREST ni Storage directamente. Toda petición REST al API Gateway adjunta dicho token portador:
   ```http
   Authorization: Bearer <TOKEN_JWT_DE_SESION>
   ```
2. **Trazabilidad Distribuida (Correlation ID):**
   ```http
   X-Correlation-ID: <UUID_V4>
   ```
   Generado automáticamente por el cliente HTTP (mediante interceptores en `Dio` o envoltorios en `http.Client`).
3. **Manejo de Errores Concurrenciales:**
   En la pantalla de bandeja de solicitudes del Aliado, al recibir un código **`409 Conflict`** tras intentar aceptar un servicio, la aplicación debe notificar inmediatamente: *"La solicitud acaba de ser asignada a otro profesional"*.

---

## 4. Estructura Interna del Proyecto (Clean Architecture)

El código fuente en `lib/` mantiene la separación por capas y características (*feature-first*):

```text
lib/
├── core/                  # Componentes compartidos, DI, routing y tema
│   ├── di/                # Inyección de dependencias (get_it)
│   ├── network/           # Cliente HTTP con inyección de headers (Gateway)
│   └── routing/           # Configuración de go_router
└── features/              # Módulos funcionales
    ├── auth/              # Autenticación y recuperación
    ├── profiles/          # Perfiles de usuario y verificación KYC
    ├── categories/        # Gestión de categorías del aliado
    └── services/          # Solicitud de servicios y cotización
        ├── data/          # Datasources remotos (vía Gateway) y repositorios
        ├── domain/        # Entidades, casos de uso y fallos
        └── presentation/  # Cubits/Blocs, páginas y widgets UI
```
