# Admin Dashboard

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/ui/views/AdminPanelView.java](src/main/java/com/foodie/application/ui/views/AdminPanelView.java)

</details>

## Propósito y Alcance

Este documento describe la clase `AdminPanelView`, que sirve como la interfaz administrativa central para la aplicación Foodie. El Tablero de Administración proporciona una interfaz unificada basada en pestañas que permite a los administradores acceder a todos los componentes de gestión en una sola ubicación. Esta página cubre la arquitectura de la vista, la inyección de dependencias de servicio, el mecanismo de navegación por pestañas y la gestión del ciclo de vida de los componentes.

Para información detallada sobre los componentes de gestión individuales mostrados dentro de cada pestaña, ver:

* [UI de Gestión de Pedidos](%235.2.2) para funcionalidad de procesamiento de pedidos.
* [UI de Gestión de Productos y Menús](%235.2.3) para administración del catálogo.
* [Analíticas y Operaciones de Caja](%235.2.4) para inteligencia de negocio y conciliación de caja.

Para información sobre los flujos de trabajo administrativos habilitados por este tablero, ver [Operaciones Administrativas](%237.3).

---

## Visión General de la Arquitectura

La `AdminPanelView` implementa un patrón de aplicación de página única (SPA) usando la navegación basada en pestañas de Vaadin. La vista actúa como un contenedor y coordinador, cargando dinámicamente componentes de gestión especializados basados en la selección del usuario. Esta arquitectura permite la inicialización perezosa de componentes, uso eficiente de memoria y clara separación de preocupaciones entre funciones administrativas.

### Estructura del Componente

