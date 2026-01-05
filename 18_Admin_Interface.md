# Interfaz de Administración

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/ui/views/AdminPanelView.java](src/main/java/com/foodie/application/ui/views/AdminPanelView.java)

</details>

## Propósito y Alcance

La Interfaz de Administración proporciona un panel de control centralizado para que el personal del restaurante gestione todos los aspectos operativos de la aplicación Foodie. Se implementa como una aplicación de página única con una interfaz de pestañas, permitiendo a los administradores cambiar entre diferentes áreas de gestión sin sobrecarga de navegación.

Esta página proporciona una visión general arquitectónica de la estructura de la interfaz administrativa. Para documentación detallada sobre funciones de gestión específicas, consulta:

* [Tablero de Administración](%235.2.1) - Arquitectura y ciclo de vida de AdminPanelView
* [UI de Gestión de Pedidos](%235.2.2) - Seguimiento y cumplimiento de pedidos
* [UI de Gestión de Productos y Menús](%235.2.3) - Administración de catálogo
* [Analíticas y Operaciones de Caja](%235.2.4) - Inteligencia de negocio y conciliación

Para vistas orientadas al cliente, ver [Vistas Públicas](%235.1).

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:1-225]()

---

## Visión General de la Arquitectura

La interfaz de administración sigue un **patrón contenedor-componente** donde `AdminPanelView` actúa como una cáscara (shell) que carga dinámicamente componentes de gestión especializados basados en la selección de la pestaña. Esta arquitectura promueve:

* **Inicialización perezosa de componentes**: Los componentes solo se crean cuando su pestaña se selecciona por primera vez.
* **Eficiencia de recursos**: Solo un componente de gestión está activo a la vez.
* **Aislamiento de servicios**: Cada componente recibe solo los servicios que requiere.
* **Mantenibilidad**: Cada área de gestión está encapsulada en su propio componente.

La vista está enrutada en `"admin"` y usa `MainLayout` para una navegación consistente [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:41]().

### Patrón Arquitectónico

