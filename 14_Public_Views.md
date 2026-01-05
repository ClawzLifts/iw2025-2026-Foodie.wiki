# Vistas Públicas

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/service/CartService.java](src/main/java/com/foodie/application/service/CartService.java)
* [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java](src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java)
* [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java](src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java)
* [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java](src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java)
* [src/main/java/com/foodie/application/ui/views/CheckoutView.java](src/main/java/com/foodie/application/ui/views/CheckoutView.java)
* [src/main/java/com/foodie/application/ui/views/MainView.java](src/main/java/com/foodie/application/ui/views/MainView.java)
* [src/main/java/com/foodie/application/ui/views/MyOrdersView.java](src/main/java/com/foodie/application/ui/views/MyOrdersView.java)
* [src/main/java/com/foodie/application/ui/views/ProfileView.java](src/main/java/com/foodie/application/ui/views/ProfileView.java)

</details>

## Propósito y Alcance

Este documento proporciona una visión general completa de las vistas orientadas al cliente en la aplicación Foodie. Las vistas públicas son accesibles para todos los usuarios autenticados (y algunas para invitados) y constituyen la interfaz principal para navegar por productos, realizar pedidos, rastrear entregas y gestionar cuentas de usuario.

Para la documentación de la interfaz administrativa, ver [Interfaz de Administración](%235.2). Para la implementación detallada de grupos de vistas individuales, ver [Página de Inicio](%235.1.1), [Compra y Checkout](%235.1.2), y [Seguimiento de Pedidos y Perfil](%235.1.3). Para componentes de UI compartidos usados a través de las vistas, ver [Componentes Compartidos](%235.3).

## Visión General de la Arquitectura de Vistas

La interfaz pública consta de cinco vistas principales organizadas en torno al viaje del cliente (customer journey), más componentes de diálogo de soporte para interacciones especializadas.

```mermaid
graph TB
    subgraph "Capa de Vistas Públicas"
        MainView["MainView<br/>@Route('')<br/>Página de Inicio"]
        MenuView["MenuView<br/>@Route('foodmenu')<br/>Navegación de Productos"]
        CheckoutView["CheckoutView<br/>@Route('checkout')<br/>Finalización de Pedido"]
        MyOrdersView["MyOrdersView<br/>@Route('myorders')<br/>Historial de Pedidos"]
        ProfileView["ProfileView<br/>@Route('profile')<br/>Gestión de Cuenta"]
    end
    
    subgraph "Componentes Compartidos"
        MainLayout["MainLayout<br/>Navegación y Cabecera"]
        ShoppingCartComponent["ShoppingCartComponent<br/>Popover del Carrito"]
        PaymentGatewayComponent["PaymentGatewayComponent<br/>Diálogo de Pago"]
        InvoiceDialogComponent["InvoiceDialogComponent<br/>Visualización Factura/Ticket"]
    end
    
    subgraph "Capa de Servicio"
        CartService["CartService<br/>Carrito basado en Sesión"]
        OrderService["OrderService<br/>CRUD de Pedidos"]
        ProductService["ProductService<br/>Catálogo de Productos"]
        UserService["UserService<br/>Gestión de Usuarios"]
        EstablishmentService["EstablishmentService<br/>Info del Negocio"]
    end
    
    MainView --> EstablishmentService
    MainView -.navega a.-> MenuView
    
    MenuView --> ProductService
    MenuView --> CartService
    MenuView -.navega a.-> CheckoutView
    
    CheckoutView --> CartService
    CheckoutView --> OrderService
    CheckoutView --> UserService
    CheckoutView -.navega a.-> MyOrdersView
    
    MyOrdersView --> OrderService
    MyOrdersView --> UserService
    MyOrdersView --> PaymentGatewayComponent
    MyOrdersView --> InvoiceDialogComponent
    
    ProfileView --> UserService
    
    MainLayout --> ShoppingCartComponent
    ShoppingCartComponent --> CartService
    
    PaymentGatewayComponent --> OrderService
    
    style MainView fill:#e8f5e9
    style MenuView fill:#e1f5ff
    style CheckoutView fill:#fff9c4
    style MyOrdersView fill:#e1f5ff
    style ProfileView fill:#e1f5ff

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:23-24](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:38-39](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:38-39](), [src/main/java/com/foodie/application/ui/views/ProfileView.java:33-34]()

## Configuración de Enrutamiento

Todas las vistas públicas usan la anotación `@Route` de Vaadin para enrutamiento declarativo. La mayoría de las vistas extienden de `MainLayout` para proporcionar una estructura de navegación consistente.

| Ruta (Path) | Clase de Vista | Layout | Título de Página | Autenticación Requerida |
| --- | --- | --- | --- | --- |
| `""` (raíz) | `MainView` | Ninguno | "Bar Casa Manteca | Foodie" |
| `foodmenu` | `MenuView` | `MainLayout` | "Menú | Foodie" |
| `checkout` | `CheckoutView` | `MainLayout` | "Checkout | Foodie" |
| `myorders` | `MyOrdersView` | `MainLayout` | "Mis Pedidos | Foodie" |
| `profile` | `ProfileView` | `MainLayout` | "Mi Perfil | Foodie" |

*La autenticación se verifica programáticamente en `beforeEnter` o en el constructor.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:23-24](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:38-39](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:38-39](), [src/main/java/com/foodie/application/ui/views/ProfileView.java:33-34]()

## Flujo del Viaje del Cliente (Customer Journey)

El siguiente diagrama ilustra las rutas de navegación típicas y los puntos de decisión en la experiencia del cliente.

```mermaid
flowchart TD
    Start([Usuario Visita Sitio]) --> MainView
    
    MainView["MainView<br/>Página de Inicio"]
    MainView -->|Clic 'Realiza tu Pedido'| MenuView
    
    MenuView["MenuView<br/>Navegar Productos"]
    MenuView -->|Añadir Ítems| CartService
    MenuView -->|Ver Badge Carrito| ShoppingCartComponent
    
    ShoppingCartComponent -->|Clic 'Comprar'| CheckAuth{¿Usuario<br/>Logueado?}
    
    CheckAuth -->|No| LoginRedirect[Redirigir a Login]
    CheckAuth -->|Sí| CheckoutView
    
    CheckoutView["CheckoutView<br/>Finalización de Pedido"]
    CheckoutView -->|Validar Carrito| CartEmpty{¿Carrito<br/>Vacío?}
    CartEmpty -->|Sí| MenuView
    CartEmpty -->|No| OrderForm[Llenar Detalles Pedido]
    
    OrderForm -->|Enviar| OrderService
    OrderService -->|Crear Pedido| ClearCart[CartService.clearCart]
    ClearCart --> MyOrdersView
    
    MyOrdersView["MyOrdersView<br/>Seguimiento de Pedido"]
    MyOrdersView -->|Pagar Pedido Pendiente| PaymentGatewayComponent
    MyOrdersView -->|Ver Completado| InvoiceDialogComponent
    MyOrdersView -->|Modificar Detalles| ModifyDialog[Diálogo Modificar Pedido]
    MyOrdersView -->|Cancelar Pedido| CancelConfirm[Confirmar Cancelación]
    
    PaymentGatewayComponent -->|Pago Exitoso| OrderStatusUpdate[Actualizar a CONFIRMED]
    OrderStatusUpdate --> MyOrdersView
    
    MainView -.Enlace Perfil.-> ProfileView
    MenuView -.Enlace Perfil.-> ProfileView
    
    ProfileView["ProfileView<br/>Gestión de Cuenta"]
    ProfileView -->|Guardar Cambios| UserService
    ProfileView -->|Cambiar Contraseña| PasswordDialog[Diálogo Contraseña]
    ProfileView -->|Eliminar Cuenta| DeleteConfirm[Confirmación Eliminación]
    
    style MainView fill:#e8f5e9
    style MenuView fill:#e1f5ff
    style CheckoutView fill:#fff9c4
    style MyOrdersView fill:#c8e6c9
    style ProfileView fill:#e1f5ff

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:62-64](), [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:176-180](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:311-324](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:48-65]()