```mermaid
graph TB
    MainLayout["MainLayout<br/>(Cáscara de Navegación)"]
    AdminPanelView["AdminPanelView<br/>@Route('admin')"]
    
    Header["Sección Cabecera<br/>(createHeader)"]
    TabNav["Navegación Pestañas<br/>(createTabNavigation)"]
    ContentContainer["contentContainer<br/>(VerticalLayout)"]
    
    MenusTab["Pestaña Menús<br/>(Icono + Span)"]
    ProductsTab["Pestaña Productos"]
    UsersTab["Pestaña Usuarios"]
    OrdersTab["Pestaña Pedidos"]
    StatisticsTab["Pestaña Estadísticas"]
    CashClosingTab["Pestaña Control de Caja"]
    EstablishmentTab["Pestaña Establecimiento"]
    
    MenuComponent["MenuManagementComponent"]
    ProductComponent["ProductManagementComponent"]
    UserComponent["UserManagementComponent"]
    OrderComponent["OrderManagementComponent"]
    StatsComponent["SalesStatisticsComponent"]
    CashComponent["CashClosingComponent"]
    EstabComponent["EstablishmentManagementComponent"]
    
    MainLayout --> AdminPanelView
    AdminPanelView --> Header
    AdminPanelView --> TabNav
    AdminPanelView --> ContentContainer
    
    TabNav --> MenusTab
    TabNav --> ProductsTab
    TabNav --> UsersTab
    TabNav --> OrdersTab
    TabNav --> StatisticsTab
    TabNav --> CashClosingTab
    TabNav --> EstablishmentTab
    
    MenusTab -.muestra.-> MenuComponent
    ProductsTab -.muestra.-> ProductComponent
    UsersTab -.muestra.-> UserComponent
    OrdersTab -.muestra.-> OrderComponent
    StatisticsTab -.muestra.-> StatsComponent
    CashClosingTab -.muestra.-> CashComponent
    EstablishmentTab -.muestra.-> EstabComponent
    
    ContentContainer -.contiene.-> MenuComponent
    ContentContainer -.contiene.-> ProductComponent
    ContentContainer -.contiene.-> UserComponent
    ContentContainer -.contiene.-> OrderComponent
    ContentContainer -.contiene.-> StatsComponent
    ContentContainer -.contiene.-> CashComponent
    ContentContainer -.contiene.-> EstabComponent

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:41-225]()

---

## Inyección de Dependencias de Servicio

La `AdminPanelView` utiliza inyección de dependencias basada en constructor para obtener todos los servicios requeridos en la inicialización. Estos servicios son inyectados por Spring y almacenados como campos de instancia, luego pasados a componentes hijos según sea necesario. Este enfoque asegura que los componentes reciban instancias de servicio completamente inicializadas y mantiene un contexto transaccional consistente a través de la interfaz de administración.

### Servicios Inyectados

| Servicio | Propósito | Usado Por Componentes |
| --- | --- | --- |
| `MenuService` | Operaciones CRUD de menú | `MenuManagementComponent` |
| `MenuItemService` | Asociaciones menú-producto | `MenuManagementComponent` |
| `ProductService` | Gestión de catálogo de productos | `MenuManagementComponent`, `ProductManagementComponent` |
| `OrderService` | Gestión de pedidos y analíticas | `OrderManagementComponent`, `SalesStatisticsComponent` |
| `AllergenService` | Gestión de datos de alérgenos | `ProductManagementComponent` |
| `IngredientService` | Gestión de datos de ingredientes | `ProductManagementComponent` |
| `UserService` | Administración de cuentas de usuario | `UserManagementComponent` |
| `CashClosingService` | Operaciones de conciliación de caja | `CashClosingComponent` |
| `EstablishmentService` | Gestión de información del negocio | `EstablishmentManagementComponent` |

### Flujo de Dependencias

```mermaid
graph LR
    Spring["Contenedor Spring"]
    
    AdminPanelView["AdminPanelView<br/>(Inyección Constructor)"]
    
    MenuSvc["menuService"]
    MenuItemSvc["menuItemService"]
    ProductSvc["productService"]
    OrderSvc["orderService"]
    AllergenSvc["allergenService"]
    IngredientSvc["ingredientService"]
    UserSvc["userService"]
    CashSvc["cashClosingService"]
    EstabSvc["establishmentService"]
    
    MenuComp["MenuManagementComponent"]
    ProductComp["ProductManagementComponent"]
    UserComp["UserManagementComponent"]
    OrderComp["OrderManagementComponent"]
    StatsComp["SalesStatisticsComponent"]
    CashComp["CashClosingComponent"]
    EstabComp["EstablishmentManagementComponent"]
    
    Spring --> AdminPanelView
    
    AdminPanelView --> MenuSvc
    AdminPanelView --> MenuItemSvc
    AdminPanelView --> ProductSvc
    AdminPanelView --> OrderSvc
    AdminPanelView --> AllergenSvc
    AdminPanelView --> IngredientSvc
    AdminPanelView --> UserSvc
    AdminPanelView --> CashSvc
    AdminPanelView --> EstabSvc
    
    MenuSvc --> MenuComp
    MenuItemSvc --> MenuComp
    ProductSvc --> MenuComp
    ProductSvc --> ProductComp
    AllergenSvc --> ProductComp
    IngredientSvc --> ProductComp
    UserSvc --> UserComp
    OrderSvc --> OrderComp
    OrderSvc --> StatsComp
    CashSvc --> CashComp
    EstabSvc --> EstabComp

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:45-69]()

---

## Sistema de Navegación por Pestañas

El sistema de navegación utiliza el componente `Tabs` de Vaadin para proporcionar una barra de pestañas horizontal que cambia entre funciones administrativas. Cada pestaña consiste en un icono y una etiqueta de texto, estilizados con clases de utilidad Lumo para una apariencia consistente.

### Configuración de Pestañas

La navegación por pestañas se crea en el método `createTabNavigation()` [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:106-161](), el cual:

1. **Crea Instancias de Pestaña:** Cada pestaña se instancia con un `VaadinIcon` y un texto descriptivo en un `Span`.
2. **Ensambla Componente Tabs:** Todas las pestañas se añaden a un contenedor `Tabs` con estilo.
3. **Centra la Navegación:** Las pestañas se envuelven en un `HorizontalLayout` con justificación centrada.
4. **Registra Listener de Selección:** Un listener de cambio responde a los clics en las pestañas llamando al método `show*Tab()` apropiado.

### Mapeo Pestaña-a-Componente

```mermaid
graph TB
    subgraph "Capa de Navegación Pestañas"
        Tab1["menusTab<br/>(VaadinIcon.SPOON)"]
        Tab2["productsTab<br/>(VaadinIcon.PACKAGE)"]
        Tab3["usersTab<br/>(VaadinIcon.USERS)"]
        Tab4["ordersTab<br/>(VaadinIcon.CART)"]
        Tab5["statisticsTab<br/>(VaadinIcon.BAR_CHART)"]
        Tab6["cashClosingTab<br/>(VaadinIcon.WALLET)"]
        Tab7["establishmentTab<br/>(VaadinIcon.BUILDING)"]
    end
    
    subgraph "Métodos de Visualización"
        Show1["showMenusTab()"]
        Show2["showProductsTab()"]
        Show3["showUsersTab()"]
        Show4["showOrdersTab()"]
        Show5["showStatisticsTab()"]
        Show6["showCashClosingTab()"]
        Show7["showEstablishmentTab()"]
    end
    
    subgraph "Instancias de Componente"
        Comp1["MenuManagementComponent"]
        Comp2["ProductManagementComponent"]
        Comp3["UserManagementComponent"]
        Comp4["OrderManagementComponent"]
        Comp5["SalesStatisticsComponent"]
        Comp6["CashClosingComponent"]
        Comp7["EstablishmentManagementComponent"]
    end
    
    Tab1 -->|"selectedChangeListener"| Show1
    Tab2 --> Show2
    Tab3 --> Show3
    Tab4 --> Show4
    Tab5 --> Show5
    Tab6 --> Show6
    Tab7 --> Show7
    
    Show1 -->|"new + contentContainer.add()"| Comp1
    Show2 --> Comp2
    Show3 --> Comp3
    Show4 --> Comp4
    Show5 --> Comp5
    Show6 --> Comp6
    Show7 --> Comp7

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:107-161]()

---

## Contenedor de Contenido y Ciclo de Vida del Componente

El `contentContainer` es un `VerticalLayout` que sirve como punto de montaje para los componentes de gestión. Solo se muestra un componente a la vez, implementando un patrón de cambio de vista que minimiza la huella de memoria y asegura una inicialización limpia del componente.

### Flujo del Ciclo de Vida del Componente

```mermaid
sequenceDiagram
    participant User
    participant Tabs
    participant Listener as "selectedChangeListener"
    participant ShowMethod as "show*Tab()"
    participant Container as "contentContainer"
    participant OldComp as "Componente Previo"
    participant NewComp as "Componente Nuevo"
    
    User->>Tabs: Clic Pestaña
    Tabs->>Listener: Disparar selectedChangeEvent
    Listener->>ShowMethod: Llamar método apropiado
    ShowMethod->>Container: contentContainer.removeAll()
    Container->>OldComp: Desacoplar de UI
    Note over OldComp: Componente elegible<br/>para recolección basura
    ShowMethod->>NewComp: new Componente(servicios...)
    Note over NewComp: Constructor inicializa<br/>estado UI
    ShowMethod->>Container: contentContainer.add(componente)
    Container->>NewComp: Adjuntar a UI
    Note over NewComp: Componente renderizado<br/>e interactivo

