# Capa de Interfaz de Usuario

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/ui/MainLayout.java](src/main/java/com/foodie/application/ui/MainLayout.java)
* [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java](src/main/java/com/foodie/application/ui/components/CashClosingComponent.java)
* [src/main/java/com/foodie/application/ui/views/AdminPanelView.java](src/main/java/com/foodie/application/ui/views/AdminPanelView.java)
* [src/main/java/com/foodie/application/ui/views/MainView.java](src/main/java/com/foodie/application/ui/views/MainView.java)

</details>

## Propósito y Alcance

Este documento describe la capa de presentación de la aplicación Foodie, que está construida usando el framework Vaadin 24+ para renderizado de UI Java del lado del servidor. La Capa de Interfaz de Usuario abarca todas las clases de vistas, componentes, layouts y mecanismos de enrutamiento que proporcionan tanto interfaces orientadas al cliente como administrativas. Es responsable de renderizar HTML/CSS/JavaScript en el navegador, gestionar interacciones de usuario y comunicarse con la capa de servicios ([#4]()).

Para información sobre las vistas públicas específicas (landing page, menú, checkout), consulta [[Vistas Públicas|14_Public_Views]]. Para detalles sobre la funcionalidad de la interfaz administrativa, consulta [[Interfaz de Administración|18_Admin_Interface]]. Para componentes UI compartidos como carrito y diálogos de pago, consulta [[Componentes Compartidos|23_Shared_Components]]. La integración con la capa de servicios está documentada en [[Capa de Servicio|7_Capa_de_Servicio]].

## Visión Arquitectónica

La Capa de UI sigue el modelo de renderizado del lado del servidor de Vaadin, donde los componentes de UI se definen en Java y se sincronizan automáticamente con el navegador a través de conexiones WebSocket. Esta arquitectura elimina la necesidad de APIs REST separadas o frameworks de JavaScript del lado del cliente para operaciones CRUD estándar.

### Patrones Arquitectónicos Clave

| Patrón | Implementación | Propósito |
| --- | --- | --- |
| **AppLayout** | `MainLayout` extiende `AppLayout` | Proporciona un contenedor de navegación consistente para todas las vistas |
| **Inyección de Dependencias** | Spring `@Route` con inyección por constructor | Las vistas reciben dependencias de servicio vía Spring DI |
| **Navegación por Pestañas** | `AdminPanelView` con componente `Tabs` | Organiza secciones de admin sin recargas de página |
| **Reusabilidad de Componentes** | Componentes compartidos en `ui/components/` | Reduce duplicación a través de las vistas |
| **Estado de Sesión** | `VaadinSession` para almacenamiento del carrito | Mantiene estado específico del usuario en el lado del servidor |
| **Enrutamiento** | Anotaciones `@Route` | Mapea URLs a clases de vista |

### Arquitectura de la Capa de UI

```mermaid
graph TB
    Browser["Navegador<br/>(HTML/JS)"]

    subgraph "UI Vaadin Lado del Servidor"
        MainLayout["MainLayout<br/>envoltorio AppLayout"]

        subgraph "Vistas Públicas"
            MainView["MainView<br/>@Route('')"]
            MenuView["MenuView<br/>@Route('foodmenu')"]
            CheckoutView["CheckoutView<br/>@Route('checkout')"]
            MyOrdersView["MyOrdersView<br/>@Route('myorders')"]
            ProfileView["ProfileView<br/>@Route('profile')"]
        end

        subgraph "Vistas Admin"
            AdminPanelView["AdminPanelView<br/>@Route('admin')"]
        end

        subgraph "Componentes Admin"
            MenuMgmt["MenuManagementComponent"]
            ProductMgmt["ProductManagementComponent"]
            UserMgmt["UserManagementComponent"]
            OrderMgmt["OrderManagementComponent"]
            SalesStats["SalesStatisticsComponent"]
            CashClosing["CashClosingComponent"]
            EstablishmentMgmt["EstablishmentManagementComponent"]
        end

        subgraph "Componentes Compartidos"
            ShoppingCart["ShoppingCartComponent"]
            PaymentGateway["PaymentGatewayComponent"]
            InvoiceDialog["InvoiceDialogComponent"]
        end
    end

    subgraph "Capa de Servicio"
        Services["OrderService<br/>ProductService<br/>CartService<br/>UserService<br/>etc."]
    end

    Browser <-->|"WebSocket/HTTP"| MainLayout

    MainLayout -.envuelve.-> MainView
    MainLayout -.envuelve.-> MenuView
    MainLayout -.envuelve.-> CheckoutView
    MainLayout -.envuelve.-> MyOrdersView
    MainLayout -.envuelve.-> ProfileView
    MainLayout -.envuelve.-> AdminPanelView

    AdminPanelView -->|"carga dinámicamente"| MenuMgmt
    AdminPanelView -->|"carga dinámicamente"| ProductMgmt
    AdminPanelView -->|"carga dinámicamente"| UserMgmt
    AdminPanelView -->|"carga dinámicamente"| OrderMgmt
    AdminPanelView -->|"carga dinámicamente"| SalesStats
    AdminPanelView -->|"carga dinámicamente"| CashClosing
    AdminPanelView -->|"carga dinámicamente"| EstablishmentMgmt

    MainLayout -->|"contiene"| ShoppingCart
    CheckoutView -.usa.-> PaymentGateway
    MyOrdersView -.usa.-> InvoiceDialog
    OrderMgmt -.usa.-> PaymentGateway
    OrderMgmt -.usa.-> InvoiceDialog

    MainView --> Services
    MenuView --> Services
    CheckoutView --> Services
    MyOrdersView --> Services
    ProfileView --> Services
    AdminPanelView --> Services
    MenuMgmt --> Services
    ProductMgmt --> Services
    UserMgmt --> Services
    OrderMgmt --> Services
    SalesStats --> Services
    CashClosing --> Services
    EstablishmentMgmt --> Services
    ShoppingCart --> Services

```

**Fuentes:** [src/main/java/com/foodie/application/ui/MainLayout.java](), [src/main/java/com/foodie/application/ui/views/AdminPanelView.java]()

## MainLayout - Framework de Navegación

`MainLayout` extiende `AppLayout` de Vaadin y sirve como el contenedor de navegación persistente para todas las vistas enrutadas. Proporciona la barra de cabecera, la visualización del carrito de compras y la UI de autenticación de usuario.

### Estructura del Componente

```mermaid
graph TB
    MainLayout["MainLayout<br/>extiende AppLayout"]

    subgraph "Componentes de Cabecera"
        Title["RouterLink a MainView<br/>'Foodie 🍔'"]
        ShoppingCart["ShoppingCartComponent<br/>(siempre visible)"]
        AuthUI["UI Autenticación"]

        subgraph "Usuario Autenticado"
            Avatar["Avatar<br/>con ContextMenu"]
            ProfileMenu["Perfil"]
            OrdersMenu["Mis Pedidos"]
            AdminMenu["Panel de Administración<br/>(solo admin)"]
            LogoutMenu["Cerrar Sesión"]
        end

        subgraph "Usuario Invitado"
            LoginBtn["Botón Iniciar Sesión"]
        end
    end

    MainLayout -->|"createHeader()"| Title
    MainLayout -->|"createHeader()"| ShoppingCart
    MainLayout -->|"condicional"| AuthUI

    AuthUI -.autenticado.-> Avatar
    Avatar --> ProfileMenu
    Avatar --> OrdersMenu
    Avatar --> AdminMenu
    Avatar --> LogoutMenu

    AuthUI -.invitado.-> LoginBtn

    ShoppingCart -->|"refreshCart()"| MainLayout

```

**Fuentes:** [src/main/java/com/foodie/application/ui/MainLayout.java:1-141]()

### Constructor e Inyección de Dependencias

El constructor recibe `CartService` y `UserService` vía inyección de dependencias de Spring:

```java
public MainLayout(CartService cartService, UserService userService)

```

[src/main/java/com/foodie/application/ui/MainLayout.java:30-33]()

### Lógica de Creación de Cabecera

El ensamblaje de la cabecera sigue este flujo:

1. **Enlace de Título**: Crea un `RouterLink` a `MainView.class` con el texto "Foodie 🍔" [src/main/java/com/foodie/application/ui/MainLayout.java:47-56]().
2. **Carrito de Compras**: Instancia `ShoppingCartComponent` [src/main/java/com/foodie/application/ui/MainLayout.java:59]().
3. **Verificación de Autenticación**: Llama a `userService.getCurrentUser()` [src/main/java/com/foodie/application/ui/MainLayout.java:76]().
4. **UI Condicional**: Renderiza el menú de avatar si está autenticado, o botón de login si es invitado [src/main/java/com/foodie/application/ui/MainLayout.java:77-126]().

### Comportamiento de la UI de Autenticación

| Estado Usuario | Elementos UI | Opciones de Navegación |
| --- | --- | --- |
| **Invitado** | Botón "Iniciar Sesión" con `VaadinIcon.USER` | Navegar a `/login` |
| **Cliente** | Avatar con menú contextual | Perfil, Mis Pedidos, Cerrar Sesión |
| **Admin** | Avatar con menú extendido | Perfil, Mis Pedidos, Panel Admin, Cerrar Sesión |

La lógica de detección de administrador verifica el nombre del rol:

```java
if (currentUser.getRole() != null && "admin".equalsIgnoreCase(currentUser.getRole().getName()))

```

[src/main/java/com/foodie/application/ui/MainLayout.java:97-101]()

### Mecanismo de Actualización del Carrito

`MainLayout` proporciona un método público `refreshCart()` que las vistas pueden llamar después de modificaciones en el carrito:

[src/main/java/com/foodie/application/ui/MainLayout.java:135-139]()

Este método es invocado por vistas como `MenuView` después de añadir ítems al carrito para actualizar el contador visualizado.

**Fuentes:** [src/main/java/com/foodie/application/ui/MainLayout.java:1-141]()

## Enrutamiento de Vistas e Integración de Layout

Todas las vistas especifican su layout usando el parámetro `layout` de la anotación `@Route`:

```java
@Route(value = "admin", layout = MainLayout.class)

```

[src/main/java/com/foodie/application/ui/views/AdminPanelView.java:41]()

La excepción es `MainView`, que usa la ruta vacía `@Route("")` sin especificación explícita de layout [src/main/java/com/foodie/application/ui/views/MainView.java:23]().

### Tabla de Mapeo de Rutas

| Ruta URL | Clase Vista | Layout | Nivel Acceso |
| --- | --- | --- | --- |
| `""` | `MainView` | `MainLayout` Implícito | Público |
| `"foodmenu"` | `MenuView` | `MainLayout` | Público |
| `"checkout"` | `CheckoutView` | `MainLayout` | Autenticado |
| `"myorders"` | `MyOrdersView` | `MainLayout` | Autenticado |
| `"profile"` | `ProfileView` | `MainLayout` | Autenticado |
| `"admin"` | `AdminPanelView` | `MainLayout` | Solo Admin |
| `"login"` | `LoginView` | Ninguno | Público |

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:41](), [src/main/java/com/foodie/application/ui/views/MainView.java:23]()

## Estructura de la Landing Page

`MainView` sirve como la página de aterrizaje en la ruta raíz y consiste en cinco secciones distintas dispuestas verticalmente.

### Composición de Secciones de MainView

```mermaid
graph TB
    MainView["MainView<br/>extiende HorizontalLayout<br/>@Route('')"]

    LandingPage["VerticalLayout<br/>createLandingPage()"]

    HeroSection["Sección Hero<br/>altura 400px<br/>fondo PRIMARY_10"]
    AboutSection["Sección Sobre Nosotros<br/>padding XLARGE"]
    SpecialtiesSection["Sección Especialidades<br/>fondo CONTRAST_5"]
    WhySection["Sección Beneficios<br/>padding XLARGE"]
    FooterSection["Sección Pie de Página<br/>fondo CONTRAST_10"]

    MainView --> LandingPage

    LandingPage --> HeroSection
    LandingPage --> AboutSection
    LandingPage --> SpecialtiesSection
    LandingPage --> WhySection
    LandingPage --> FooterSection

    subgraph "Componentes Hero"
        HeroTitle["H1: Bienvenido a Casa Manteca"]
        HeroSubtitle["H2: Tradición gaditana desde 1953"]
        OrderCTA["Botón: Realiza tu Pedido Online<br/>navigate('foodmenu')"]
    end

    HeroSection --> HeroTitle
    HeroSection --> HeroSubtitle
    HeroSection --> OrderCTA

    subgraph "Cuadrícula Especialidades"
        Specialty1["Montaditos de Atún<br/>VaadinIcon.SPOON"]
        Specialty2["Jamón Ibérico<br/>VaadinIcon.CUTLERY"]
        Specialty3["Conservas Gourmet<br/>VaadinIcon.PACKAGE"]
    end

    SpecialtiesSection --> Specialty1
    SpecialtiesSection --> Specialty2
    SpecialtiesSection --> Specialty3

    subgraph "Cuadrícula Beneficios"
        Benefit1["Comodidad<br/>VaadinIcon.CLOCK"]
        Benefit2["Entrega Rápida<br/>VaadinIcon.TRUCK"]
        Benefit3["Pago Seguro<br/>VaadinIcon.CREDIT_CARD"]
        Benefit4["Calidad Garantizada<br/>VaadinIcon.STAR"]
    end

    WhySection --> Benefit1
    WhySection --> Benefit2
    WhySection --> Benefit3
    WhySection --> Benefit4

    subgraph "Componentes Pie de Página"
        EstablishmentInfo["EstablishmentService<br/>getEstablishment()"]
        Address["Párrafo: Dirección"]
        Phone["Párrafo: Teléfono"]
    end

    FooterSection --> EstablishmentInfo
    FooterSection --> Address
    FooterSection --> Phone

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:35-219]()

### Implementación de la Sección Hero

La sección hero usa clases de utilidad de Vaadin para estilizado y centra el contenido:

[src/main/java/com/foodie/application/ui/views/MainView.java:37-67]()

El botón "Realiza tu Pedido Online" navega a la vista del menú:

```java
orderCTAButton.addClickListener(e -> getUI().ifPresent(ui -> ui.navigate("foodmenu")));

```

[src/main/java/com/foodie/application/ui/views/MainView.java:64]()

### Tarjetas de Especialidad y Beneficio

Ambas secciones usan métodos de fábrica `createSpecialtyCard()` y `createBenefitCard()` que devuelven componentes `VerticalLayout` estilizados con:

* Icono en la parte superior (usando valores enum `VaadinIcon`).
* Título en negrita (`H3`).
* Texto de descripción (`Div` con color de texto secundario).
* Estilo tipo tarjeta (padding, radio de borde, sombra).

[src/main/java/com/foodie/application/ui/views/MainView.java:221-296]()

### Pie de Página con Datos Dinámicos del Establecimiento

El pie de página recupera información del establecimiento vía `EstablishmentService`:

```java
var establishment = establishmentService.getEstablishment();

```

[src/main/java/com/foodie/application/ui/views/MainView.java:198]()

Y muestra la dirección y teléfono con valores por defecto seguros contra nulos:

[src/main/java/com/foodie/application/ui/views/MainView.java:200-206]()

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:1-297]()

## Arquitectura del Panel de Administración

`AdminPanelView` implementa una interfaz de tablero con pestañas que carga componentes de gestión dinámicamente basado en la selección de la pestaña.

### Carga de Componentes Basada en Pestañas

```mermaid
graph TB
    AdminPanelView["AdminPanelView<br/>extiende VerticalLayout<br/>@Route('admin')"]

    Header["HorizontalLayout<br/>createHeader()"]
    TabNav["HorizontalLayout<br/>createTabNavigation()"]
    ContentContainer["VerticalLayout<br/>contentContainer"]

    AdminPanelView --> Header
    AdminPanelView --> TabNav
    AdminPanelView --> ContentContainer

    subgraph "Componente de Pestañas"
        Tab1["Pestaña: Menús<br/>VaadinIcon.SPOON"]
        Tab2["Pestaña: Productos<br/>VaadinIcon.PACKAGE"]
        Tab3["Pestaña: Usuarios<br/>VaadinIcon.USERS"]
        Tab4["Pestaña: Pedidos<br/>VaadinIcon.CART"]
        Tab5["Pestaña: Estadísticas<br/>VaadinIcon.BAR_CHART"]
        Tab6["Pestaña: Control de Caja<br/>VaadinIcon.WALLET"]
        Tab7["Pestaña: Establecimiento<br/>VaadinIcon.BUILDING"]
    end

    TabNav --> Tab1
    TabNav --> Tab2
    TabNav --> Tab3
    TabNav --> Tab4
    TabNav --> Tab5
    TabNav --> Tab6
    TabNav --> Tab7

    subgraph "Métodos de Carga de Componentes"
        ShowMenus["showMenusTab()<br/>MenuManagementComponent"]
        ShowProducts["showProductsTab()<br/>ProductManagementComponent"]
        ShowUsers["showUsersTab()<br/>UserManagementComponent"]
        ShowOrders["showOrdersTab()<br/>OrderManagementComponent"]
        ShowStats["showStatisticsTab()<br/>SalesStatisticsComponent"]
        ShowCash["showCashClosingTab()<br/>CashClosingComponent"]
        ShowEstablishment["showEstablishmentTab()<br/>EstablishmentManagementComponent"]
    end

    Tab1 -.selectedChangeListener.-> ShowMenus
    Tab2 -.selectedChangeListener.-> ShowProducts
    Tab3 -.selectedChangeListener.-> ShowUsers
    Tab4 -.selectedChangeListener.-> ShowOrders
    Tab5 -.selectedChangeListener.-> ShowStats
    Tab6 -.selectedChangeListener.-> ShowCash
    Tab7 -.selectedChangeListener.-> ShowEstablishment

    ShowMenus -->|"contentContainer.add()"| ContentContainer
    ShowProducts -->|"contentContainer.add()"| ContentContainer
    ShowUsers -->|"contentContainer.add()"| ContentContainer
    ShowOrders -->|"contentContainer.add()"| ContentContainer
    ShowStats -->|"contentContainer.add()"| ContentContainer
    ShowCash -->|"contentContainer.add()"| ContentContainer
    ShowEstablishment -->|"contentContainer.add()"| ContentContainer

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:1-225]()