## Estructura y Componentes de las Vistas

### MainView - Página de Inicio

La página de inicio se implementa como un `HorizontalLayout` que contiene un único `VerticalLayout` que apila cinco secciones distintas.

```mermaid
graph TB
    MainView["MainView<br/>HorizontalLayout"]
    
    MainView --> LandingPage["VerticalLayout<br/>createLandingPage()"]
    
    LandingPage --> Hero["heroSection<br/>VerticalLayout"]
    LandingPage --> About["aboutSection<br/>VerticalLayout"]
    LandingPage --> Specialties["specialtiesSection<br/>VerticalLayout"]
    LandingPage --> Why["whySection<br/>VerticalLayout"]
    LandingPage --> Footer["footerSection<br/>VerticalLayout"]
    
    Hero --> HeroTitle["H1: 'Bienvenido a Casa Manteca'"]
    Hero --> HeroSubtitle["H2: 'Tradición gaditana desde 1953'"]
    Hero --> CTAButton["Botón: 'Realiza tu Pedido Online'<br/>navega a 'foodmenu'"]
    
    About --> AboutTitle["H2: 'Nuestro Legado Gastronómico'"]
    About --> AboutText["Párrafo: Historia y Descripción"]
    
    Specialties --> SpecTitle["H2: 'Nuestras Especialidades'"]
    Specialties --> SpecGrid["HorizontalLayout<br/>3 Tarjetas Especialidad"]
    SpecGrid --> Card1["createSpecialtyCard()<br/>Montaditos de Atún"]
    SpecGrid --> Card2["createSpecialtyCard()<br/>Jamón Ibérico"]
    SpecGrid --> Card3["createSpecialtyCard()<br/>Conservas Gourmet"]
    
    Why --> WhyTitle["H2: '¿Por qué Pedir Online?'"]
    Why --> BenefitsGrid["HorizontalLayout<br/>4 Tarjetas Beneficio"]
    BenefitsGrid --> Benefit1["createBenefitCard()<br/>Comodidad"]
    BenefitsGrid --> Benefit2["createBenefitCard()<br/>Entrega Rápida"]
    BenefitsGrid --> Benefit3["createBenefitCard()<br/>Pago Seguro"]
    BenefitsGrid --> Benefit4["createBenefitCard()<br/>Calidad Garantizada"]
    
    Footer --> FooterTitle["H3: 'Información de Contacto'"]
    Footer --> EstablishmentData["EstablishmentService.getEstablishment()"]
    Footer --> Address["Párrafo: Dirección"]
    Footer --> Phone["Párrafo: Teléfono"]

```

**Características Clave:**

* **Sección Hero**: Altura de 400px, contenido centrado con botón CTA primario que navega al menú [src/main/java/com/foodie/application/ui/views/MainView.java:36-67]().
* **Pie de Página Dinámico**: Obtiene información del establecimiento desde `EstablishmentService` [src/main/java/com/foodie/application/ui/views/MainView.java:198-208]().
* **Tarjetas Responsivas**: Los métodos `createSpecialtyCard()` y `createBenefitCard()` generan componentes de tarjetas estilizados consistentemente [src/main/java/com/foodie/application/ui/views/MainView.java:221-296]().
* **Sin Envoltorio de Layout**: A diferencia de otras vistas, MainView no usa `MainLayout` ya que sirve como landing page [src/main/java/com/foodie/application/ui/views/MainView.java:23]().

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:25-33](), [src/main/java/com/foodie/application/ui/views/MainView.java:35-219]()

### CheckoutView - Finalización de Pedido

CheckoutView implementa un diseño de dos columnas para mostrar los ítems del carrito y la configuración del pedido lado a lado.