```

### Patrón de Creación de Componente

Cada método `show*Tab()` sigue un patrón consistente [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:166-224]():

1. **Limpiar Contenedor:** `contentContainer.removeAll()` desacopla y descarta el componente previo.
2. **Instanciar Componente:** Crea una nueva instancia de componente con las dependencias de servicio requeridas.
3. **Añadir al Contenedor:** `contentContainer.add(componente)` adjunta y renderiza el componente.

Este patrón asegura:

* **Estado Fresco:** Cada componente inicia con un estado limpio, evitando problemas de datos obsoletos.
* **Eficiencia de Memoria:** Los componentes desacoplados pueden ser recolectados por el garbage collector.
* **Lógica Simplificada:** No hay necesidad de gestionar la reutilización de componentes o el reinicio de estado.

**Ejemplo de Implementación:**

```java
// Del método showOrdersTab()
private void showOrdersTab() {
    contentContainer.removeAll();
    OrderManagementComponent orderComponent = new OrderManagementComponent(orderService);
    contentContainer.add(orderComponent);
}

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:193-197]()

---

## Inicialización de la Vista y Estado Predeterminado

El constructor de `AdminPanelView` configura la estructura del layout y establece el estado inicial de la vista. La secuencia de inicialización es:

1. **Almacenar Referencias de Servicio:** Todos los servicios inyectados se asignan a campos de instancia.
2. **Configurar Layout:** Aplicar nombre de clase CSS, tamaño, relleno y espaciado.
3. **Construir Estructura UI:** Añadir cabecera, navegación por pestañas y contenedor de contenido.
4. **Mostrar Pestaña Predeterminada:** Llamar a `showMenusTab()` para mostrar la vista inicial.

La selección de pestaña predeterminada (Menús) está codificada en la inicialización en lugar de ser configurable, asegurando una experiencia de usuario consistente entre sesiones.

### Secuencia de Inicialización

```mermaid
graph TB
    Constructor["Constructor AdminPanelView"]
    
    StoreServices["Almacenar 9 Referencias Servicio<br/>(líneas 61-69)"]
    ConfigLayout["Configurar Propiedades Layout<br/>(líneas 71-74)"]
    AddHeader["add(createHeader())<br/>(línea 76)"]
    AddTabs["add(createTabNavigation())<br/>(línea 77)"]
    InitContainer["Inicializar contentContainer<br/>(líneas 80-85)"]
    AddContainer["add(contentContainer)<br/>(línea 85)"]
    ShowDefault["showMenusTab()<br/>(línea 88)"]
    
    Constructor --> StoreServices
    StoreServices --> ConfigLayout
    ConfigLayout --> AddHeader
    AddHeader --> AddTabs
    AddTabs --> InitContainer
    InitContainer --> AddContainer
    AddContainer --> ShowDefault

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:57-89]()

---

## Enrutamiento y Control de Acceso

La vista está configurada con anotaciones de enrutamiento de Vaadin:

* **Ruta:** `@Route(value = "admin", layout = MainLayout.class)` mapea la ruta URL `/admin` a esta vista.
* **Título de Página:** `@PageTitle("Panel de Administración | Foodie")` establece el título de la pestaña del navegador.
* **Integración de Layout:** La vista se renderiza dentro de `MainLayout`, que proporciona cabecera de navegación y funcionalidad de cierre de sesión.

El control de acceso es gestionado por la configuración de Spring Security (no visible en esta clase). La ruta está protegida y solo es accesible para usuarios con el rol `ADMIN`. Los intentos de acceso no autorizado redirigen a la página de inicio de sesión.

### Integración con MainLayout

```mermaid
graph TB
    Browser["Solicitud Navegador<br/>/admin"]
    VaadinRouter["Router Vaadin"]
    Security["Spring Security"]
    MainLayout["MainLayout<br/>(Cáscara de Navegación)"]
    AdminPanelView["AdminPanelView<br/>(Contenido)"]
    
    Header["Cabecera con Logout"]
    NavMenu["Menú Navegación"]
    Content["Área Contenido Principal"]
    
    Browser --> VaadinRouter
    VaadinRouter --> Security
    Security -->|"Autorizado"| MainLayout
    Security -->|"No Autorizado"| LoginRedirect["Redirigir a Login"]
    MainLayout --> Header
    MainLayout --> NavMenu
    MainLayout --> Content
    Content --> AdminPanelView

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:41-43]()