### Inyección de Dependencias de Servicio

El constructor recibe nueve dependencias de servicio vía Spring DI:

[src/main/java/com/foodie/application/ui/views/AdminPanelView.java:57-69]()

| Servicio | Usado Por | Propósito |
| --- | --- | --- |
| `MenuService` | MenuManagementComponent | Operaciones CRUD de Menú |
| `MenuItemService` | MenuManagementComponent | Vinculación menú-producto |
| `ProductService` | ProductManagementComponent, MenuManagementComponent | Catálogo de productos |
| `OrderService` | OrderManagementComponent, SalesStatisticsComponent | Gestión de pedidos y analíticas |
| `AllergenService` | ProductManagementComponent | Datos de alérgenos para productos |
| `IngredientService` | ProductManagementComponent | Datos de ingredientes para productos |
| `UserService` | UserManagementComponent | Gestión de usuarios |
| `CashClosingService` | CashClosingComponent | Operaciones de caja registradora |
| `EstablishmentService` | EstablishmentManagementComponent | Edición de info del negocio |

### Manejo de Eventos de Selección de Pestaña

Las pestañas usan un listener de cambio de selección para intercambiar componentes:

[src/main/java/com/foodie/application/ui/views/AdminPanelView.java:140-157]()

Cada método manejador sigue el mismo patrón:

1. Limpiar `contentContainer` con `removeAll()`.
2. Instanciar el componente con los servicios requeridos.
3. Añadir el componente a `contentContainer`.

Ejemplo para la pestaña de menús:

```java
private void showMenusTab() {
    contentContainer.removeAll();
    MenuManagementComponent menuComponent = new MenuManagementComponent(menuService, menuItemService, productService);
    contentContainer.add(menuComponent);
}

```

[src/main/java/com/foodie/application/ui/views/AdminPanelView.java:166-170]()

### Visualización de Pestaña Inicial

El constructor llama a `showMenusTab()` para mostrar el componente de menús por defecto:

[src/main/java/com/foodie/application/ui/views/AdminPanelView.java:88]()

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:1-225]()

## Profundización en Componente de Cierre de Caja

`CashClosingComponent` demuestra patrones de UI avanzados incluyendo columnas de grilla dinámicas, flujos de trabajo basados en diálogo y actualización de datos en tiempo real.

### Estado del Componente y Estructura de Layout

```mermaid
graph TB
    CashClosing["CashClosingComponent<br/>extiende VerticalLayout"]

    Title["H2: Control de Caja<br/>(centrado)"]
    ActionsLayout["HorizontalLayout<br/>actionsLayout<br/>(botones centrados)"]
    SalesLayout["VerticalLayout<br/>salesLayout<br/>(altura 250px)"]
    HistoryTitle["H3: Histórico de Cierres"]
    HistoryLayout["VerticalLayout<br/>(grilla histórica)"]

    CashClosing --> Title
    CashClosing --> ActionsLayout
    CashClosing --> SalesLayout
    CashClosing --> HistoryTitle
    CashClosing --> HistoryLayout

    subgraph "Variables de Estado"
        CashService["CashClosingService<br/>(inyectado)"]
        TodaysCash["CashClosingDto<br/>todaysCash<br/>(estado en caché)"]
    end

    CashClosing -.depende de.-> CashService
    CashClosing -.almacena.-> TodaysCash

    subgraph "Acciones Dinámicas"
        OpenBtn["Botón: Apertura de Caja<br/>(si null o cerrada)"]
        CloseBtn["Botón: Cierre de Caja<br/>(si abierta)"]
    end

    ActionsLayout -.condicional.-> OpenBtn
    ActionsLayout -.condicional.-> CloseBtn

    OpenBtn -.onClick.-> OpenDialog["openCashDialog()"]
    CloseBtn -.onClick.-> CloseDialog["closeCashDialog()"]

    subgraph "Grilla de Ventas"
        SalesGrid["Grid<PaymentMethodSale><br/>(columnas dinámicas)"]
        StatusSpan["Span: CAJA ABIERTA/CERRADA<br/>(codificado por color)"]
    end

    SalesLayout --> SalesGrid
    SalesLayout --> StatusSpan

    subgraph "Grilla Histórica"
        HistoryGrid["Grid<CashClosingHistoryRow><br/>(una fila por fecha)"]
    end

    HistoryLayout --> HistoryGrid

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:34-162]()

### Flujo de Inicialización

El constructor establece la estructura del componente y carga los datos iniciales:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:41-51]()

1. Llama a `initializeComponent()` para construir el layout [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:53-100]().
2. Llama a `refreshCashStatus()` para cargar el estado actual de la caja [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:164-173]().

### Columnas de Grilla Dinámicas Basadas en Estado de Caja

Las columnas de la grilla de ventas cambian basado en si la caja está abierta o cerrada:

| Estado Caja | Columnas Mostradas |
| --- | --- |
| **Sin registro de caja** | Método de Pago, Total Ventas |
| **Caja abierta** | Método de Pago, Total Ventas, Saldo Inicial |
| **Caja cerrada** | Método de Pago, Total Ventas, Cantidad Real, Diferencia (color-coded) |

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:175-264]()

### Flujo del Diálogo de Apertura de Caja

```mermaid
sequenceDiagram
    participant Usuario
    participant Component as CashClosingComponent
    participant Dialog as openCashDialog()
    participant Service as CashClosingService

    Usuario->>Component: Clic "Apertura de Caja"
    Component->>Dialog: Crear Diálogo

    loop Para cada PaymentMethod
        Dialog->>Dialog: Crear NumberField<br/>para saldo inicial
    end

    Usuario->>Dialog: Ingresar montos apertura
    Usuario->>Dialog: Clic "Abrir Caja"

    Dialog->>Service: openCash(openingBalance)
    Service-->>Dialog: Éxito

    Dialog->>Component: close()
    Dialog->>Component: refreshCashStatus()
    Component->>Component: Actualizar UI con estado abierto

