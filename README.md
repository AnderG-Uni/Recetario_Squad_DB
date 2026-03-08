

```mermaid
flowchart TD
    %% Definición de las Capas (Subgráficos)
    
    subgraph CapaPresentacion ["🖥️ Capa de Presentación (Frontend)"]
        direction TB
        UI_Web("Plataforma Web Administradores\n(React + Vite + Bootstrap)")
        UI_Mobile("Aplicación Móvil\n(Conductores / Guardias)")
    end

    subgraph CapaNegocio ["⚙️ Capa de Negocio (Backend Node.js)"]
        direction TB
        API_Routes("Rutas / API RESTful\n(Express.js)")
        Middleware("Middlewares de Seguridad\n(Validación JWT / Clean Code)")
        Services("Servicios (Lógica de Negocio)\n(Validación QR, Cálculo de Cupos)")
        
        API_Routes --> Middleware
        Middleware --> Services
    end

    subgraph CapaDatos ["💾 Capa de Acceso a Datos"]
        direction TB
        Repositories("Repositorios\n(Abstracción de Consultas SQL)")
        Singleton("Conexión Singleton\n(Pool node-postgresql)")
        
        Repositories --> Singleton
    end

    subgraph CapaEntidades ["📦 Capa de Entidades (Transversal)"]
        Models("Estructuras de Datos\n(Usuarios, Vehículos, Registros_Parqueo)")
    end

    subgraph CapaPersistencia ["🗄️ Persistencia"]
        DB[("Base de Datos\n(PostgreSQL 17)\nTransacciones ACID")]
    end

    %% Flujo de comunicación entre capas
    UI_Web -- Peticiones HTTPS --> API_Routes
    UI_Mobile -- Peticiones HTTPS --> API_Routes
    
    Services -- Consume --> Repositories
    Singleton -- TCP/IP (Puerto 5432) --> DB
    
    %% Relación transversal con las entidades
    Services -. "Implementa" .-> Models
    Repositories -. "Mapea" .-> Models

    %% Estilos (Opcional para mejorar la visualización)
    style CapaPresentacion fill:#e3f2fd,stroke:#1e88e5,stroke-width:2px
    style CapaNegocio fill:#e8f5e9,stroke:#43a047,stroke-width:2px
    style CapaDatos fill:#fff3e0,stroke:#fb8c00,stroke-width:2px
    style CapaEntidades fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    style CapaPersistencia fill:#eceff1,stroke:#546e7a,stroke-width:2px