```mermaid
graph TB
    CheckoutView["CheckoutView<br/>VerticalLayout<br/>@Route('checkout')"]
    
    CheckoutView --> BeforeEnter["beforeEnter()<br/>Valida Carrito"]
    BeforeEnter --> CartCheck{¿Carrito Vacío?}
    CartCheck -->|Sí| Redirect["Reenviar a MenuView<br/>Mostrar Advertencia"]
    CartCheck -->|No| BuildUI["Construir UI"]
    
    CheckoutView --> MainContent["HorizontalLayout<br/>Dos Columnas"]
    
    MainContent --> LeftSection["createLeftSection()<br/>VerticalLayout<br/>flex-grow: 1"]
    MainContent --> RightSection["createRightSection()<br/>VerticalLayout<br/>ancho: 400px"]
    
    LeftSection --> CartTitle["H2: 'Detalle de tu Pedido'"]
    LeftSection --> CartGrid["Grid<ProductList><br/>cartGrid"]
    CartGrid --> GridCols["Columnas:<br/>Producto, Cantidad<br/>Precio, Subtotal, Acción"]
    CartGrid --> RemoveBtn["Botón Eliminar<br/>CartService.removeFromCart"]
    
    RightSection --> SummarySection["Resumen Pedido<br/>Contenedor Div"]
    SummarySection --> ItemCount["itemCountValue"]
    SummarySection --> Subtotal["subtotalValue"]
    SummarySection --> Total["totalValue (negrita, grande)"]
    
    RightSection --> DeliveryType["ComboBox<String><br/>deliveryTypeCombo"]
    DeliveryType --> DeliveryOptions["'Recoger/Mesa'<br/>'A Domicilio'"]
    
    RightSection --> AddressField["TextField<br/>addressField<br/>visibilidad condicional"]
    
    RightSection --> NotesField["TextArea<br/>notesField"]
    
    RightSection --> PaymentMethod["ComboBox<PaymentMethod><br/>paymentMethodCombo"]
    PaymentMethod --> PaymentOptions["CASH, CARD<br/>BIZUM, PAYPAL"]
    
    RightSection --> Actions["Layout Botones"]
    Actions --> BackBtn["'Volver al Menú'"]
    Actions --> ProceedBtn["'Completar Pedido'<br/>completeOrder()"]
    
    ProceedBtn --> Validate["Lógica Validación"]
    Validate --> ValidDelivery{¿Tipo Entrega<br/>Establecido?}
    ValidDelivery -->|No| ShowWarning1["Notificación Advertencia"]
    ValidDelivery -->|Sí| ValidAddress{¿Dirección Requerida<br/>& Provista?}
    ValidAddress -->|No| ShowWarning2["Notificación Advertencia"]
    ValidAddress -->|Sí| ValidPayment{¿Método Pago<br/>Establecido?}
    ValidPayment -->|No| ShowWarning3["Notificación Advertencia"]
    ValidPayment -->|Sí| ConfirmDialog["ConfirmDialog<br/>Mostrar Resumen Pedido"]
    
    ConfirmDialog -->|Confirmar| CreateOrder["OrderService.addOrder()"]
    CreateOrder --> ClearCart["CartService.clearCart()"]
    ClearCart --> NavOrders["Navegar a 'myorders'"]

```

**Detalles Clave de Implementación:**

**Estructura de Layout:**

* Diseño responsivo de dos columnas con espacio (gap) de 2rem [src/main/java/com/foodie/application/ui/views/CheckoutView.java:72-89]().
* La sección izquierda crece para llenar el espacio disponible, la sección derecha tiene un ancho fijo de 400px.
* La cuadrícula muestra ítems del carrito con funcionalidad de eliminar en línea [src/main/java/com/foodie/application/ui/views/CheckoutView.java:107-146]().

**Configuración del Pedido:**

* El combo box de tipo de entrega controla la visibilidad del campo de dirección [src/main/java/com/foodie/application/ui/views/CheckoutView.java:228-233]().
* El método de pago usa un combo box basado en enum con etiquetas en español [src/main/java/com/foodie/application/ui/views/CheckoutView.java:260-272]().
* Campo de notas para instrucciones especiales (altura 80px) [src/main/java/com/foodie/application/ui/views/CheckoutView.java:247-254]().

**Flujo de Envío del Pedido:**

* Validación multi-etapa antes de la creación del pedido [src/main/java/com/foodie/application/ui/views/CheckoutView.java:364-390]().
* `ConfirmDialog` muestra el total y la dirección de entrega para confirmación final [src/main/java/com/foodie/application/ui/views/CheckoutView.java:398-406]().
* La creación del pedido usa `ProductListDto` para la comunicación con la capa de servicio [src/main/java/com/foodie/application/ui/views/CheckoutView.java:420-433]().
* El carrito se limpia inmediatamente después de la creación exitosa del pedido [src/main/java/com/foodie/application/ui/views/CheckoutView.java:436]().

**Fuentes:** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:40-90](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:152-309](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:311-456]()

### MyOrdersView - Historial y Seguimiento

MyOrdersView proporciona una interfaz completa para ver el historial de pedidos, rastrear el estado y realizar acciones sobre los pedidos.