```

El diálogo crea un `NumberField` para cada valor del enum `PaymentMethod`:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:300-320]()

Al guardar, construye un `Map<String, Double>` y llama a `cashClosingService.openCash()`:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:325-341]()

### Diálogo de Cierre de Caja con Conciliación

El diálogo de cierre muestra los montos esperados y permite ingresar los montos reales:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:353-453]()

Flujo:

1. Recuperar montos esperados vía `getTodaysSalesByPaymentMethod()` [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:371]().
2. Mostrar montos esperados como etiquetas de solo lectura [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:372-376]().
3. Crear campos de entrada pre-llenados con valores esperados [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:398]().
4. Permitir entrada de notas opcionales [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:414-418]().
5. Al guardar, llamar a `cashClosingService.closeCash()` [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:433]().
6. Mostrar diálogo de resumen con diferencias codificadas por color [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:436]().

### Grilla de Cierres Históricos

La grilla histórica agrega todos los registros de caja cerrados por fecha:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:102-162]()

Características clave:

* Una fila por fecha (usando clase auxiliar `CashClosingHistoryRow`).
* Columnas dinámicas para cada `PaymentMethod`.
* Diferencias codificadas por color: verde para excedente (> 0.01), rojo para faltante (< -0.01).
* Ordenado por fecha descendente.

Lógica de agregación de datos:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:146-159]()

### Clases Auxiliares para Datos de Grilla

El componente define tres clases estáticas internas:

| Clase | Propósito | Campos |
| --- | --- | --- |
| `PaymentMethodSale` | Grilla ventas día actual | `paymentMethod`, `amount` |
| `PaymentMethodSummary` | Diálogo resumen cierre | `paymentMethod`, `expected`, `real`, `difference` |
| `CashClosingHistoryRow` | Grilla cierres históricos | `date`, `errorsByMethod` Map |

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:521-593]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:1-595]()

## Patrones de Estilizado de Componentes UI

El código base utiliza extensivamente las clases `LumoUtility` de Vaadin para estilizado, evitando CSS en línea o hojas de estilo externas.

### Patrones de Estilizado Comunes

| Patrón Clase Utilidad | Uso | Ejemplo |
| --- | --- | --- |
| `LumoUtility.Padding.XLARGE` | Espaciado de sección | Sección hero, sección sobre |
| `LumoUtility.Background.PRIMARY_10` | Fondos coloreados | Sección hero (primario claro) |
| `LumoUtility.Background.CONTRAST_5` | Fondos de sección alternos | Sección especialidades |
| `LumoUtility.BorderRadius.MEDIUM` | Esquinas redondeadas | Tarjetas, contenedores |
| `LumoUtility.BoxShadow.SMALL` | Profundidad sutil | Tarjetas, contenedor pestañas |
| `LumoUtility.FontSize.XXXLARGE` | Encabezados grandes | Título hero, iconos sección |
| `LumoUtility.FontWeight.BOLD` | Énfasis | Títulos sección, etiquetas |
| `LumoUtility.TextColor.SECONDARY` | Texto des-enfatizado | Descripciones, subtítulos |
| `LumoUtility.TextAlignment.CENTER` | Contenido centrado | Mayoría secciones landing |
| `LumoUtility.Border.ALL` | Bordes de contenedor | Layout ventas, layout historia |

### Clases de Utilidad de Layout

Para disposición de componentes:

* `LumoUtility.JustifyContent.CENTER` - Centra componentes hijos horizontalmente.
* `LumoUtility.FlexWrap.WRAP` - Permite que ítems de grilla se envuelvan en pantallas estrechas.
* `LumoUtility.Gap.LARGE` - Espaciado entre hijos flexbox.
* `LumoUtility.Margin.Top.LARGE` - Margen superior para espaciado vertical.

Ejemplos de `MainView`:

[src/main/java/com/foodie/application/ui/views/MainView.java:39-41]()

[src/main/java/com/foodie/application/ui/views/MainView.java:117-121]()

### Estilizado de Color Programático

Para cambios de color dinámicos (e.g., indicadores de diferencia), los componentes usan `getStyle()`:

```java
diffSpan.getStyle().setColor("green"); // Diferencia positiva
diffSpan.getStyle().setColor("red");   // Diferencia negativa