```mermaid
graph TB
    MainLayout["MainLayout<br/>(Cáscara de Navegación)"]
    AdminPanelView["AdminPanelView<br/>Ruta: /admin"]
    TabsComponent["Vaadin Tabs<br/>(Navegación por Pestañas)"]
    ContentContainer["contentContainer<br/>(VerticalLayout)"]
    
    MainLayout --> AdminPanelView
    AdminPanelView --> TabsComponent
    AdminPanelView --> ContentContainer
    
    TabsComponent -->|"selectedChangeListener"| ShowMethod["métodos showXxxTab()"]
    ShowMethod -->|"contentContainer.removeAll()"| Clear["Limpiar componente anterior"]
    ShowMethod -->|"contentContainer.add()"| LoadNew["Cargar nuevo componente"]
    
    subgraph "Grupo de Componentes"
        MenuMgmt["MenuManagementComponent"]
        ProductMgmt["ProductManagementComponent"]
        UserMgmt["UserManagementComponent"]
        OrderMgmt["OrderManagementComponent"]
        StatsMgmt["SalesStatisticsComponent"]
        CashMgmt["CashClosingComponent"]
        EstablishmentMgmt["EstablishmentManagementComponent"]
    end
    
    LoadNew -.instancia.-> MenuMgmt
    LoadNew -.instancia.-> ProductMgmt
    LoadNew -.instancia.-> UserMgmt
    LoadNew -.instancia.-> OrderMgmt
    LoadNew -.instancia.-> StatsMgmt
    LoadNew -.instancia.-> CashMgmt
    LoadNew -.instancia.-> EstablishmentMgmt

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:55-89](), [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:140-157]()

---

## Estructura de Pestañas y Navegación

La interfaz de administración organiza la funcionalidad en siete pestañas, cada una correspondiente a un dominio de gestión específico:

| Pestaña | Icono | Etiqueta | Componente | Función Principal |
| --- | --- | --- | --- | --- |
| 1 | `VaadinIcon.SPOON` | "Menús" | `MenuManagementComponent` | Configuración de menús e ítems de menú |
| 2 | `VaadinIcon.PACKAGE` | "Productos" | `ProductManagementComponent` | Gestión de catálogo de productos |
| 3 | `VaadinIcon.USERS` | "Usuarios" | `UserManagementComponent` | Administración de cuentas de usuario |
| 4 | `VaadinIcon.CART` | "Pedidos" | `OrderManagementComponent` | Seguimiento y cumplimiento de pedidos |
| 5 | `VaadinIcon.BAR_CHART` | "Estadísticas" | `SalesStatisticsComponent` | Analíticas de ventas y reportes |
| 6 | `VaadinIcon.WALLET` | "Control de Caja" | `CashClosingComponent` | Conciliación de caja registradora |
| 7 | `VaadinIcon.BUILDING` | "Establecimiento" | `EstablishmentManagementComponent` | Edición de información del negocio |

### Mapeo Pestaña-a-Componente

```mermaid
graph LR
    subgraph "Navegación Pestañas (Vaadin Tabs)"
        Tab1["menusTab<br/>VaadinIcon.SPOON"]
        Tab2["productsTab<br/>VaadinIcon.PACKAGE"]
        Tab3["usersTab<br/>VaadinIcon.USERS"]
        Tab4["ordersTab<br/>VaadinIcon.CART"]
        Tab5["statisticsTab<br/>VaadinIcon.BAR_CHART"]
        Tab6["cashClosingTab<br/>VaadinIcon.WALLET"]
        Tab7["establishmentTab<br/>VaadinIcon.BUILDING"]
    end
    
    subgraph "Métodos Manejadores"
        Method1["showMenusTab()"]
        Method2["showProductsTab()"]
        Method3["showUsersTab()"]
        Method4["showOrdersTab()"]
        Method5["showStatisticsTab()"]
        Method6["showCashClosingTab()"]
        Method7["showEstablishmentTab()"]
    end
    
    subgraph "Componentes de Gestión"
        Comp1["MenuManagementComponent"]
        Comp2["ProductManagementComponent"]
        Comp3["UserManagementComponent"]
        Comp4["OrderManagementComponent"]
        Comp5["SalesStatisticsComponent"]
        Comp6["CashClosingComponent"]
        Comp7["EstablishmentManagementComponent"]
    end
    
    Tab1 -->|"selectedChangeListener"| Method1
    Tab2 -->|"selectedChangeListener"| Method2
    Tab3 -->|"selectedChangeListener"| Method3
    Tab4 -->|"selectedChangeListener"| Method4
    Tab5 -->|"selectedChangeListener"| Method5
    Tab6 -->|"selectedChangeListener"| Method6
    Tab7 -->|"selectedChangeListener"| Method7
    
    Method1 -.instancia.-> Comp1
    Method2 -.instancia.-> Comp2
    Method3 -.instancia.-> Comp3
    Method4 -.instancia.-> Comp4
    Method5 -.instancia.-> Comp5
    Method6 -.instancia.-> Comp6
    Method7 -.instancia.-> Comp7

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:106-161](), [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:166-224]()

---

## Integración de la Capa de Servicio

`AdminPanelView` actúa como un **agregador de servicios**, inyectando nueve servicios diferentes a través de inyección por constructor y distribuyéndolos a los componentes de gestión según sea necesario. Este diseño centraliza la gestión de dependencias de servicio a nivel de vista.

### Dependencias de Servicio por Componente

```mermaid
graph TB
    subgraph "Servicios AdminPanelView (Inyectados por Constructor)"
        MenuService["MenuService"]
        MenuItemService["MenuItemService"]
        ProductService["ProductService"]
        OrderService["OrderService"]
        AllergenService["AllergenService"]
        IngredientService["IngredientService"]
        UserService["UserService"]
        CashClosingService["CashClosingService"]
        EstablishmentService["EstablishmentService"]
    end
    
    subgraph "MenuManagementComponent"
        MenuService --> MenuMgmt["MenuManagementComponent<br/>constructor"]
        MenuItemService --> MenuMgmt
        ProductService --> MenuMgmt
    end
    
    subgraph "ProductManagementComponent"
        ProductService --> ProductMgmt["ProductManagementComponent<br/>constructor"]
        AllergenService --> ProductMgmt
        IngredientService --> ProductMgmt
    end
    
    subgraph "UserManagementComponent"
        UserService --> UserMgmt["UserManagementComponent<br/>constructor"]
    end
    
    subgraph "OrderManagementComponent"
        OrderService --> OrderMgmt["OrderManagementComponent<br/>constructor"]
    end
    
    subgraph "SalesStatisticsComponent"
        OrderService --> StatsMgmt["SalesStatisticsComponent<br/>constructor"]
    end
    
    subgraph "CashClosingComponent"
        CashClosingService --> CashMgmt["CashClosingComponent<br/>constructor"]
    end
    
    subgraph "EstablishmentManagementComponent"
        EstablishmentService --> EstMgmt["EstablishmentManagementComponent<br/>constructor"]
    end

```