```mermaid
graph TB
    MyOrdersView["MyOrdersView<br/>VerticalLayout<br/>@Route('myorders')"]
    
    MyOrdersView --> Constructor["Constructor<br/>Inicializar Componentes"]
    Constructor --> Header["createHeader()"]
    Constructor --> Content["createContent()"]
    Constructor --> LoadOrders["loadOrders()"]
    
    Header --> Title["H1: 'Mis Pedidos'"]
    Header --> BackButton["Botón: 'Volver al Menú'<br/>navegar a 'foodmenu'"]
    
    Content --> EmptyState["emptyStateDiv<br/>Visualización Condicional"]
    EmptyState --> EmptyIcon["Icono 🛒 (48px)"]
    EmptyState --> EmptyTitle["H2: 'No tienes pedidos'"]
    EmptyState --> EmptyButton["Botón: 'Ir al Menú'"]
    
    Content --> OrdersGrid["Grid<OrderDto><br/>ordersGrid"]
    OrdersGrid --> DateCol["Columna: Fecha"]
    OrdersGrid --> IDCol["Columna: ID Pedido (#ID)"]
    OrdersGrid --> ItemsCol["Columna: Artículos (conteo)"]
    OrdersGrid --> TotalCol["Columna: Total (€)"]
    OrdersGrid --> StatusCol["Columna: Estado<br/>getStatusLabel()"]
    OrdersGrid --> ActionsCol["Columna Componente<br/>Botones de Acción"]
    
    ActionsCol --> PayButton["Botón Pagar<br/>si PENDING<br/>openPaymentGateway()"]
    ActionsCol --> InvoiceButton["Botón Factura<br/>si COMPLETED<br/>InvoiceDialogComponent"]
    ActionsCol --> DetailsButton["Botón Detalles<br/>showOrderDetails()"]
    
    LoadOrders --> GetUser["UserService.getCurrentUser()"]
    GetUser --> UserNull{¿Usuario<br/>Null?}
    UserNull -->|Sí| LoginRedirect["Navegar a 'login'"]
    UserNull -->|No| GetAllOrders["OrderService.getAllOrdersAsDto()"]
    GetAllOrders --> FilterOrders["Filtrar por nombre de usuario"]
    FilterOrders --> CheckEmpty{¿Pedidos<br/>Vacíos?}
    CheckEmpty -->|Sí| ShowEmpty["Mostrar emptyStateDiv<br/>Ocultar ordersGrid"]
    CheckEmpty -->|No| ShowGrid["Ocultar emptyStateDiv<br/>Mostrar ordersGrid"]
    
    DetailsButton --> DetailsDialog["Diálogo: Detalles Pedido"]
    DetailsDialog --> OrderInfo["Sección Info Pedido"]
    DetailsDialog --> PaymentInfo["Sección Info Pago"]
    DetailsDialog --> DeliveryInfo["Sección Info Entrega"]
    DetailsDialog --> ItemsList["Sección Lista Ítems"]
    DetailsDialog --> Notes["Sección Notas (si presente)"]
    DetailsDialog --> ActionButtons["Botones de Acción"]
    
    ActionButtons --> CancelBtn["Botón Cancelar<br/>si PENDING o CONFIRMED<br/>confirmCancelOrder()"]
    ActionButtons --> ModifyBtn["Botón Modificar<br/>si PENDING<br/>openModifyOrderDialog()"]
    ActionButtons --> InvoiceBtn["Botón Factura<br/>si COMPLETED"]
    ActionButtons --> CloseBtn["Botón Cerrar"]
    
    CancelBtn --> CancelConfirm["ConfirmDialog"]
    CancelConfirm -->|Confirmar| UpdateStatus["OrderService.updateOrder()<br/>status = CANCELLED"]
    UpdateStatus --> ReloadOrders["loadOrders()"]
    
    ModifyBtn --> ModifyDialog["Diálogo: Modificar Pedido"]
    ModifyDialog --> AddressTextArea["TextArea: Dirección Entrega"]
    ModifyDialog --> NotesTextArea["TextArea: Notas"]
    ModifyDialog --> SaveBtn["Botón Guardar"]
    SaveBtn --> UpdateDetails["OrderService.updateOrderDetails()"]
    UpdateDetails --> ReloadOrders2["loadOrders()"]

```

**Características Clave:**

**Manejo de Estado Vacío:**

* Muestra un estado vacío amigable con emoji de carrito y llamada a la acción cuando no existen pedidos [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:101-122]().
* Alterna automáticamente entre estado vacío y vista de cuadrícula basado en el conteo de pedidos [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:217-226]().

**Configuración de Cuadrícula:**

* Renderizadores de columna personalizados formatean fechas, precios y estado con indicadores emoji [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:126-155]().
* Columna de componente proporciona botones de acción conscientes del contexto basados en el estado del pedido [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:157-183]().
* Las etiquetas de estado usan el método `getStatusLabel()` con etiquetas en español y emoji [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:492-505]().

**Diálogo de Detalles del Pedido:**

* Diálogo completo mostrando toda la información del pedido en secciones organizadas [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:232-385]().
* Usa helper `createInfoDiv()` para generar tarjetas de visualización de info consistentes [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:390-410]().
* Ítems renderizados con `createItemDiv()` mostrando cantidad, precio y subtotal [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:415-449]().

**Acciones de Pedido:**

* **Procesamiento de Pago**: Abre `PaymentGatewayComponent` para pedidos PENDING [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:536-543]().
* **Cancelación de Pedido**: Requiere diálogo de confirmación, actualiza estado a CANCELLED [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:454-479]().
* **Modificación de Pedido**: Permite editar dirección y notas solo para pedidos PENDING [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:548-611]().
* **Visualización de Factura**: Muestra factura/ticket para pedidos COMPLETED vía `InvoiceDialogComponent` [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:173]().

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:40-65](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:70-194](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:199-227](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:232-611]()

### ProfileView - Gestión de Cuenta

ProfileView proporciona una interfaz de dos columnas para gestionar información del perfil de usuario y seguridad de la cuenta.