```

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:226-228]()

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:39-41](), [src/main/java/com/foodie/application/ui/views/MainView.java:117-121](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:226-228]()

## Navegación y Enrutamiento URL

El enrutador de Vaadin mapea automáticamente anotaciones `@Route` a rutas URL y maneja la instanciación de vistas vía Spring.

### Patrón de Declaración de Ruta

```java
@Route(value = "admin", layout = MainLayout.class)
@PageTitle("Panel de Administración | Foodie")
public class AdminPanelView extends VerticalLayout { ... }

```

[src/main/java/com/foodie/application/ui/views/AdminPanelView.java:41-43]()

El parámetro `layout` especifica que `MainLayout` debe envolver esta vista.

### Navegación Programática

Las vistas disparan navegación usando la API UI de Vaadin:

```java
getUI().ifPresent(ui -> ui.navigate("foodmenu"));

```

[src/main/java/com/foodie/application/ui/views/MainView.java:64]()

El patrón `Optional<UI>` asegura que la instancia UI exista antes de navegar.

### Navegación desde Menú Contextual

En `MainLayout`, los ítems del menú contextual del avatar navegan programáticamente:

```java
contextMenu.addItem("📦 Mis Pedidos", e -> {
    getUI().ifPresent(ui -> ui.navigate("myorders"));
});