### Tabla de Distribución de Servicios

| Componente de Gestión | Servicios Requeridos | Propósito |
| --- | --- | --- |
| `MenuManagementComponent` | `MenuService`, `MenuItemService`, `ProductService` | Creación de menús, vinculación menú-producto, gestión de ítems destacados |
| `ProductManagementComponent` | `ProductService`, `AllergenService`, `IngredientService` | CRUD de productos, asociaciones de alérgenos/ingredientes |
| `UserManagementComponent` | `UserService` | Administración de cuentas de usuario |
| `OrderManagementComponent` | `OrderService` | Visualización de pedidos, actualizaciones de estado, generación de facturas |
| `SalesStatisticsComponent` | `OrderService` | Recuperación de datos de analíticas de ventas |
| `CashClosingComponent` | `CashClosingService` | Operaciones de caja registradora y conciliación |
| `EstablishmentManagementComponent` | `EstablishmentService` | Actualizaciones de información del negocio |

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:45-69](), [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:166-224]()

---

## Ciclo de Vida del Componente

Los componentes de gestión siguen un patrón de ciclo de vida **crear-bajo-demanda, destruir-al-cambiar**. Cada vez que un usuario selecciona una pestaña:

1. **Eliminación de componente previo**: Se llama a `contentContainer.removeAll()` para limpiar el componente actual.
2. **Instanciación de nuevo componente**: Se crea una nueva instancia del componente objetivo con los servicios requeridos.
3. **Adición de componente**: El nuevo componente se añade a `contentContainer` vía `add()`.
4. **Renderizado de componente**: El framework Vaadin renderiza el componente y adjunta los listeners de eventos.

Este patrón asegura:

* **Estado fresco**: Cada cambio de pestaña crea una nueva instancia de componente con estado reiniciado.
* **Eficiencia de memoria**: Solo existe un componente de gestión en memoria a la vez.
* **Gestión de estado simplificada**: No hay necesidad de gestionar el estado del componente a través de cambios de pestaña.

### Secuencia de Ciclo de Vida

