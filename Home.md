Wiki del Proyecto: Plataforma de Reservas de Servicios
*Espacio central de documentación y gobernanza técnica — CodeF@ctory UdeA (Edición 2026-2)*

Bienvenido al Wiki del proyecto **Plataforma de Reservas de Servicios**. Este espacio consolida la visión de negocio, la arquitectura del sistema, los lineamientos ágiles de ingeniería, la estrategia de versionamiento y los acuerdos del equipo de desarrollo avanzado. Su propósito es actuar como la **única fuente de verdad** para asegurar el alineamiento continuo del equipo, los profesores y los monitores del curso [2, 10, 12].

---

## 🧭 Tabla de Contenido de la Wiki
1. [**Gobernanza del Proyecto e Información General**](#1-gobernanza-del-proyecto-e-información-general)
2. [**Planificación de Sprints y Capacidad del Equipo**](#2-planificación-de-sprints-y-capacidad-del-equipo)
3. [**Estructura y Trazabilidad del Product Backlog (Epicas e Historias)**](#3-estructura-y-trazabilidad-del-product-backlog-épicas-e-historias)
4. [**Lineamientos de Arquitectura y Persistencia**](#4-lineamientos-de-arquitectura-y-persistencia)
   * 4.1 Diagrama de Componentes de la Arquitectura
   * 4.2 Stack Tecnológico Definido
   * 4.3 Capas Arquitectónicas Requeridas
   * 4.4 Comparativa Detallada de Candidatos de Arquitectura (Estructura de Carpetas e Implementación)
5. [**Estrategia de Branching y DevOps (Trunk-Based Development)**](#5-estrategia-de-branching-y-devops-trunk-based-development)
6. [**Estándares de Calidad (SonarCloud) y Pruebas**](#6-estándares-de-calidad-sonarcloud-y-pruebas)
7. [**Lineamientos de Seguridad Transversal (OWASP & OWASP Top 10)**](#7-lineamientos-de-seguridad-transversal-owasp--owasp-top-10)
8. [**Definiciones de Proceso (DoR, DoD y Acuerdos)**](#8-definiciones-de-proceso-dor-dod-y-acuerdos)

---

## 1. Gobernanza del Proyecto e Información General

Este desarrollo se enmarca bajo la estrategia pedagógica **Fábrica-Escuela CodeF@ctory** del programa de Ingeniería de Sistemas de la Universidad de Antioquia [2, 12]. El proyecto se define bajo el **Perfil de Equipo Avanzado**, enfocado en la construcción de una API backend robusta, segura y altamente escalable integrada a una base de datos física normalizada [10, 12].

### Datos Clave del Equipo
*   **Nombre del Proyecto:** Plataforma de Reservas de Servicios [12]
*   **Organización en Azure DevOps:** `CodeFactoryEAV10` [12]
*   **Proyecto en Azure DevOps:** `CodeFactory EAV10` [12]
*   **Canal Oficial de Teams:** CodeF@ctory - Canal de Monitoreo y Avisos (Monitores: Jerónimo Duque y Elio Mercado) [2, 12].

### Roles y Composición del Equipo
El equipo está integrado por **8 personas** con dedicación de **4 horas semanales** cada una (capacidad total de **32 horas-persona/semana**) [12]:
*   **Desarrollo (Backend y Despliegue):** 5 integrantes enfocados en arquitectura de software, infraestructura y persistencia [12].
*   **Calidad de Software (QA):** 3 integrantes integradas al equipo de desarrollo encargadas de diseñar casos de prueba en formato Gherkin, habilitar análisis estático y guiar pruebas de aceptación [10, 12].

---

## 2. Planificación de Sprints y Capacidad del Equipo

La ejecución técnica está estrictamente dividida en **3 Sprints de desarrollo** [2, 12]. A continuación, se detalla el cronograma oficial de entregas y el cálculo de capacidad vs. carga de trabajo [2, 12]:

### Calendario Oficial de Hitos de Entrega [12]
| Hito / Iteración | Fecha Oficial de Entrega | Alcance Funcional / Objetivos Clave |
| :--- | :--- | :--- |
| **Sprint 1** | **23 de Septiembre de 2026** | Setup general, diagramas iniciales (ADR, C4), modelo lógico de datos y desarrollo de **Registro (HU-01, HU-02) + Login (HU-03)** [12]. |
| **Sprint 2** | **23 de Octubre de 2026** | Flujo completo de reserva y definición de horarios (HU-04, HU-06 a HU-10). Implementación del módulo de seguridad transversal obligatorio: **RBAC (HU-17), MFA (HU-18) y Auditoría (HU-19)** [12]. |
| **Sprint 3** | **22 de Noviembre de 2026** | Casos límite y analítica: Bloqueo de agenda (HU-05), control de recursos limitados (HU-11, HU-12), historial (HU-13, HU-14) y reportes agregados (HU-15, HU-16) [12]. |

### Capacidad Operativa y Holgura [12]
*   **Sprint 1 (~2.7 semanas):** Capacidad de **~87 h-persona**. Carga estimada de **~30h** (Setup, arquitectura, ADR, DoR/DoD/SAMM, HU-01, HU-02, HU-03). **Margen de holgura: ~66%** [12].
*   **Sprint 2 (~4.3 semanas):** Capacidad de **~137 h-persona**. Carga estimada de **~83h** (HU-04, HU-06 a HU-10, HU-17 a HU-19, CI/CD, SonarCloud, modelo físico refinado, OWASP Top 10). **Margen de holgura: ~39%** [12].
*   **Sprint 3 (~4.3 semanas):** Capacidad de **~137 h-persona**. Carga por estimar tras retrospectiva de Sprint 2 (HU-05, HU-11 a HU-16, cierre de proyecto, SAMM final, lecciones aprendidas) [12].

---

## 3. Estructura y Trazabilidad del Product Backlog (Epicas e Historias)

El backlog del tablero de Azure DevOps se compone de **6 Épicas de negocio** (del caso Harvard) y una serie de historias de usuario (HU) refinadas conjuntamente por QA y Desarrollo para cumplir el estándar **INVEST** y asegurar la trazabilidad con las características de calidad de **ISO/IEC 25010** [10, 12, 13]:

### Mapa de Trazabilidad del Backlog y Flujo por Sprint [12]

```mermaid
flowchart TD
    subgraph S1["🟢 SPRINT 1 — Entrega: 23-Sept-2026"]
        A[HU-01 Registro de Cliente]
        B[HU-02 Registro de Proveedor]
        C[HU-03 Inicio de Sesión]
    end

    subgraph S2["🟡 SPRINT 2 — Entrega: 23-Oct-2026"]
        D[HU-04 Definir Horario de Atención]
        F[HU-06 Definir Duración de Servicio]
        G[HU-07 Consultar Disponibilidad]
        H{¿Franja Libre?}
        I[HU-08 Crear Reserva]
        J{¿Conflicto de Concurrencia?}
        K((Reserva Confirmada))
        M[HU-09 Cancelar Reserva]
        L[HU-10 Confirmación por Correo]
        RB[HU-17 Roles y Permisos - RBAC]
        MF[HU-18 MFA Administrativo]
        AU[HU-19 Registro de Auditoría]
        CICD[CI/CD + SonarCloud + OWASP]
    end

    subgraph S3["🔴 SPRINT 3 — Entrega: 22-Nov-2026"]
        N[HU-05 Bloquear Horario Puntual]
        O[HU-11/HU-12 Control de Recursos]
        P[HU-13/HU-14 Historial de Reservas]
        Q[HU-15/HU-16 Reportes de Ocupación]
    end

    A --> C
    B --> C
    C --> D
    C --> RB
    D --> F
    F --> G
    G --> H
    H -- Sí --> I
    H -- No --> G
    I --> J
    J -- No --> K
    J -- "Sí, pierde" --> G
    K --> M
    K --> L
    K --> CICD
    D --> N
    I --> O
    K --> P
    P --> Q
    RB --> MF
    RB --> AU

    classDef s1 fill:#d4f7d4,stroke:#2e7d32,color:#1b1b1b;
    classDef s2 fill:#fff3cd,stroke:#a67c00,color:#1b1b1b;
    classDef s3 fill:#f8d7da,stroke:#a31818,color:#1b1b1b;
    class A,B,C s1;
    class D,F,G,H,I,J,K,M,L,RB,MF,AU,CICD s2;
    class N,O,P,Q s3;
```

### Relación de Historias de Usuario Relevantes para Equipo Avanzado [10, 12]
*   **HU-17: Asignación de Roles y Permisos (RBAC):** (Épica 1 · ISO/IEC 25010: Seguridad). Permite controlar el acceso granular por endpoints en base al rol de Cliente, Proveedor o Administrador [10, 12].
*   **HU-18: Autenticación Multifactor (MFA) Administrativa:** (Épica 1 · ISO/IEC 25010: Seguridad). Requiere un segundo factor dinámico de validación para cualquier rol con accesos administrativos o sensibles [10, 12].
*   **HU-19: Registro de Auditoría de Acciones Críticas:** (Épica 1 · ISO/IEC 25010: Confiabilidad - Trazabilidad). Registra de forma inmutable quién realizó, qué acción se ejecutó (ej: cancelaciones, cambios de roles, creación de reservas) y la estampa de tiempo [10, 12].
*   **HU-12: Evitar Sobreocupación de Recursos:** (Épica 4 · ISO/IEC 25010: Confiabilidad). Control de concurrencia y límites estrictos sobre inventarios limitados (ej: salas de reuniones, insumos) [10, 12].

*(Nota: El detalle completo de los escenarios Gherkin para las 19 historias de usuario se encuentra indexado en el archivo adjunto `HU_Plataforma_Reservas_Servicios.md` en el repositorio) [12].*

---

## 4. Lineamientos de Arquitectura y Persistencia

Al ser un proyecto avanzado, se exige una arquitectura limpia, estructurada y desacoplada [10]:

### 4.1 Diagrama de Componentes de la Arquitectura (Modular Monolith por Épicas)

Para garantizar un diseño modular, testeable y alineado con los principios de Arquitectura Limpia explicados en la Clase 5, los componentes se distribuyen en paquetes cohesivos por Épica y se organizan visualmente de izquierda a derecha en el flujo de negocio, conectándose hacia abajo con la base de datos unificada:

```mermaid
flowchart LR
    %% Dirección principal de izquierda a derecha (por Épicas)

    subgraph SHARED["com.reservas.shared (Transversal)"]
        TF["TenantFilter<br/>(lee tenant_id/rol del JWT)"]
        TC["TenantContext<br/>(request-scoped)"]
        RBAC["RbacAspect<br/>(@RequiereRol)"]
        AUD["AuditoriaService"]
        JWT["JwtService"]
    end

    subgraph EPICA1["Épica 1: Gobernanza e Identidad"]
        direction TB
        subgraph TENANT["com.reservas.tenant"]
            TCtrl["TenantController"]
            TSvc["TenantService"]
            TRepo["TenantRepository (puerto)"]
        end
        subgraph USUARIO["com.reservas.usuario"]
            UCtrl["UsuarioController"]
            USvc["UsuarioService<br/>(registro, login, roles, MFA)"]
            URepo["UsuarioRepository (puerto)"]
        end
    end

    subgraph EPICA2["Épica 2: Catálogos"]
        subgraph PROFESIONAL["com.reservas.profesional"]
            PCtrl["ProfesionalController /<br/>ServicioController"]
            PSvc["ProfesionalService /<br/>CatalogoService"]
            PRepo["ProfesionalRepository /<br/>ServicioRepository (puertos)"]
        end
    end

    subgraph EPICA3["Épica 3: Agendas"]
        subgraph AGENDA["com.reservas.agenda"]
            ACtrl["AgendaController"]
            ASvc["AgendaService<br/>(horario, bloqueo, duración)"]
            ARepo["AgendaRepository (puerto)"]
        end
    end

    subgraph EPICA4["Épica 4: Reservas"]
        subgraph RESERVA["com.reservas.reserva"]
            RCtrl["ReservaController"]
            RSvc["ReservaService<br/>(disponibilidad, crear, cancelar)"]
            RRepo["ReservaRepository (puerto)"]
        end
    end

    subgraph EPICA5["Épica 5: Recursos Físicos"]
        subgraph RECURSO["com.reservas.recurso"]
            RecCtrl["RecursoController"]
            RecSvc["RecursoService"]
            RecRepo["RecursoRepository (puerto)"]
        end
    end

    subgraph EPICA6["Épica 6: Analítica"]
        subgraph REPORTE["com.reservas.reporte"]
            RepCtrl["ReporteController"]
            RepSvc["ReporteService"]
        end
    end

    %% Base de datos unificada al final del flujo
    DB[("PostgreSQL")]

    %% --- RELACIONES FUNCIONALES ---

    %% Filtro de Seguridad Transversal
    TCtrl & UCtrl & PCtrl & ACtrl & RCtrl & RecCtrl & RepCtrl -.->|"intercepta"| TF
    TF --> TC
    USvc --> JWT
    USvc --> RBAC
    RSvc --> AUD
    ASvc --> AUD
    USvc --> AUD

    %% Flujo de persistencia limpia (Services -> Repositories -> DB)
    TSvc --> TRepo --> DB
    USvc --> URepo --> DB
    PSvc --> PRepo --> DB
    ASvc --> ARepo --> DB
    RSvc --> RRepo --> DB
    RecSvc --> RecRepo --> DB
    RepSvc --> DB

    %% Validaciones entre dominios en el Core
    RSvc -.->|"valida recurso disponible"| RecSvc
    RSvc -.->|"valida franja libre"| ASvc

    %% --- RESTRICCIONES VISUALES INVISIBLES (Fuerzan el orden de Izquierda a Derecha) ---
    SHARED ~~~ EPICA1
    EPICA1 ~~~ EPICA2
    EPICA2 ~~~ EPICA3
    EPICA3 ~~~ EPICA4
    EPICA4 ~~~ EPICA5
    EPICA5 ~~~ EPICA6
    EPICA6 ~~~ DB
```

### 4.2 Stack Tecnológico Definido (Perfil Avanzado) [10]
*   **Lenguaje y Backend:** Java con Spring Boot 3.x (JDK 17 o superior) [10].
*   **Base de Datos Transaccional:** PostgreSQL. Se utiliza Supabase o Neon como proveedores de base de datos administrada en la nube [10].
*   **Despliegue de Infraestructura:** Contenerización obligatoria con Docker y despliegue del backend y base de datos con Docker Compose en Render [10].
*   **Documentación de APIs:** Generación del contrato OpenAPI / Swagger con especificación versión-compatible [10].

### 4.3 Capas Arquitectónicas Requeridas [10]
1.  **Presentación / API:** Controladores REST o Resolvers de GraphQL. Encargados de la exposición de recursos, validación estricta de payloads entrantes, versionamiento e interoperabilidad [10].
2.  **Aplicación:** Casos de uso específicos del negocio que coordinan operaciones, sin acoplar la lógica interna a los mecanismos de transporte o comunicación externos [10].
3.  **Dominio:** Núcleo de las reglas de negocio, entidades puras y políticas independientes del framework [10].
4.  **Infraestructura:** Adaptadores técnicos para la persistencia, mensajería, conexiones de red y consumo de APIs de terceros [10].

### 4.4 Comparativa Detallada de Candidatos de Arquitectura (Estructura de Carpetas e Implementación)

Para guiar la discusión del equipo técnico y registrar formalmente la evaluación del **ADR-006**, a continuación se presentan los tres modelos de arquitectura candidatos evaluados para la **Plataforma de Reservas (HU-09 - Cancelar Reserva)**, contrastados con la **Propuesta Híbrida Vigente**:

#### 1. Arquitectura en Capas Clásica con Inversión de Dependencias (Organización Técnica)
En este enfoque, el proyecto se agrupa físicamente por carpetas que representan roles tecnológicos o capas del framework. La inversión de dependencias se logra introduciendo una interfaz para el repositorio que reside en la capa de aplicación/servicios.

##### **Estructura Física de Carpetas**
```text
com.reservas
 ├── controllers/                  <-- Presentación: Todos los controllers juntos
 │    ├── UsuarioController.java
 │    └── ReservaController.java
 ├── services/                     <-- Aplicación: Lógica de casos de uso junta
 │    ├── UsuarioService.java
 │    ├── ReservaService.java      <-- Orquesta la cancelación de citas
 │    └── ports/                   <-- Interfaces (Puertos de datos)
 │         └── ReservaRepository.java
 └── infrastructure/               <-- Adaptadores: Persistencia concreta junta
      ├── models/
      │    └── ReservaEntity.java  <-- Modelo de datos (Anémico)
      └── JpaReservaRepositoryImpl.java <-- Implementa el puerto ReservaRepository
```

##### **Explicación Paso a Paso de la Implementación (HU-09)**
1. **Presentación (`ReservaController.java`):** Captura la solicitud HTTP (`DELETE /reservas/{id}`) y delega inmediatamente al servicio técnico inyectado.
2. **Aplicación (`ReservaService.java`):** Implementa la orquestación. Obtiene la entidad anémica de datos, valida la regla de cancelación (la hora actual debe ser al menos 2 horas antes de la cita) y altera su estado de forma transaccional. Depende de la interfaz `ReservaRepository` (el puerto).
3. **Persistencia (`JpaReservaRepositoryImpl.java`):** Implementa la interfaz utilizando Spring Data JPA para sincronizar el estado físico en PostgreSQL.

* **Impacto en el Proyecto:** Las pruebas unitarias de los servicios son excelentes y rápidas porque se puede mockear `ReservaRepository`. Sin embargo, la estructura técnica común genera altos conflictos de integración en Git en esquemas TBD, ya que múltiples desarrolladores editan continuamente las mismas carpetas raíz (`controllers/`, `services/`).

---

#### 2. Arquitectura Hexagonal Pura (Puertos y Adaptadores Estrictos)
Este enfoque persigue el desacoplamiento extremo del negocio. El "Core" o "Dominio" es un cilindro sagrado libre de dependencias de Spring Boot, base de datos u ORM. No se permiten anotaciones de JPA (`@Entity`, `@Table`) en la capa interna.

##### **Estructura Física de Carpetas**
```text
com.reservas.reserva
 ├── domain/                       <-- Core: Reglas de negocio puras (POJO)
 │    ├── model/
 │    │    └── Reserva.java        <-- Objeto puro (Sin anotaciones JPA ni importaciones)
 │    └── ports/
 │         ├── input/              <-- Interfaces de Entrada (Casos de Uso)
 │         │    └── CancelarReservaUseCase.java
 │         └── output/             <-- Interfaces de Salida (Persistencia)
 │              └── ReservaRepositoryPort.java
 ├── application/                  <-- Servicios de aplicación orquestadores
 │    └── CancelarReservaService.java
 └── infrastructure/               <-- Adaptadores externos (Framework, HTTP, SQL)
      ├── input/                   <-- Adaptador HTTP Controller
      │    └── ReservaRestController.java
      └── output/                  <-- Adaptador de base de datos relacional
           ├── ReservaEntity.java  <-- Clase espejo física de JPA
           ├── ReservaJpaRepository.java (Spring Data)
           ├── ReservaRepositoryAdapter.java <-- Implementa ReservaRepositoryPort
           └── ReservaMapper.java  <-- Mapper traductor (Boilerplate)
```

##### **Explicación Paso a Paso de la Implementación (HU-09)**
1. **Entrada externa:** El cliente HTTP llama a `ReservaRestController` en la capa de infraestructura.
2. **Caso de Uso:** El controlador invoca el puerto de entrada `CancelarReservaUseCase` implementado por el servicio `CancelarReservaService`.
3. **Servicio de Aplicación:** Este servicio de aplicación se comunica con el exterior usando el puerto de salida `ReservaRepositoryPort`. Obtiene el objeto de dominio puro `Reserva` traduciéndolo desde la base de datos.
4. **El "Boilerplate Tax":** Para realizar la lectura física, el adaptador `ReservaRepositoryAdapter` consulta la tabla mediante `ReservaJpaRepository` obteniendo un `ReservaEntity`. Obligatoriamente, el traductor `ReservaMapper` convierte la clase física `ReservaEntity` al objeto de dominio puro `Reserva`.
5. **Ejecución de Lógica Pura:** El dominio puro `Reserva.java` valida los criterios de tiempo (HU-09) y cambia su estado interno.
6. **Sincronización:** El servicio vuelve a llamar al puerto de salida, el cual traduce el dominio limpio de vuelta a un objeto `ReservaEntity` mediante el Mapper y lo persiste en PostgreSQL.

* **Impacto en el Proyecto:** Aislamiento perfecto del negocio. No obstante, el esfuerzo duplicado de crear y mantener Entidades, Dominios, Mappers, DTOs y sus respectivos tests unitarios consume hasta el **40% del tiempo semanal útil de un equipo pequeño de estudiantes**.

---

#### 3. Monolito Modular Puro (Empaquetado por Feature)
Este modelo prioriza la alta cohesión de negocio sobre la separación de capas de infraestructura. Todo lo relacionado con las reservas vive bajo un mismo paquete unificado. No se definen interfaces ni inversión de dependencias internas, acoplándose directamente a las implementaciones tecnológicas concretas.

##### **Estructura Física de Carpetas**
```text
com.reservas.reserva               <-- Agrupamiento estricto por dominio de negocio
 ├── ReservaController.java         <-- Controlador API directo
 ├── ReservaService.java            <-- Lógica acoplada a persistencia Spring
 ├── ReservaJpaRepository.java      <-- Repositorio concreto (Interface de Spring Data)
 └── Reserva.java                   <-- Entidad de datos / Persistencia
```

##### **Explicación Paso a Paso de la Implementación (HU-09)**
1. **Presentación Directa:** El endpoint en `ReservaController` recibe la llamada HTTP.
2. **Ejecución de Lógica Acoplada:** El `ReservaService` carga la entidad `Reserva` utilizando directamente la interfaz `ReservaJpaRepository` generada por Spring Boot.
3. **Procesamiento de Reglas:** Valida la regla de las 2 horas en el método del servicio y guarda el cambio llamando directamente a `ReservaJpaRepository.save(reserva)`.

* **Impacto en el Proyecto:** La velocidad de desarrollo inicial y la asignación de responsabilidades es máxima (mínimos conflictos de Git al separar carpetas por estudiantes). Sin embargo, al no usar inversión de dependencias interna, **no se pueden inyectar mocks de manera pura**. Para verificar que la validación de la HU-09 funcione, los tests del servicio obligan a levantar el contexto completo de Spring Boot (`@SpringBootTest`) o bases de datos físicas, ralentizando el pipeline de CI/CD drásticamente.

---

#### 4. La Propuesta Vigente (Monolito Modular con Capas e Inversión Internas y Dominio Rico JPA)
Este modelo de arquitectura unificado es la alternativa seleccionada en el proyecto. Consiste en un híbrido que combina la estructura organizativa externa del **Monolito Modular** con la testabilidad de la **Inversión de Dependencias interna** y el pragmatismo del **Dominio Rico sobre JPA** para erradicar el código boilerplate de traducción.

##### **Estructura Física de Carpetas**
```text
com.reservas.reserva               <-- Modular por Negocio (Feature)
 ├── ReservaController.java         <-- Presentación (Expone API REST)
 ├── ReservaService.java            <-- Aplicación (Orquesta y usa TenantContext)
 ├── ReservaRepository.java         <-- Puerto (Interfaz limpia del dominio)
 └── Reserva.java                   <-- Dominio Rico / Entidad JPA unificada (Core)
```

##### **Explicación Paso a Paso de la Implementación (HU-09)**
1. **Presentación Transparente:** `ReservaController` intercepta la solicitud HTTP, valida el token JWT mediante el filtro global, inyecta el `tenant_id` en el contexto e invoca al servicio de aplicación `ReservaService`.
2. **Orquestación Desacoplada:** El servicio `ReservaService` obtiene los datos utilizando el puerto limpio `ReservaRepository` (`findByIdAndTenantId`), aislando por completo la lógica del framework JPA subyacente.
3. **Ejecución de la Regla en el Dominio Rico:** En lugar de dejar el dominio vacío, la clase unificada `Reserva.java` (que contiene las anotaciones JPA básicas de base de datos) ejecuta su método rico interno:
   ```java
   public void cancelar(LocalDateTime fechaHoraActual) {
       LocalDateTime fechaHoraCita = LocalDateTime.of(this.fechaCita, this.horaCita.toLocalTime());
       if (fechaHoraActual.isAfter(fechaHoraCita.minusHours(2))) {
           throw new ValidacionNegocioException("Mínimo 2 horas de anticipación");
       }
       this.estado = EstadoReserva.CANCELLED;
   }
   ```
4. **Testabilidad Absoluta:**
   * **QA/Desarrollo** puede testear unitariamente la lógica rica de `Reserva.java` instanciándola con un simple `new Reserva(...)` en JUnit 5, ejecutando pruebas aisladas de base de datos en milisegundos.
   * **QA/Desarrollo** puede probar unitariamente el `ReservaService` inyectando un simulacro (`@Mock ReservaRepository`) con Mockito para probar la orquestación y el control multi-tenant de forma aislada, asegurando superar el 65% del Quality Gate de SonarCloud.
5. **Cero Duplicación:** Se elimina por completo la necesidad de escribir clases Entity duplicadas y mappers de traducción técnicos (boilerplate), maximizando la capacidad semanal útil de los estudiantes.

### Lineamientos de Persistencia y Bases de Datos (DBA) [10]
*   **Modelado:** Diseños conceptual, lógico y físico normalizados hasta 3FN (cualquier desnormalización debe justificarse en el ADR por rendimiento) [10].
*   **Consultas No Triviales:** Implementar joins complejos, agregaciones y filtros dinámicos con paginación determinista [10].
*   **Lógica en BD:** Incorporar al menos un **Procedimiento Almacenado** y **Triggers** de manera justificada (ej. para inyectar logs automáticos de auditoría inmutable) [10].
*   **Rendimiento:** Creación de índices optimizados basados en planes de ejecución reales (`EXPLAIN ANALYZE`) [10].

---

## 5. Estrategia de Branching y DevOps (Trunk-Based Development)

De acuerdo con el seminario técnico dictado por el profesor Juan Felipe Quintana, la estrategia de ramificación es una **decisión clave de arquitectura** que impacta la velocidad de entrega de valor al negocio [5].

### Las 6 Reglas de Oro de Trunk-Based en CodeF@ctory [5]
1.  **Ramas de Vida Corta:** Las ramas efímeras de desarrollo (`feature/` o `fix/`) deben durar menos de 24 horas y, como máximo estricto, **48 horas**. Deben eliminarse inmediatamente después de fusionarse al tronco principal (`main`) [5].
2.  **Tronco Siempre Verde:** El tronco principal (`main`) debe estar protegido. Ningún cambio puede integrarse si rompe compilación o si el análisis automatizado es fallido [5].
3.  **Revisiones de Pull Request (PR) en Horas:** Ante un PR abierto, los revisores deben priorizar y realizar el Code Review en cuestión de horas (no días), evitando bloqueos en el flujo de entrega [5].
4.  **Pruebas Automáticas Rápidas:** Las pruebas ejecutadas en el pipeline de Integración Continua (CI) deben completarse en pocos minutos. Se requiere el uso de **Mocks** (con Mockito) para aislar llamadas pesadas a APIs externas y bases de datos físicas, agilizando el flujo [5].
5.  **Uso de Feature Flags:** Para desplegar cambios de forma segura en producción sin exponer la funcionalidad a todos los usuarios simultáneamente, se pueden usar banderas lógicas (en base de datos o archivos de configuración) [5].
6.  **Historias de Usuario Pequeñas:** Se exige descomponer el trabajo en tareas e historias independientes y pequeñas para facilitar la integración continua de código libre de conflictos [5].

### Estándar de Nombres en Repositorios [10]
*   **Ramas:** `feature/<id_historia>-<descripcion_breve>` (sin mayúsculas ni caracteres especiales) [10].
*   **Formato de Código:** Convención de nombres CamelCase para Java: `PascalCase` para clases y `camelCase` para variables y métodos [10].

### 🔄 Flujo de Trabajo en GitHub (Ciclo de Vida Diario de una HU)

Para que Trunk-Based Development funcione con éxito, el equipo seguirá un proceso disciplinado y estricto desde la asignación de la tarea hasta su despliegue automatizado en producción:

```
[ Azure DevOps ]  -->  [ Local Branch ]  -->  [ PR & CI Pipeline ]  -->  [ Trunk / main ]
(Tomar HU asignada)     (Desarrollo y       (Pruebas de QA, SonarCloud    (Código fusionado,
                        pruebas locales)       y revisión por pares)        despliegue real)
```

1.  **Asignación de la HU:** El desarrollador toma una Historia de Usuario (que cumple con el *Definition of Ready* o DoR) del backlog de Azure DevOps y la mueve a la columna **"In Progress"**.
2.  **Sincronización Local:** Antes de crear una rama, el desarrollador debe sincronizar su copia local con la última versión limpia del tronco principal:
    ```bash
    git checkout main
    git pull origin main
    ```
3.  **Creación de la Rama Efímera:** Se crea la rama a partir de `main` con el estándar definido:
    ```bash
    git checkout -b feature/hu<ID>-<descripcion_breve>
    # Ejemplo:
    git checkout -b feature/hu21-aislamiento-inter-tenant
    ```
4.  **Desarrollo en Paralelo y Separado:**
    *   **Desarrollo Backend:** Programa las reglas de negocio y lógica de control dentro de su paquete modular correspondiente (ej. `src/main/java/.../modules/reservas/`).
    *   **DBA:** Agrega scripts SQL en `/db/migration/` o triggers en `/db/triggers/` para garantizar la consistencia relacional.
    *   **QA:** Escribe las pruebas unitarias y automatiza los steps en Cucumber dentro de `src/test/`.
5.  **Sincronización y Resolución Local de Conflictos:** Antes de subir la rama al servidor remoto, se deben incorporar de manera obligatoria los posibles cambios integrados en `main` por otros compañeros de equipo:
    ```bash
    git checkout main
    git pull origin main
    git checkout feature/hu21-aislamiento-inter-tenant
    git merge main
    # Resuelve conflictos locales de forma segura en su entorno local y vuelve a probar el código
    ```
6.  **Publicación de la Rama y Creación del Pull Request (PR):** Se empujan los cambios al servidor remoto en GitHub:
    ```bash
    git push -u origin feature/hu21-aislamiento-inter-tenant
    ```
    Al crear el PR en GitHub hacia `main`, el desarrollador **debe vincular la HU de Azure DevOps** incluyendo en el título o descripción del PR la sintaxis **`AB#<ID_HU>`** (ej. `AB#21`), habilitando la trazabilidad extremo a extremo.
7.  **Ejecución del Pipeline de CI Automatizado:** GitHub Actions intercepta el PR y ejecuta de forma transparente:
    *   Compilación de Spring Boot 3.x.
    *   Ejecución de todas las pruebas unitarias y de integración.
    *   Análisis estático en **SonarCloud**. Si no se cumple con el Quality Gate (cobertura >= 65%, 0 vulnerabilidades críticas, etc.), el PR queda bloqueado físicamente para su fusión.
8.  **Revisión por Pares (Peer Review):** Un compañero de desarrollo o el de Arquitectura inspecciona visualmente el código y las pruebas (patrón AAA) en GitHub. Con al menos una aprobación manual y el pipeline de CI en verde, el desarrollador fusiona el PR.
9.  **Despliegue Continuo (CD) y Cierre:** El pipeline de entrega continua (CD) compila el artefacto final y lo despliega automáticamente en la nube de **Render**. QA valida el comportamiento del endpoint desplegado, confirma el cumplimiento del *Definition of Done* (DoD) y la tarjeta de la HU se mueve a **\"Done\"** en Azure DevOps.

---

## 6. Estándares de Calidad (SonarCloud) y Pruebas

El equipo de Calidad, de manera integrada con el desarrollo, verificará continuamente la salud técnica del código mediante el análisis de estático en **SonarCloud** [5, 10, 12]:

### Umbrales Mínimos del Quality Gate [10]
*   **Cobertura de Pruebas Unitarias:** Mayor o igual al **65%** [10].
*   **Vulnerabilidades:** **0** vulnerabilidades críticas o mayores (0 Critical / Blocker) [10].
*   **Deuda Técnica:** Tiempo de remediación máximo de **2 días** [10].
*   **Complejidad Ciclomática:** Menor de **50** por clase [10].
*   **Código Duplicado:** **0%** (o minimizado al límite técnico permitido por el framework) [10].

### Estrategia de Pruebas [10]
*   **Patrón AAA:** Todas las pruebas unitarias y de integración deben seguir la estructura *Arrange-Act-Assert* [10].
*   **Trazabilidad Gherkin:** Las pruebas de aceptación deben automatizarse basándose fielmente en los escenarios Dado-Cuando-Entonces redactados en las historias de usuario [10, 12].

---

## 7. Lineamientos de Seguridad Transversal (OWASP & OWASP Top 10)

El desarrollo del backend robusto integra el principio de **Seguridad desde el Diseño (Security by Design)** aplicando controles para mitigar los riesgos del OWASP Top 10 [10]:

1.  **Control de Acceso Completo (RBAC):** Autorización verificada estrictamente en el lado del servidor, endpoint por endpoint. No se confía en validaciones del lado del cliente [10].
2.  **Criptografía y Sesiones:** Contraseñas hasheadas mediante algoritmos robustos en backend (BCrypt). Tokens JWT firmados, con expiración configurada corta y rotación de secretos inyectados como variables de entorno ocultas [10].
3.  **Prevención de Inyecciones:** Consultas SQL parametrizadas o mapeadas de forma segura a través de ORM (Spring Data JPA) para impedir inyecciones SQL. Validación obligatoria de payloads de entrada [10].
4.  **Gestión de Vulnerabilidades (SCA y SAST):** Ejecución del pipeline de seguridad para detectar dependencias desactualizadas o vulnerables y secretos expuestos accidentalmente en Git [10].

---

## 8. Definiciones de Proceso (DoR, DoD y Acuerdos)

Para garantizar un flujo de trabajo predecible y profesional, el equipo opera bajo dos contratos de calidad de proceso [12]:

### Definition of Ready (DoR) [12]
Un elemento del backlog (User Story) solo puede ser planificado y comprometido en un Sprint si cumple con:
*   Está redactado bajo el formato *Como / Quiero / Para* [12].
*   Cuenta con criterios de aceptación explícitamente detallados en sintaxis **Gherkin** (Dado-Cuando-Entonces) por el equipo de QA [10, 12].
*   Es independiente, estimable en puntos de historia y pequeña para entregarse en menos de un sprint [12].
*   Tiene identificadas sus dependencias técnicas y de persistencia relacional [10, 12].

### Definition of Done (DoD) [10, 12]
Una historia de usuario se considera **100% terminada** únicamente si:
*   El código correspondiente pasa la revisión de pares (Pull Request aprobado por al menos un compañero) [10].
*   Compila correctamente y pasa todas las pruebas automatizadas del pipeline de CI (GitHub Actions) [5, 10].
*   Cumple con el **Quality Gate de SonarCloud** (cobertura >= 65%, 0 fallas críticas, duplicación nula) [10].
*   Se encuentra completamente desplegado y funcionando en el entorno de pruebas en la nube (Render) [10].
*   Los scripts SQL de base de datos están versionados y actualizados en el repositorio [10].
*   QA ha ejecutado y validado satisfactoriamente los escenarios Gherkin comprometidos [10, 12].
*   Se actualizó la documentación en la wiki y el contrato OpenAPI en caso de cambios en los endpoints [10].
*   No posee defectos críticos abiertos y pasa las pruebas básicas de seguridad de endpoints [10].

---
*Para reportar dudas, problemas con el pipeline o requerimientos especiales con los entornos de nube, contacta directamente a los monitores en el LIS o a través de Microsoft Teams.* [2, 10].