```

[src/main/java/com/foodie/application/ui/MainLayout.java:92-94]()

### Componentes Router Link

Para navegación sin eventos JavaScript, usa `RouterLink`:

```java
RouterLink titleLink = new RouterLink("Foodie 🍔", MainView.class);

```

[src/main/java/com/foodie/application/ui/MainLayout.java:47]()

Esto genera una etiqueta ancla que funciona con atrás/adelante del navegador y permite clic-derecho → "Abrir en nueva pestaña".

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:41-43](), [src/main/java/com/foodie/application/ui/views/MainView.java:64](), [src/main/java/com/foodie/application/ui/MainLayout.java:47](), [src/main/java/com/foodie/application/ui/MainLayout.java:92-94]()

## Patrones de Notificación y Feedback

La Capa de UI usa el componente `Notification` de Vaadin para feedback al usuario después de operaciones.

### Variantes de Notificación

| Variante | Uso | Contexto de Ejemplo |
| --- | --- | --- |
| `NotificationVariant.LUMO_SUCCESS` | Operación exitosa | "Caja abierta exitosamente" |
| `NotificationVariant.LUMO_ERROR` | Operación fallida | "Error: " + mensaje excepción |
| Sin variante (default) | Informativo | Mensajes generales |

### Patrón de Creación de Notificación

```java
Notification.show("Caja abierta exitosamente", 3000, Notification.Position.TOP_CENTER)
    .addThemeVariants(NotificationVariant.LUMO_SUCCESS);

```

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:333-334]()

Parámetros:

* Texto del mensaje.
* Duración en milisegundos (3000 = 3 segundos).
* Posición (`TOP_CENTER` es estándar).
* Variante para estilizado.

### Manejo de Errores con Try-Catch

Las operaciones que pueden fallar envuelven llamadas a servicio en bloques try-catch:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:326-341]()

Este patrón previene que excepciones no controladas interrumpan la UI y proporciona mensajes de error amigables al usuario.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:326-341](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:333-334]()

## Resumen

La Capa de Interfaz de Usuario implementa una arquitectura renderizada en el lado del servidor usando Vaadin 24+, organizada en vistas públicas de cliente, vistas de gestión administrativa y componentes reutilizables compartidos. `MainLayout` proporciona navegación consistente, UI de autenticación e integración de carrito de compras a través de todas las vistas. El panel de administración usa navegación dinámica basada en pestañas para cargar componentes de gestión bajo demanda. Los componentes siguen patrones consistentes para estilizado (clases LumoUtility), notificaciones (variantes éxito/error) e integración de servicios (inyección de dependencias por constructor). El componente de cierre de caja demuestra patrones de UI avanzados incluyendo columnas de grilla dinámicas, diálogos de múltiples pasos y actualización de estado en tiempo real.