```mermaid
sequenceDiagram
    participant User
    participant Tabs as "Vaadin Tabs"
    participant Listener as "selectedChangeListener"
    participant ShowMethod as "showXxxTab()"
    participant Container as "contentContainer"
    participant Component as "Componente de Gestión"
    
    User->>Tabs: Clic en pestaña
    Tabs->>Listener: Disparar selectedChangeEvent
    Listener->>ShowMethod: Invocar método manejador
    ShowMethod->>Container: removeAll()
    Note over Container: Componente previo destruido
    ShowMethod->>Component: new Component(servicios...)
    Note over Component: Componente inicializado
    ShowMethod->>Container: add(component)
    Container->>Component: Renderizar en UI
    Component-->>User: Mostrar interfaz de gestión

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:140-157](), [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:166-224]()

---

## Visión General de Áreas de Gestión

Cada pestaña proporciona acceso a un área de gestión especializada con funcionalidad distinta:

### 1. Menús (Gestión de Menú)

* **Componente**: `MenuManagementComponent` [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:168]()
* **Servicios**: `MenuService`, `MenuItemService`, `ProductService`
* **Funciones**: Crear/editar/eliminar menús, añadir/remover productos de menús, establecer estado destacado, configurar descuentos.
* **Detalles**: Ver [UI de Gestión de Productos y Menús](%235.2.3).

### 2. Productos (Gestión de Productos)

* **Componente**: `ProductManagementComponent` [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:177]()
* **Servicios**: `ProductService`, `AllergenService`, `IngredientService`
* **Funciones**: Operaciones CRUD de productos, asociaciones de alérgenos, gestión de ingredientes, subida de imágenes.
* **Detalles**: Ver [UI de Gestión de Productos y Menús](%235.2.3).

### 3. Usuarios (Gestión de Usuarios)

* **Componente**: `UserManagementComponent` [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:186]()
* **Servicios**: `UserService`
* **Funciones**: Ver lista de usuarios, editar roles de usuario, eliminar cuentas de usuario.
* **Detalles**: Ver [Tablero de Administración](%235.2.1).

### 4. Pedidos (Gestión de Pedidos)

* **Componente**: `OrderManagementComponent` [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:195]()
* **Servicios**: `OrderService`
* **Funciones**: Ver pedidos, filtrar por estado/fecha/usuario, actualizar estado de pedido, procesar pagos, generar facturas.
* **Detalles**: Ver [UI de Gestión de Pedidos](%235.2.2).

### 5. Estadísticas (Estadísticas de Ventas)

* **Componente**: `SalesStatisticsComponent` [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:204]()
* **Servicios**: `OrderService`
* **Funciones**: Ver ventas por fecha, analizar rendimiento de productos, rastrear tendencias de ingresos.
* **Detalles**: Ver [Analíticas y Operaciones de Caja](%235.2.4).

### 6. Control de Caja (Cierre de Caja)

* **Componente**: `CashClosingComponent` [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:213]()
* **Servicios**: `CashClosingService`
* **Funciones**: Abrir caja registradora, ver ventas diarias, cerrar caja con conciliación, ver cierres históricos.
* **Detalles**: Ver [Analíticas y Operaciones de Caja](%235.2.4).

### 7. Establecimiento (Gestión de Establecimiento)

* **Componente**: `EstablishmentManagementComponent` [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:222]()
* **Servicios**: `EstablishmentService`
* **Funciones**: Editar información del negocio (dirección, teléfono, horarios).
* **Detalles**: Ver [Tablero de Administración](%235.2.1).

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:13-19](), [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:106-128]()

---

## Estructura de la Vista

La estructura de clase de `AdminPanelView` consiste en:

### Dependencias del Constructor

Nueve servicios inyectados vía constructor [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:57-69]():

* `MenuService`, `MenuItemService` - Operaciones de menú.
* `ProductService` - Catálogo de productos.
* `OrderService` - Gestión de pedidos.
* `AllergenService`, `IngredientService` - Metadatos de productos.
* `UserService` - Administración de usuarios.
* `CashClosingService` - Operaciones de caja.
* `EstablishmentService` - Información del negocio.

### Componentes de UI

* **Layout de cabecera**: Creado por `createHeader()` [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:94-101]().
* **Navegación por pestañas**: Creada por `createTabNavigation()` [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:106-161]().
* **Contenedor de contenido**: `VerticalLayout` que aloja componentes de gestión [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:80-85]().

### Métodos Manejadores

Siete métodos para cargar componentes de gestión [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:166-224]():

* `showMenusTab()`
* `showProductsTab()`
* `showUsersTab()`
* `showOrdersTab()`
* `showStatisticsTab()`
* `showCashClosingTab()`
* `showEstablishmentTab()`

### Estado Inicial

La vista carga la pestaña Menús por defecto [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:88](): `showMenusTab()` se llama después de la inicialización.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:43-89]()

---

## Patrones de Diseño

La interfaz de administración implementa varios patrones de diseño clave:

### Patrón Contenedor-Componente

`AdminPanelView` actúa como un contenedor que aloja componentes especializados, delegando toda la lógica de negocio a los componentes hijos.

### Localizador de Servicios (Service Locator)

La vista centraliza la inyección de servicios y distribuye servicios a los componentes, actuando como un localizador de servicios ligero.

### Responsabilidad Única

Cada componente de gestión es responsable de un área de dominio única, asegurando una clara separación de preocupaciones.

### Inicialización Perezosa (Lazy Initialization)

Los componentes se crean solo cuando se necesitan, reduciendo el tiempo de carga inicial y la huella de memoria.

### Método Plantilla (Template Method)

Cada método `showXxxTab()` sigue el mismo patrón: limpiar contenedor, instanciar componente con servicios, añadir al contenedor.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:1-225]()