```mermaid
graph TB
    ProfileView["ProfileView<br/>VerticalLayout<br/>@Route('profile')"]
    
    ProfileView --> CheckUser{currentUser<br/>Null?}
    CheckUser -->|Sí| LoginRequired["createLoginRequiredMessage()<br/>Aviso Redirección"]
    CheckUser -->|No| BuildUI["Construir UI"]
    
    BuildUI --> Header["createHeader()"]
    BuildUI --> MainContent["createMainContent()"]
    
    Header --> Title["H1: 'Mi Perfil'"]
    Header --> BackBtn["Botón: 'Volver'"]
    
    MainContent --> LeftSection["createProfileSection()<br/>flex-grow: 1"]
    MainContent --> RightSection["createOptionsSection()<br/>ancho: 350px"]
    
    LeftSection --> ProfileTitle["H3: 'Información Personal'"]
    LeftSection --> FormLayout["FormLayout<br/>Cuadrícula Responsiva"]
    
    FormLayout --> UsernameField["TextField: username<br/>Solo lectura"]
    FormLayout --> FullNameField["TextField: fullName<br/>Max 100 caracteres"]
    FormLayout --> EmailField["EmailField: email<br/>Requerido"]
    FormLayout --> PhoneField["TextField: phone<br/>Validación numérica"]
    FormLayout --> AddressField["TextField: address"]
    
    LeftSection --> SaveBtn["Botón: 'Guardar Cambios'<br/>saveProfile()"]
    
    SaveBtn --> ValidateProfile["Validación"]
    ValidateProfile --> EmailEmpty{Email<br/>Vacío?}
    EmailEmpty -->|Sí| ShowWarning["Notificación Advertencia"]
    EmailEmpty -->|No| ValidatePhone["Parsear Número Teléfono"]
    ValidatePhone --> PhoneInvalid{Teléfono<br/>Inválido?}
    PhoneInvalid -->|Sí| ShowWarning2["Notificación Advertencia"]
    PhoneInvalid -->|No| UpdateProfile["UserService.updateUserProfile()"]
    UpdateProfile --> RefreshUser["Recargar currentUser"]
    RefreshUser --> SuccessMsg["Notificación Éxito"]
    
    RightSection --> SecuritySection["Sección Seguridad"]
    SecuritySection --> SecurityTitle["H3: 'Seguridad'"]
    SecuritySection --> ChangePasswordBtn["Botón: 'Cambiar Contraseña'<br/>showChangePasswordDialog()"]
    
    RightSection --> DangerSection["Sección Zona de Peligro"]
    DangerSection --> DangerTitle["H3: 'Zona de Peligro'<br/>Color Error"]
    DangerSection --> DeleteBtn["Botón: 'Eliminar Cuenta'<br/>showDeleteAccountDialog()"]
    DangerSection --> Warning["Div Advertencia:<br/>'⚠️ Esta acción no se<br/>puede deshacer'"]
    
    ChangePasswordBtn --> PasswordDialog["Diálogo: Cambiar Contraseña"]
    PasswordDialog --> CurrentPwdField["PasswordField: actual"]
    PasswordDialog --> NewPwdField["PasswordField: nueva"]
    PasswordDialog --> ConfirmPwdField["PasswordField: confirmar"]
    PasswordDialog --> PwdValidation["Validación:<br/>Coincidencia & Longitud Min"]
    
    DeleteBtn --> DeleteConfirm["ConfirmDialog"]
    DeleteConfirm -->|Confirmar| DeleteUser["UserService.deleteUser()"]
    DeleteUser --> CloseSession["Session.close()"]
    CloseSession --> NavLogin["Navegar a 'login'"]

```

**Gestión de Información del Perfil:**

La sección izquierda usa un `FormLayout` con puntos de interrupción responsivos para campos de perfil [src/main/java/com/foodie/application/ui/views/ProfileView.java:149-153]():

* **Campo Username**: Pre-poblado y de solo lectura para prevenir cambios de nombre de usuario [src/main/java/com/foodie/application/ui/views/ProfileView.java:156-159]().
* **Campo Nombre Completo**: Incluye validación en línea para máximo de 100 caracteres [src/main/java/com/foodie/application/ui/views/ProfileView.java:162-173]().
* **Campo Email**: Campo requerido con componente `EmailField` para validación integrada [src/main/java/com/foodie/application/ui/views/ProfileView.java:176-179]().
* **Campo Teléfono**: Validación personalizada para asegurar solo entrada numérica [src/main/java/com/foodie/application/ui/views/ProfileView.java:182-195]().
* **Campo Dirección**: Campo de texto libre con guía de marcador de posición [src/main/java/com/foodie/application/ui/views/ProfileView.java:198-201]().

**Flujo Guardar Perfil:**

1. Validar que el email no esté vacío [src/main/java/com/foodie/application/ui/views/ProfileView.java:276-280]().
2. Parsear y validar el número de teléfono si se proporciona [src/main/java/com/foodie/application/ui/views/ProfileView.java:284-293]().
3. Llamar a `UserService.updateUserProfile()` con datos validados [src/main/java/com/foodie/application/ui/views/ProfileView.java:296-302]().
4. Refrescar el objeto de usuario actual para reflejar cambios [src/main/java/com/foodie/application/ui/views/ProfileView.java:305]().

**Características de Seguridad:**

La sección derecha contiene opciones de seguridad y gestión de cuenta en una tarjeta estilizada [src/main/java/com/foodie/application/ui/views/ProfileView.java:217-267]():

**Diálogo Cambiar Contraseña:**

* Tres campos de contraseña: actual, nueva y confirmar [src/main/java/com/foodie/application/ui/views/ProfileView.java:336-346]().
* La validación asegura que las contraseñas coincidan y cumplan con el requisito de longitud mínima [src/main/java/com/foodie/application/ui/views/ProfileView.java:359-375]().
* Actualmente muestra mensaje "no implementado" ya que la verificación backend está pendiente [src/main/java/com/foodie/application/ui/views/ProfileView.java:378-379]().

**Flujo Eliminar Cuenta:**

* Usa `ConfirmDialog` con texto de advertencia fuerte [src/main/java/com/foodie/application/ui/views/ProfileView.java:392-402]().
* Llama a `UserService.deleteUser()` al confirmar [src/main/java/com/foodie/application/ui/views/ProfileView.java:405]().
* Cierra la sesión de usuario y redirige a login [src/main/java/com/foodie/application/ui/views/ProfileView.java:414-417]().
* Muestra caja de advertencia visual en UI para enfatizar irreversibilidad [src/main/java/com/foodie/application/ui/views/ProfileView.java:248-257]().

**Fuentes:** [src/main/java/com/foodie/application/ui/views/ProfileView.java:35-67](), [src/main/java/com/foodie/application/ui/views/ProfileView.java:119-212](), [src/main/java/com/foodie/application/ui/views/ProfileView.java:217-268](), [src/main/java/com/foodie/application/ui/views/ProfileView.java:270-425]()