---

## Configuración del Layout

La vista extiende `VerticalLayout` y aplica varias configuraciones para controlar la apariencia y comportamiento:

| Configuración | Valor | Propósito |
| --- | --- | --- |
| **Clase CSS** | `"admin-panel-view"` | Habilita estilizado personalizado vía CSS externo |
| **Tamaño** | `setSizeFull()` | La vista se expande para llenar el espacio disponible |
| **Relleno** | `setPadding(true)` | Añade espaciado alrededor de los bordes de la vista |
| **Espaciado** | `setSpacing(true)` | Añade espaciado vertical entre cabecera, pestañas y contenido |
| **Ancho Contenedor Contenido** | `setWidthFull()` | El contenido llena el espacio horizontal |
| **Flex Contenedor Contenido** | `setFlexGrow(1, contentContainer)` | El contenido se expande para llenar el espacio vertical restante |

Estas configuraciones aseguran que el panel de administración proporcione una interfaz espaciosa y bien organizada que se adapta a diferentes tamaños de pantalla y dimensiones de ventana del navegador.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:71-85]()

---

## Sección de Cabecera

La cabecera se crea mediante el método `createHeader()` [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:94-101](). Actualmente, este método crea un `HorizontalLayout` centrado y vacío. La estructura de cabecera está en su lugar para futuras mejoras tales como:

* Visualización del título de página.
* Información del usuario administrador.
* Botones de acción rápida.
* Navegación breadcrumb.

La cabecera vacía se añade al layout para mantener la consistencia estructural y facilitar adiciones futuras sin requerir refactorización del layout.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:94-101]()

---

## Estilizado y Presentación de Pestañas

El componente `Tabs` se estiliza utilizando clases de utilidad Lumo para lograr una apariencia pulida:

* **Radio de Borde:** `LumoUtility.BorderRadius.MEDIUM` proporciona esquinas redondeadas.
* **Fondo:** `LumoUtility.Background.BASE` aplica el color de fondo base del tema.
* **Sombra Caja:** `LumoUtility.BoxShadow.SMALL` añade profundidad sutil con una sombra paralela.

Las pestañas se centran horizontalmente dentro de su contenedor usando `JustifyContentMode.CENTER` en el `HorizontalLayout` envolvente [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:136-138]().

Cada pestaña individual combina un `VaadinIcon` con un `Span` conteniendo texto, creando identificadores visuales claros:

```
Icon(VaadinIcon.SPOON) + Span("Menús")
Icon(VaadinIcon.PACKAGE) + Span("Productos")
...etc

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:107-138]()

---

## Resumen

La `AdminPanelView` sirve como el centro de operaciones administrativas en la aplicación Foodie. Las características clave incluyen:

* **Gestión Centralizada:** Punto de entrada único para todas las funciones administrativas.
* **Navegación Basada en Pestañas:** Siete pestañas que proporcionan acceso a áreas de gestión distintas.
* **Orquestación de Servicios:** Nueve servicios de negocio inyectados y distribuidos a componentes hijos.
* **Ciclo de Vida del Componente:** Instancias frescas de componente creadas en cada cambio de pestaña.
* **Integración de Layout:** Integrado dentro de `MainLayout` para navegación y branding consistentes.
* **Eficiencia de Memoria:** Un solo componente activo reduce la huella de memoria.
* **Extensibilidad:** El sistema de pestañas acomoda fácilmente funciones de gestión adicionales.

La arquitectura demuestra separación de preocupaciones entre navegación (AdminPanelView), lógica de negocio (servicios) y funcionalidad especializada (componentes de gestión), permitiendo desarrollo y pruebas independientes de cada característica administrativa.