## Componentes Compartidos en Vistas Públicas

Las vistas públicas utilizan varios componentes compartidos para funcionalidad consistente y experiencia de usuario.

### ShoppingCartComponent

El componente de carrito aparece en la cabecera de la aplicación y proporciona acceso rápido a los contenidos del carrito.

```mermaid
graph TB
    ShoppingCartComponent["ShoppingCartComponent<br/>Div<br/>Widget de Cabecera"]
    
    ShoppingCartComponent --> Constructor["Constructor<br/>Inicializar UI"]
    Constructor --> IconContainer["Div: cartIconContainer<br/>posición: relativa"]
    IconContainer --> CartIcon["Icono: VaadinIcon.CART<br/>cursor: puntero"]
    IconContainer --> Badge["Span: cartBadge<br/>posición: absoluta<br/>top: -8px, right: -8px"]
    
    Constructor --> CartDialog["Diálogo: cartDialog<br/>ancho: 400px"]
    CartDialog --> DialogContent["VerticalLayout: cartContent"]
    
    IconContainer -->|Evento Clic| UpdateDisplay["updateCartDisplay()"]
    UpdateDisplay --> OpenDialog["cartDialog.open()"]
    
    UpdateDisplay --> GetItems["CartService.getCartItems()"]
    GetItems --> CheckEmpty{Ítems<br/>Vacíos?}
    
    CheckEmpty -->|Sí| EmptyMsg["Span: 'Tu carrito está vacío'"]
    CheckEmpty -->|No| BuildContent["Construir Contenido Carrito"]
    
    BuildContent --> Title["H3: 'Carrito de Compras'"]
    BuildContent --> ItemsList["VerticalLayout"]
    ItemsList --> Items["Para cada ítem:<br/>createCartItemDiv()"]
    
    Items --> ItemDiv["Div: Contenedor Ítem"]
    ItemDiv --> InfoDiv["Nombre Producto & Precio"]
    ItemDiv --> QuantityControls["Botones Cantidad:<br/>-, cantidad, +"]
    ItemDiv --> RemoveBtn["Botón Icono Basura"]
    
    QuantityControls --> DecreaseBtn["Botón '-'"]
    DecreaseBtn --> CheckQty{Cantidad<br/>> 1?}
    CheckQty -->|Sí| UpdateQty["updateCartItemQuantity()"]
    CheckQty -->|No| RemoveItem["removeFromCart()"]
    
    QuantityControls --> IncreaseBtn["Botón '+'"]
    IncreaseBtn --> IncQty["updateCartItemQuantity()"]
    
    RemoveBtn --> RemoveItem2["removeFromCart()"]
    
    BuildContent --> Separator["Div: Línea Separadora"]
    BuildContent --> TotalDiv["Visualización Precio Total"]
    TotalDiv --> GetTotal["CartService.getCartTotal()"]
    
    BuildContent --> Buttons["Contenedor Botones"]
    Buttons --> ViewCartBtn["Botón 'Ver Carrito'<br/>(deshabilitado)"]
    Buttons --> CheckoutBtn["Botón 'Comprar'<br/>navigate('checkout')"]
    
    UpdateDisplay --> UpdateBadge["updateBadge()"]
    UpdateBadge --> GetCount["CartService.getCartItemCount()"]
    GetCount --> SetBadge["Establecer texto badge & visibilidad"]

```

**Detalles de Implementación:**

**Visualización Badge:**

* Muestra el conteo total de ítems como número en badge circular rojo [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:46-62]().
* Visibilidad del badge controlada por conteo de ítems (oculto cuando es cero) [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:99-103]().
* Se actualiza automáticamente cuando el carrito es modificado [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:99]().

**Contenido del Diálogo del Carrito:**

* Abre al clic en icono de carrito, muestra estado actual del carrito [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:85-88]().
* Cada ítem renderizado con controles de cantidad en línea y botón eliminar [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:195-271]().
* La disminución de cantidad a cero elimina automáticamente el ítem [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:236-243]().
* Precio total calculado y mostrado prominentemente [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:146-159]().
* Botón de comprar navega a la ruta `/checkout` [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:176-182]().

**Métodos Públicos:**

* `refresh()`: Puede ser llamado externamente para actualizar visualización cuando cambia el carrito [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:276-281]().

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:26-94](), [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:96-187](), [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:195-282]()

### PaymentGatewayComponent

Un componente de diálogo para procesar pagos en pedidos pendientes.

| Característica | Implementación |
| --- | --- |
| Tipo Componente | `Dialog` extendiendo diálogo base |
| Disparador | Abierto desde MyOrdersView para pedidos PENDING |
| Ancho | 500px (max 90vw) |
| Métodos Pago | Tarjeta Crédito, Tarjeta Débito, PayPal, Transferencia |
| Procesamiento | Simulado con retraso de 1.5s vía `Thread.sleep()` |
| Acción Éxito | Actualiza pedido a estado CONFIRMED |
| Callback | Ejecuta `onPaymentSuccess` runnable para refrescar vista padre |

**Estructura del Diálogo:**

1. **Tarjeta Resumen Pedido**: Muestra ID pedido, conteo de ítems y monto total [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:81-129]().
2. **Sección Métodos Pago**: Grupo de botones de radio con tarjetas estilizadas para cada método [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:131-161]().
3. **Info Seguridad**: Icono candado con mensaje de encriptación SSL [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:206-225]().
4. **Botones Acción**: Botones Cancelar y "Realizar Pago" [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:227-244]().

**Flujo Procesamiento Pago:**

1. Validar método de pago seleccionado [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:248-253]().
2. Deshabilitar botón pagar para prevenir doble clic [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:256]().
3. Simular retraso API (1500ms) [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:262]().
4. Actualizar estado pedido a CONFIRMED vía `OrderService.updateOrder()` [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:265]().
5. Mostrar notificación de éxito [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:267-272]().
6. Ejecutar callback y cerrar diálogo [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:275-280]().

**Fuentes:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:25-49](), [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:51-244](), [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:246-288]()

### InvoiceDialogComponent

Un componente de utilidad estático para mostrar e imprimir facturas/tickets de pedido.

```mermaid
graph LR
    ShowInvoice["showInvoice(OrderDto)<br/>Método Estático"]
    
    ShowInvoice --> CreateDialog["Crear Diálogo<br/>ancho 600px"]
    CreateDialog --> BuildContent["Construir Contenido Factura"]
    
    BuildContent --> Header["Cabecera Restaurante<br/>'🍔 FOODIE'"]
    BuildContent --> InvoiceDetails["Detalles Factura:<br/>Ticket #, Fecha, Cliente"]
    BuildContent --> ItemsHeader["Cabecera Tabla Ítems"]
    BuildContent --> ItemsList["Bucle de Ítems<br/>Calcular Subtotales"]
    BuildContent --> Calculations["Cálculos IVA:<br/>Subtotal = Total/1.21<br/>IVA = Total - Subtotal"]
    BuildContent --> Footer["Pie:<br/>'¡Gracias por su compra!'"]
    BuildContent --> Buttons["Botones Imprimir & Cerrar"]
    
    Buttons --> PrintBtn["Botón Imprimir"]
    PrintBtn --> GenerateHTML["generatePrintContent()"]
    GenerateHTML --> PrintJS["JavaScript:<br/>window.open()<br/>print()<br/>close()"]

```

**Características Clave:**

**Diseño de Factura:**

* Fuente monoespaciada para apariencia estilo recibo [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:33]().
* Separadores punteados entre secciones para organización visual [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:45-47]().
* Tabla de cuatro columnas para ítems: Descripción (50%), Cantidad (15%), Precio Unitario (17%), Total (18%) [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:73-96]().

**Cálculo de IVA (Impuesto):**

* Asume 21% de IVA ya incluido en precios de producto [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:151-156]().
* Calcula subtotal antes de impuestos: `subtotal = totalWithIVA / 1.21` [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:155]().
* Deriva monto de IVA: `iva = totalWithIVA - subtotal` [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:156]().
* Muestra los tres valores (subtotal, IVA, total) en resumen [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:162-198]().

**Funcionalidad de Impresión:**

* Genera contenido HTML con CSS embebido para estilo de impresión [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:245-305]().
* Abre nueva ventana de navegador con contenido de factura [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:313-320]().
* Dispara automáticamente diálogo de impresión y cierra ventana tras imprimir.
* Diseño de impresión optimizado para impresoras térmicas de ancho 300px [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:249]().

**Fuentes:** [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:20-243](), [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:245-322]()

## Dependencias de Servicio

Las vistas públicas dependen de cinco clases de servicio primarias para lógica de negocio y acceso a datos.

```mermaid
graph TB
    subgraph "Vistas Públicas"
        MainView_sv["MainView"]
        MenuView_sv["MenuView"]
        CheckoutView_sv["CheckoutView"]
        MyOrdersView_sv["MyOrdersView"]
        ProfileView_sv["ProfileView"]
    end
    
    subgraph "Componentes Compartidos"
        ShoppingCartComponent_sv["ShoppingCartComponent"]
        PaymentGatewayComponent_sv["PaymentGatewayComponent"]
    end
    
    subgraph "Capa de Servicio"
        EstablishmentService_sv["EstablishmentService<br/>getEstablishment()"]
        ProductService_sv["ProductService<br/>getAllProductsAsDto()"]
        CartService_sv["CartService<br/>addToCart()<br/>removeFromCart()<br/>getCart()<br/>getCartTotal()<br/>clearCart()"]
        OrderService_sv["OrderService<br/>addOrder()<br/>updateOrder()<br/>updateOrderDetails()<br/>getAllOrdersAsDto()"]
        UserService_sv["UserService<br/>getCurrentUser()<br/>updateUserProfile()<br/>deleteUser()"]
    end
    
    MainView_sv --> EstablishmentService_sv
    
    MenuView_sv --> ProductService_sv
    MenuView_sv --> CartService_sv
    
    CheckoutView_sv --> CartService_sv
    CheckoutView_sv --> OrderService_sv
    CheckoutView_sv --> UserService_sv
    
    MyOrdersView_sv --> OrderService_sv
    MyOrdersView_sv --> UserService_sv
    
    ProfileView_sv --> UserService_sv
    
    ShoppingCartComponent_sv --> CartService_sv
    
    PaymentGatewayComponent_sv --> OrderService_sv

```

**Patrón de Inyección de Servicio:**

Todas las vistas y componentes reciben dependencias de servicio vía inyección por constructor:

* `MainView(EstablishmentService establishmentService)` [src/main/java/com/foodie/application/ui/views/MainView.java:29]()
* `CheckoutView(CartService, OrderService, UserService)` [src/main/java/com/foodie/application/ui/views/CheckoutView.java:62]()
* `MyOrdersView(OrderService, UserService)` [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:48]()
* `ProfileView(UserService)` [src/main/java/com/foodie/application/ui/views/ProfileView.java:46]()
* `ShoppingCartComponent(CartService)` [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:38]()
* `PaymentGatewayComponent(OrderDto, OrderService, Runnable)` [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:34]()

**Gestión de Sesión CartService:**

`CartService` opera únicamente en almacenamiento `VaadinSession` en lugar de persistencia de base de datos:

* Carrito almacenado en atributo de sesión con clave `"foodie_shopping_cart"` [src/main/java/com/foodie/application/service/CartService.java:24]().
* Carrito con alcance de sesión permite operaciones rápidas sin sobrecarga de base de datos [src/main/java/com/foodie/application/service/CartService.java:32-48]().
* Carrito persiste solo por la duración de la sesión del usuario.
* Contenidos del carrito convertidos a pedido persistido en base de datos al finalizar compra [src/main/java/com/foodie/application/ui/views/CheckoutView.java:420-433]().

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:27-32](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:42-64](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:42-50](), [src/main/java/com/foodie/application/ui/views/ProfileView.java:37-47](), [src/main/java/com/foodie/application/service/CartService.java:22-48]()

## Autenticación y Autorización

Las vistas públicas implementan verificaciones de autenticación en dos niveles:

### Verificaciones de Autenticación Programáticas

Las vistas que requieren autenticación verifican el estado del usuario en el constructor o `beforeEnter()`:

**Guardia de Navegación CheckoutView:**

* Implementa interfaz `BeforeEnterObserver` [src/main/java/com/foodie/application/ui/views/CheckoutView.java:40]().
* Valida que el carrito no esté vacío antes de permitir entrada [src/main/java/com/foodie/application/ui/views/CheckoutView.java:313-323]().
* Reenvía a MenuView si el carrito está vacío [src/main/java/com/foodie/application/ui/views/CheckoutView.java:317]().
* Verifica autenticación de usuario cuando se envía el pedido [src/main/java/com/foodie/application/ui/views/CheckoutView.java:411-417]().

**Autenticación MyOrdersView:**

* Verifica `userService.getCurrentUser()` en método `loadOrders()` [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:200]().
* Redirige a login si el usuario es nulo [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:203-206]().
* Filtra pedidos por nombre de usuario autenticado [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:213-215]().

**Autenticación ProfileView:**

* Verifica usuario en constructor, muestra aviso de login si es nulo [src/main/java/com/foodie/application/ui/views/ProfileView.java:55-60]().
* Muestra `createLoginRequiredMessage()` con botón de login [src/main/java/com/foodie/application/ui/views/ProfileView.java:72-91]().

### Acceso Anónimo

**MainView** y **MenuView** (no mostrada en archivos provistos) permiten acceso anónimo:

* Sin verificaciones de autenticación en constructor.
* MainView no extiende `MainLayout` que podría contener elementos específicos de usuario [src/main/java/com/foodie/application/ui/views/MainView.java:23]().
* Sirve como punto de entrada para usuarios no autenticados.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:311-324](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:408-417](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:199-227](), [src/main/java/com/foodie/application/ui/views/ProfileView.java:54-91]()

## Manejo de Errores y Feedback al Usuario

Las vistas públicas implementan patrones consistentes de manejo de errores y feedback al usuario usando el componente `Notification` de Vaadin.

### Patrones de Notificación

| Tipo Notificación | Variante | Uso | Ejemplo |
| --- | --- | --- | --- |
| Éxito | `LUMO_SUCCESS` | Operaciones exitosas | "Perfil actualizado correctamente" |
| Advertencia | `LUMO_WARNING` | Fallos de validación | "Por favor, selecciona un método de pago" |
| Error | `LUMO_ERROR` | Fallos de operación | "Error al procesar el pedido: {mensaje}" |
| Primaria | `LUMO_PRIMARY` | Informativo | "Función no implementada aún" |

**Ejemplos de Implementación:**

**Advertencias de Validación en CheckoutView:**

```java
Notification.show("Por favor, selecciona un tipo de entrega")
    .addThemeVariants(NotificationVariant.LUMO_WARNING);

```

[src/main/java/com/foodie/application/ui/views/CheckoutView.java:367-369]()

**Mensajes de Éxito en ProfileView:**

```java
Notification success = Notification.show(
    "Perfil actualizado correctamente",
    3000,
    Notification.Position.BOTTOM_CENTER
);
success.addThemeVariants(NotificationVariant.LUMO_SUCCESS);

```

[src/main/java/com/foodie/application/ui/views/ProfileView.java:307-312]()

**Manejo de Errores en MyOrdersView:**

```java
catch (Exception ex) {
    Notification.show("Error al cancelar el pedido: " + ex.getMessage())
        .addThemeVariants(NotificationVariant.LUMO_ERROR);
}

```

[src/main/java/com/foodie/application/ui/views/MyOrdersView.java:472-475]()

### Diálogos de Confirmación

Operaciones críticas requieren confirmación explícita del usuario vía `ConfirmDialog`:

**Cancelación de Pedido:**

* Cabecera: "Cancelar Pedido".
* Texto: Advertencia sobre irreversibilidad.
* Botón confirmar estilizado con `"error primary"` [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:455-461]().

**Envío de Pedido:**

* Muestra total del pedido y dirección de entrega.
* Diseño de dos botones: "Confirmar" y "Cancelar" [src/main/java/com/foodie/application/ui/views/CheckoutView.java:398-407]().

**Eliminación de Cuenta:**

* Enfatiza pérdida de datos con texto de advertencia fuerte.
* Botón confirmar estilizado con `"error primary"` [src/main/java/com/foodie/application/ui/views/ProfileView.java:393-401]().

### Validación de Formularios

**Validación En Línea:**

* Campo nombre completo valida límite de 100 caracteres [src/main/java/com/foodie/application/ui/views/ProfileView.java:165-173]().
* Campo teléfono valida solo entrada numérica [src/main/java/com/foodie/application/ui/views/ProfileView.java:186-195]().
* Confirmación de contraseña verifica coincidencia y longitud mínima [src/main/java/com/foodie/application/ui/views/ProfileView.java:359-375]().

**Validación Pre-envío:**

* CheckoutView valida tipo de entrega, dirección (si aplica) y método de pago antes de crear pedido [src/main/java/com/foodie/application/ui/views/CheckoutView.java:364-390]().
* ProfileView valida presencia de email y formato de teléfono antes de guardar [src/main/java/com/foodie/application/ui/views/ProfileView.java:274-293]().

**Fuentes:** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:364-390](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:398-407](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:454-479](), [src/main/java/com/foodie/application/ui/views/ProfileView.java:165-195](), [src/main/java/com/foodie/application/ui/views/ProfileView.java:274-320](), [src/main/java/com/foodie/application/ui/views/ProfileView.java:393-424]()