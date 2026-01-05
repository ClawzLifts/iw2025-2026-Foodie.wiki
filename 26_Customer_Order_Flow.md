# Flujo de Pedido del Cliente

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/service/CartService.java](src/main/java/com/foodie/application/service/CartService.java)
* [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java](src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java)
* [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java](src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java)
* [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java](src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java)
* [src/main/java/com/foodie/application/ui/views/CheckoutView.java](src/main/java/com/foodie/application/ui/views/CheckoutView.java)
* [src/main/java/com/foodie/application/ui/views/MyOrdersView.java](src/main/java/com/foodie/application/ui/views/MyOrdersView.java)
* [src/main/java/com/foodie/application/ui/views/ProfileView.java](src/main/java/com/foodie/application/ui/views/ProfileView.java)

</details>

## Propósito y Alcance

Este documento detalla el viaje completo del cliente, desde la navegación de productos, pasando por la gestión del carrito, hasta el checkout y la realización del pedido. Cubre la implementación técnica del carrito de compras, proceso de checkout, envío del pedido y acciones inmediatas post-pedido.

Para información sobre la progresión del estado del pedido y el cumplimiento después de la colocación, ver [Flujo de Cumplimiento de Pedido](%237.2). Para operaciones de gestión de pedidos administrativas, ver [Operaciones Administrativas](%237.3).

---

## Visión General del Flujo de Pedido

El flujo de pedido del cliente consta de seis etapas principales: navegación de productos, gestión del carrito, configuración de checkout, envío del pedido, confirmación y seguimiento del pedido. Cada etapa involucra componentes de UI y servicios específicos trabajando juntos para proporcionar una experiencia de pedido fluida.

```mermaid
flowchart TB
    Start["Cliente Visita<br/>MenuView"]
    
    Browse["Navegar Productos<br/>Ver ítems de menú,<br/>precios, descripciones"]
    
    AddCart["Añadir al Carrito<br/>CartService.addToCart()<br/>Almacenado en VaadinSession"]
    
    ViewCart["Revisar Carrito<br/>ShoppingCartComponent<br/>o CheckoutView"]
    
    ModifyCart{"¿Modificar<br/>Carrito?"}
    
    Checkout["Configurar Checkout<br/>CheckoutView<br/>- Tipo entrega<br/>- Dirección (si entrega)<br/>- Método pago<br/>- Notas"]
    
    ValidateOrder["Validar Pedido<br/>- Autenticación usuario<br/>- Carrito no vacío<br/>- Campos requeridos"]
    
    ConfirmDialog["Diálogo Confirmación<br/>Revisar total y dirección"]
    
    CreateOrder["Enviar Pedido<br/>OrderService.addOrder()<br/>- Crear Entidad Order<br/>- Crear Entidad Payment<br/>- Guardar en base de datos"]
    
    ClearCart["Limpiar Carrito<br/>CartService.clearCart()<br/>Remover de sesión"]
    
    Redirect["Navegar a MyOrdersView<br/>Mostrar ID pedido<br/>Mostrar mensaje éxito"]
    
    TrackOrder["Rastrear Pedido<br/>MyOrdersView<br/>- Ver detalles pedido<br/>- Verificar estado<br/>- Pagar si PENDING<br/>- Descargar factura si COMPLETED"]
    
    End["Flujo Pedido Completo"]
    
    Start --> Browse
    Browse --> AddCart
    AddCart --> ModifyCart
    ModifyCart -->|Sí| ViewCart
    ViewCart --> ModifyCart
    ModifyCart -->|No, proceder| Checkout
    Checkout --> ValidateOrder
    ValidateOrder --> ConfirmDialog
    ConfirmDialog --> CreateOrder
    CreateOrder --> ClearCart
    ClearCart --> Redirect
    Redirect --> TrackOrder
    TrackOrder --> End
    
    style Start fill:#e8f5e9
    style CreateOrder fill:#fff9c4
    style End fill:#e8f5e9

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:1-457](), [src/main/java/com/foodie/application/service/CartService.java:1-181](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:1-613]()

---

## Gestión de Carrito Basada en Sesión

El carrito se implementa como una estructura de datos con alcance de sesión almacenada en `VaadinSession`, proporcionando funcionalidad de carrito de compras con estado sin persistencia en base de datos. Este diseño permite operaciones de carrito rápidas y limpieza automática cuando las sesiones expiran.

### Arquitectura de CartService

La clase `CartService` gestiona todas las operaciones del carrito a través de la sesión de Vaadin:

| Método | Propósito | Tipo de Retorno |
| --- | --- | --- |
| `getCart()` | Recupera o crea carrito desde sesión | `List<ProductList>` |
| `addToCart(productId, name, price, qty)` | Añade producto o incrementa cantidad | `void` |
| `removeFromCart(productId)` | Elimina producto específico | `boolean` |
| `updateCartItemQuantity(productId, qty)` | Actualiza cantidad de producto | `boolean` |
| `clearCart()` | Elimina todos los ítems | `void` |
| `getCartItemCount()` | Cuenta ítems totales | `Integer` |
| `getCartTotal()` | Calcula precio total | `Double` |
| `getCartItems()` | Retorna lista de ítems inmodificable | `List<ProductList>` |

### Patrón de Almacenamiento de Sesión

```mermaid
flowchart LR
    VaadinSession["VaadinSession<br/>(Sesión Usuario)"]
    
    CartKey["CART_SESSION_KEY<br/>'foodie_shopping_cart'"]
    
    CartList["List&lt;ProductList&gt;<br/>ArrayList Sincronizado"]
    
    ProductList1["ProductList<br/>productId: 1<br/>productName: 'Burger'<br/>price: 8.50<br/>quantity: 2"]
    
    ProductList2["ProductList<br/>productId: 3<br/>productName: 'Fries'<br/>price: 3.00<br/>quantity: 1"]
    
    CartService["CartService<br/>getCart()<br/>addToCart()<br/>removeFromCart()"]
    
    CartService -->|"getAttribute(key)"| VaadinSession
    VaadinSession -->|"almacena"| CartKey
    CartKey -->|"mapea a"| CartList
    CartList -->|"contiene"| ProductList1
    CartList -->|"contiene"| ProductList2
    
    CartService -->|"setAttribute(key, list)"| VaadinSession

```

El carrito persiste a lo largo de la sesión del usuario. Cuando `VaadinSession` expira o el usuario cierra sesión, el carrito se destruye automáticamente. Los ítems del carrito se almacenan como objetos `ProductList` que contienen instantáneas (snapshots) de productos.

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:23-48](), [src/main/java/com/foodie/application/domain/ProductList.java]()

---

## Añadiendo Productos al Carrito

Los productos se añaden al carrito a través del método `CartService.addToCart()`. El servicio maneja la detección de duplicados y la agregación de cantidades automáticamente.

### Lógica de Añadir al Carrito

```mermaid
flowchart TD
    Start["addToCart(productId,<br/>productName, price, quantity)"]
    
    GetCart["getCart()<br/>Recuperar carrito de sesión"]
    
    SearchExisting["Stream ítems carrito<br/>Filtrar por productId.equals()"]
    
    Exists{"¿Producto<br/>existe en<br/>carrito?"}
    
    IncrementQty["existingItem.setQuantity(<br/>existingItem.getQuantity() + quantity)"]
    
    CreateNew["ProductList.builder()<br/>.productId(productId)<br/>.productName(productName)<br/>.price(price)<br/>.quantity(quantity)<br/>.build()"]
    
    AddToList["cart.add(newItem)"]
    
    LogDebug["log.debug()<br/>Operación carrito registrada"]
    
    End["Retornar (void)"]
    
    Start --> GetCart
    GetCart --> SearchExisting
    SearchExisting --> Exists
    Exists -->|"Sí<br/>(Optional.isPresent)"| IncrementQty
    Exists -->|"No<br/>(Optional.empty)"| CreateNew
    IncrementQty --> LogDebug
    CreateNew --> AddToList
    AddToList --> LogDebug
    LogDebug --> End

```

El método implementa adición idempotente: llamar a `addToCart(1, "Burger", 8.50, 2)` dos veces resulta en cantidad 4, no dos entradas separadas.

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:60-82]()

---

## Revisión y Modificación del Carrito

El `ShoppingCartComponent` proporciona una superposición de carrito interactiva accesible desde la navegación principal. Los usuarios pueden revisar ítems, ajustar cantidades y navegar al checkout.

### Estructura de ShoppingCartComponent

```mermaid
flowchart TB
    Component["ShoppingCartComponent<br/>extiende Div"]
    
    CartIcon["Icon(VaadinIcon.CART)<br/>Icono carrito clicable"]
    
    CartBadge["Span<br/>Muestra conteo ítems<br/>Superposición badge rojo"]
    
    CartDialog["Dialog<br/>ancho: 400px<br/>Cabecera: 'Carrito de Compras'"]
    
    CartContent["VerticalLayout<br/>Área contenido dinámico"]
    
    EmptyState["Estado Vacío<br/>'Tu carrito está vacío'"]
    
    ItemsList["Tarjetas Ítem<br/>Para cada ProductList"]
    
    ItemCard["HorizontalLayout por ítem<br/>- Nombre producto & precio<br/>- Controles cantidad<br/>- Botón eliminar"]
    
    QtyControls["Div<br/>- Botón('-')<br/>- Span(cantidad)<br/>- Botón('+')"]
    
    RemoveBtn["Botón(VaadinIcon.TRASH)<br/>removeFromCart(productId)"]
    
    TotalSection["Div<br/>'Total: €XX.XX'<br/>Texto verde"]
    
    ActionButtons["HorizontalLayout<br/>- 'Ver Carrito' (48%)<br/>- 'Comprar' (48%)"]
    
    CheckoutNav["Navegar a 'checkout'<br/>Cerrar diálogo"]
    
    Component --> CartIcon
    Component --> CartBadge
    CartIcon -->|"Listener Clic"| CartDialog
    CartDialog --> CartContent
    CartContent -->|"Si cart.isEmpty()"| EmptyState
    CartContent -->|"Si carrito tiene ítems"| ItemsList
    ItemsList --> ItemCard
    ItemCard --> QtyControls
    ItemCard --> RemoveBtn
    CartContent --> TotalSection
    CartContent --> ActionButtons
    ActionButtons --> CheckoutNav
    
    QtyControls -->|"clic '+'"| UpdateQty["updateCartItemQuantity()<br/>cantidad + 1"]
    QtyControls -->|"clic '-'"| DecreaseQty["¿cantidad > 1?<br/>Actualizar : Eliminar"]
    RemoveBtn -->|"Clic"| RemoveItem["removeFromCart(productId)"]
    
    UpdateQty --> Refresh["updateCartDisplay()"]
    DecreaseQty --> Refresh
    RemoveItem --> Refresh

```

**Características Clave:**

* **Actualizaciones de Badge**: El badge del carrito muestra el conteo total de ítems vía `CartService.getCartItemCount()` [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:99-103]().
* **Controles de Cantidad**: Botones incrementar/decrementar actualizan cantidades en tiempo real [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:232-256]().
* **Eliminar Ítems**: Botón icono basura elimina ítems inmediatamente [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:261-267]().
* **Total Dinámico**: Precio total recalculado en cada refresco de visualización usando `CartService.getCartTotal()` [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:146-159]().

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:26-282]()

---

## Proceso de Checkout

La `CheckoutView` proporciona un diseño de dos columnas para la finalización del pedido. La sección izquierda muestra ítems del carrito con opciones de eliminación, mientras que la sección derecha recolecta información de entrega y pago.

### Jerarquía de Componentes CheckoutView

```mermaid
flowchart TB
    CheckoutView["CheckoutView<br/>@Route('checkout')<br/>extiende VerticalLayout"]
    
    MainContent["HorizontalLayout mainContent<br/>Diseño dos columnas<br/>gap: 2rem"]
    
    LeftSection["VerticalLayout<br/>'Detalle de tu Pedido'<br/>flex-grow: 1"]
    
    RightSection["VerticalLayout<br/>'Resumen del Pedido'<br/>ancho: 400px<br/>sticky"]
    
    CartGrid["Grid&lt;ProductList&gt;<br/>Columnas:<br/>- Producto<br/>- Cantidad<br/>- Precio Unitario<br/>- Subtotal<br/>- Acción (eliminar)"]
    
    OrderSummary["Div<br/>Contenedor Resumen<br/>- Conteo ítems<br/>- Subtotal<br/>- Envío (gratis)<br/>- TOTAL (negrita, grande)"]
    
    DeliveryType["ComboBox&lt;String&gt;<br/>deliveryTypeCombo<br/>Ítems: 'Recoger/Mesa',<br/>'A Domicilio'"]
    
    AddressField["TextField<br/>addressField<br/>Visible solo si 'A Domicilio'<br/>Requerido para entrega"]
    
    NotesField["TextArea<br/>notesField<br/>altura: 80px<br/>Placeholder: 'Alergias, instrucciones...'"]
    
    PaymentMethodCombo["ComboBox&lt;PaymentMethod&gt;<br/>paymentMethodCombo<br/>CASH, CARD, BIZUM, PAYPAL<br/>Requerido"]
    
    ProceedButton["Botón<br/>'Completar Pedido'<br/>PRIMARY + SUCCESS<br/>Icono: CREDIT_CARD"]
    
    BackButton["Botón<br/>'Volver al Menú'<br/>TERTIARY<br/>Navegar a 'foodmenu'"]
    
    CheckoutView --> MainContent
    MainContent --> LeftSection
    MainContent --> RightSection
    LeftSection --> CartGrid
    RightSection --> OrderSummary
    RightSection --> DeliveryType
    RightSection --> AddressField
    RightSection --> NotesField
    RightSection --> PaymentMethodCombo
    RightSection --> ProceedButton
    RightSection --> BackButton
    
    DeliveryType -->|"ValueChangeListener"| ToggleAddress["isDelivery = 'A Domicilio'<br/>addressField.setVisible(isDelivery)"]
    
    ProceedButton -->|"Clic"| CompleteOrder["completeOrder()"]

```

### Flujo de Validación de Checkout

```mermaid
flowchart TD
    CompleteOrder["completeOrder()<br/>Manejador clic botón"]
    
    ValidateDelivery{"deliveryTypeCombo<br/>.isEmpty()?"}
    
    ValidateAddress{"deliveryType ==<br/>'A Domicilio'<br/>&&<br/>addressField.isEmpty()?"}
    
    ValidatePayment{"paymentMethodCombo<br/>.isEmpty()?"}
    
    ValidateCart{"cart == null<br/>||<br/>cart.isEmpty()?"}
    
    CalculateTotal["Calcular totalAmount<br/>cart.stream()<br/>.mapToDouble(item -> price * qty)<br/>.sum()"]
    
    ShowConfirmDialog["ConfirmDialog<br/>'¿Confirmas tu pedido<br/>por XX.XX €?'"]
    
    CheckUser{"userService<br/>.getCurrentUser()<br/>!= null?"}
    
    RedirectLogin["Navegar a 'login'<br/>Mostrar notificación advertencia"]
    
    CreateOrder["orderService.addOrder(<br/>userId, cartItems, paymentMethod,<br/>address, notes)"]
    
    ClearCart["cartService.clearCart()"]
    
    ShowSuccess["Notificación<br/>'¡Pedido completado!<br/>Tu número es: #XX'<br/>5000ms, MIDDLE"]
    
    Navigate["ui.navigate('myorders')"]
    
    ErrorMsg["Mostrar notificación error<br/>LUMO_WARNING o LUMO_ERROR"]
    
    CompleteOrder --> ValidateDelivery
    ValidateDelivery -->|Sí| ErrorMsg
    ValidateDelivery -->|No| ValidateAddress
    ValidateAddress -->|Sí| ErrorMsg
    ValidateAddress -->|No| ValidatePayment
    ValidatePayment -->|Sí| ErrorMsg
    ValidatePayment -->|No| ValidateCart
    ValidateCart -->|Sí| ErrorMsg
    ValidateCart -->|No| CalculateTotal
    CalculateTotal --> ShowConfirmDialog
    ShowConfirmDialog -->|Cancelar| CompleteOrder
    ShowConfirmDialog -->|Confirmar| CheckUser
    CheckUser -->|No| RedirectLogin
    CheckUser -->|Sí| CreateOrder
    CreateOrder --> ClearCart
    ClearCart --> ShowSuccess
    ShowSuccess --> Navigate
    CreateOrder -->|Excepción| ErrorMsg

```

La secuencia de validación asegura que todos los campos requeridos estén poblados antes del envío del pedido. El campo de dirección es condicionalmente requerido basado en la selección del tipo de entrega.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:364-456](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:221-233]()

---

## Envío y Creación de Pedido

El envío del pedido transforma el carrito de sesión en una entidad `Order` persistente con una entidad `Payment` asociada. El método `OrderService.addOrder()` coordina esta transacción.

### Flujo de Servicio de Creación de Pedido

```mermaid
flowchart TD
    AddOrder["OrderService.addOrder(<br/>userId, items, paymentMethod,<br/>deliveryAddress, notes)"]
    
    GetUser["userRepository<br/>.findById(userId)<br/>.orElseThrow()"]
    
    CreatePayment["paymentService.createPayment(<br/>paymentMethod, totalAmount)"]
    
    BuildOrder["Order.builder()<br/>.user(user)<br/>.payment(payment)<br/>.items(jsonbItems)<br/>.date(LocalDate.now())<br/>.status(OrderStatus.PENDING)<br/>.deliveryAddress(address)<br/>.notes(notes)<br/>.build()"]
    
    SaveOrder["orderRepository.save(order)"]
    
    ReturnId["return order.getId()"]
    
    AddOrder --> GetUser
    GetUser --> CreatePayment
    CreatePayment --> BuildOrder
    BuildOrder --> SaveOrder
    SaveOrder --> ReturnId
    
    CreatePayment -.crea.-> PaymentEntity["Entidad Payment<br/>método: CASH/CARD/BIZUM/PAYPAL<br/>monto: total<br/>estado: PENDING"]
    
    BuildOrder -.crea.-> OrderEntity["Entidad Order<br/>usuario: referencia User<br/>pago: referencia Payment<br/>items: JSONB ProductList[]<br/>estado: PENDING<br/>fecha: hoy"]

```

**Detalles Críticos de Implementación:**

| Aspecto | Implementación | Referencia Archivo |
| --- | --- | --- |
| **Instantánea Carrito** | Ítems del carrito copiados a `ProductListDto` y serializados a JSONB | [CheckoutView.java:422-428]() |
| **Estado Inicial** | Todos los pedidos comienzan con `OrderStatus.PENDING` | Modelo de dominio |
| **Registro de Pago** | Entidad `Payment` separada creada vía `PaymentService` | Referenciado en OrderService |
| **Límite de Transacción** | `@Transactional` asegura creación atómica de Order + Payment | OrderService |
| **Limpieza de Carrito** | `CartService.clearCart()` llamado tras creación exitosa de pedido | [CheckoutView.java:436]() |

La transformación carrito-a-pedido preserva detalles exactos del producto (nombre, precio) al momento del pedido, previniendo que cambios retroactivos de precio afecten pedidos históricos.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:408-453](), [src/main/java/com/foodie/application/service/CartService.java:130-134]()

---

## Acciones Post-Pedido

Después de la colocación del pedido, los clientes son redirigidos a `MyOrdersView` donde pueden rastrear pedidos, realizar pagos para pedidos pendientes y descargar facturas para pedidos completados.

### Estructura de Componente MyOrdersView

```mermaid
flowchart TB
    MyOrdersView["MyOrdersView<br/>@Route('myorders')<br/>extiende VerticalLayout"]
    
    Header["HorizontalLayout<br/>H1: 'Mis Pedidos'<br/>Botón: 'Volver al Menú'"]
    
    EmptyState["Div<br/>'No tienes pedidos'<br/>Icono: 🛒<br/>Botón: 'Ir al Menú'"]
    
    OrdersGrid["Grid&lt;OrderDto&gt;<br/>Muestra pedidos de usuario"]
    
    ColFecha["Columna: Fecha<br/>order.getDate().toString()"]
    
    ColId["Columna: ID Pedido<br/>'#' + order.getId()"]
    
    ColItems["Columna: Artículos<br/>order.getItems().size()"]
    
    ColTotal["Columna: Total<br/>payment.getPaymentAmount()"]
    
    ColStatus["Columna: Estado<br/>getStatusLabel(status)"]
    
    ColActions["Columna Componente: Acción<br/>Botones condicionales"]
    
    PayButton["Botón 'Pagar'<br/>Visible si PENDING<br/>Icono: CREDIT_CARD"]
    
    InvoiceButton["Botón 'Ticket/Factura'<br/>Visible si COMPLETED<br/>Icono: FILE_TEXT"]
    
    DetailsButton["Botón 'Detalles'<br/>Siempre visible<br/>Icono: EYE"]
    
    MyOrdersView --> Header
    MyOrdersView --> EmptyState
    MyOrdersView --> OrdersGrid
    OrdersGrid --> ColFecha
    OrdersGrid --> ColId
    OrdersGrid --> ColItems
    OrdersGrid --> ColTotal
    OrdersGrid --> ColStatus
    OrdersGrid --> ColActions
    ColActions --> PayButton
    ColActions --> InvoiceButton
    ColActions --> DetailsButton
    
    PayButton -->|Clic| OpenPaymentGateway["PaymentGatewayComponent<br/>Procesar pago"]
    InvoiceButton -->|Clic| ShowInvoice["InvoiceDialogComponent<br/>.showInvoice(order)"]
    DetailsButton -->|Clic| ShowDetails["showOrderDetails(order)<br/>Diálogo con info completa"]

```

### Visualización de Estado del Pedido

El método `getStatusLabel()` mapea valores del enum `OrderStatus` a etiquetas amigables en español con indicadores emoji:

| OrderStatus | Etiqueta Visualización | Uso |
| --- | --- | --- |
| `PENDING` | ⏳ Pendiente | Pago no completado |
| `CONFIRMED` | ✓ Confirmado | Pago procesado, esperando preparación |
| `PREPARING` | 👨‍🍳 Preparando | Cocina está preparando pedido |
| `READY` | ✓✓ Listo | Pedido listo para retiro/entrega |
| `ON_THE_WAY` | 🚚 En camino | Entrega en progreso |
| `COMPLETED` | 📦 Completado | Pedido entregado/retirado |
| `CANCELLED` | ✕ Cancelado | Pedido cancelado por usuario/admin |
| `FAILED` | ✕ Error | Fallo en procesamiento de pedido |

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:492-505]()

### Integración de Pasarela de Pago

Para pedidos en estado `PENDING`, el botón "Pagar" abre el diálogo `PaymentGatewayComponent`:

```mermaid
flowchart TD
    PayButton["Clic botón 'Pagar'<br/>en pedido PENDING"]
    
    OpenGateway["PaymentGatewayComponent<br/>nueva instancia creada"]
    
    DisplayDialog["Diálogo abierto<br/>ancho: 500px<br/>modal: true"]
    
    OrderSummary["Tarjeta Resumen Pedido<br/>- Pedido #ID<br/>- Conteo ítems<br/>- Monto total"]
    
    PaymentMethods["Selección Método Pago<br/>RadioButtonGroup:<br/>- credit_card<br/>- debit_card<br/>- paypal<br/>- bank_transfer"]
    
    SecurityInfo["Info Seguridad<br/>Icono Candado: Encriptación SSL"]
    
    PayButton2["Botón 'Realizar Pago'<br/>PRIMARY + SUCCESS<br/>Icono: CREDIT_CARD"]
    
    ProcessPayment["processPayment()<br/>- Deshabilitar botón<br/>- Simular retraso API (1500ms)<br/>- Actualizar estado pedido"]
    
    UpdateOrder["orderService.updateOrder(<br/>orderId, OrderStatus.CONFIRMED)"]
    
    SuccessNotif["Notificación<br/>'✓ Pago realizado con éxito'<br/>3000ms, TOP_CENTER"]
    
    CallCallback["onPaymentSuccess.run()<br/>Recargar pedidos en MyOrdersView"]
    
    CloseDialog["Cerrar diálogo pago"]
    
    PayButton --> OpenGateway
    OpenGateway --> DisplayDialog
    DisplayDialog --> OrderSummary
    DisplayDialog --> PaymentMethods
    DisplayDialog --> SecurityInfo
    DisplayDialog --> PayButton2
    PayButton2 --> ProcessPayment
    ProcessPayment --> UpdateOrder
    UpdateOrder --> SuccessNotif
    SuccessNotif --> CallCallback
    CallCallback --> CloseDialog

```

**Notas Clave de Implementación:**

* El procesamiento de pago se simula con `Thread.sleep(1500)` para imitar latencia de API [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:262]().
* El estado del pedido cambia de `PENDING` a `CONFIRMED` (no directamente a `COMPLETED`) [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:265]().
* El estado de pago en la entidad `Payment` permanece gestionado separadamente del estado del pedido.
* El mecanismo de callback (`Runnable onPaymentSuccess`) dispara `loadOrders()` en `MyOrdersView` para refrescar la grilla [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:536-542]().

**Fuentes:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:34-288](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:535-543]()

### Generación de Factura

Para pedidos en estado `COMPLETED`, el botón "Ticket/Factura" genera un diálogo de factura imprimible:

```mermaid
flowchart TD
    InvoiceButton["Clic 'Ticket/Factura'<br/>en pedido COMPLETED"]
    
    ShowInvoice["InvoiceDialogComponent<br/>.showInvoice(order)"]
    
    CreateDialog["Diálogo creado<br/>ancho: 600px<br/>maxHeight: 90vh"]
    
    Header["Sección Cabecera<br/>🍔 FOODIE<br/>Restaurant & Food Service"]
    
    OrderInfo["Información Pedido<br/>- Ticket #ID<br/>- Fecha<br/>- Cliente (username)"]
    
    ItemsTable["Tabla Ítems<br/>Columnas: Descripción, Cant., P.Unit, Total<br/>Fuente Monoespaciada"]
    
    Calculations["Cálculos Impuesto<br/>subtotal = totalConIVA / 1.21<br/>iva = totalConIVA - subtotal<br/>TOTAL = totalConIVA"]
    
    Footer["Sección Pie<br/>'¡Gracias por su compra!'<br/>'Vuelva pronto'"]
    
    PrintButton["Botón 'Imprimir'<br/>PRIMARY<br/>Icono: PRINT"]
    
    GenerateHTML["generatePrintContent()<br/>Construir HTML con:<br/>- Estilos en línea<br/>- Fuente monoespaciada<br/>- Ancho 300px<br/>- Filas ítem<br/>- Desglose impuesto"]
    
    PrintJS["printTicket(htmlContent)<br/>window.open()<br/>win.print()<br/>win.close()"]
    
    InvoiceButton --> ShowInvoice
    ShowInvoice --> CreateDialog
    CreateDialog --> Header
    CreateDialog --> OrderInfo
    CreateDialog --> ItemsTable
    CreateDialog --> Calculations
    CreateDialog --> Footer
    CreateDialog --> PrintButton
    PrintButton --> GenerateHTML
    GenerateHTML --> PrintJS

```

**Cálculo de IVA (Impuesto):**
La factura asume que los precios incluyen 21% de IVA (IVA español). El cálculo de desglose:

* **Total con IVA** = Suma de todos los subtotales de ítems (precios almacenados).
* **Subtotal sin IVA** = Total ÷ 1.21.
* **Monto IVA** = Total - Subtotal.

Este cálculo inverso se usa porque los precios de productos en la base de datos ya incluyen impuesto [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:154-156]().

**Fuentes:** [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:24-322](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:170-175]()

---

## Modificación y Cancelación de Pedido

`MyOrdersView` proporciona acciones para modificar o cancelar pedidos basado en su estado actual.

### Campos de Pedido Modificables

Para pedidos en estado `PENDING`, el botón "Modificar Pedido" abre un diálogo permitiendo cambios a:

| Campo | Tipo de Entrada | Validación |
| --- | --- | --- |
| **Dirección de Entrega** | `TextArea` (altura 80px) | Opcional, longitud máx impuesta por BD |
| **Notas de Pedido** | `TextArea` (altura 80px) | Instrucciones especiales opcionales |

```mermaid
flowchart TD
    DetailsDialog["Diálogo Detalles Pedido<br/>Pedido PENDING"]
    
    ModifyButton["Botón 'Modificar Pedido'<br/>Icono: EDIT<br/>Variante PRIMARY"]
    
    ModifyDialog["Diálogo Modificación<br/>ancho: 500px"]
    
    AddressTextArea["TextArea<br/>'Dirección de Entrega'<br/>altura: 80px<br/>Pre-llenado con valor actual"]
    
    NotesTextArea["TextArea<br/>'Notas Adicionales'<br/>altura: 80px<br/>Pre-llenado con valor actual"]
    
    SaveButton["Botón 'Guardar Cambios'<br/>Icono: CHECK<br/>Variante PRIMARY"]
    
    UpdateService["orderService.updateOrderDetails(<br/>orderId, notas, direccion)"]
    
    SuccessNotif["Notificación<br/>'Pedido modificado exitosamente'<br/>LUMO_SUCCESS"]
    
    CloseDialogs["Cerrar diálogo modificar<br/>Cerrar diálogo detalles"]
    
    ReloadOrders["loadOrders()<br/>Refrescar grilla pedidos"]
    
    DetailsDialog --> ModifyButton
    ModifyButton --> ModifyDialog
    ModifyDialog --> AddressTextArea
    ModifyDialog --> NotesTextArea
    ModifyDialog --> SaveButton
    SaveButton --> UpdateService
    UpdateService --> SuccessNotif
    SuccessNotif --> CloseDialogs
    CloseDialogs --> ReloadOrders
    UpdateService -->|Excepción| ErrorNotif["Mostrar notificación error"]

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:548-611]()

### Flujo de Cancelación de Pedido

Pedidos en estado `PENDING` o `CONFIRMED` pueden ser cancelados por el cliente:

```mermaid
flowchart TD
    DetailsDialog["Diálogo Detalles Pedido<br/>Pedido PENDING o CONFIRMED"]
    
    CancelButton["Botón 'Cancelar Pedido'<br/>Icono: TRASH<br/>Variante LUMO_ERROR"]
    
    ConfirmDialog["ConfirmDialog<br/>'¿Estás seguro de que<br/>deseas cancelar este pedido?'<br/>'Esta acción no se puede deshacer.'"]
    
    ConfirmYes["Usuario hace clic<br/>'Cancelar Pedido'"]
    
    ConfirmNo["Usuario hace clic<br/>'No, Volver'"]
    
    UpdateStatus["orderService.updateOrder(<br/>orderId, OrderStatus.CANCELLED)"]
    
    SuccessNotif["Notificación<br/>'Pedido cancelado exitosamente'<br/>LUMO_SUCCESS"]
    
    CloseDialogs["Cerrar diálogo confirmación<br/>Cerrar diálogo detalles"]
    
    ReloadOrders["loadOrders()<br/>Refrescar grilla pedidos"]
    
    DetailsDialog --> CancelButton
    CancelButton --> ConfirmDialog
    ConfirmDialog --> ConfirmNo
    ConfirmDialog --> ConfirmYes
    ConfirmYes --> UpdateStatus
    UpdateStatus --> SuccessNotif
    SuccessNotif --> CloseDialogs
    CloseDialogs --> ReloadOrders
    UpdateStatus -->|Excepción| ErrorNotif["Mostrar notificación error<br/>'Error al cancelar el pedido'"]
    ConfirmNo --> DetailsDialog

```

**Reglas de Negocio:**

* Solo pedidos `PENDING` y `CONFIRMED` pueden ser cancelados [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:357-362]().
* La cancelación es irreversible (sin funcionalidad deshacer).
* Una vez cancelado, el estado del pedido cambia a `OrderStatus.CANCELLED` permanentemente.
* Los pedidos cancelados permanecen visibles en el historial de pedidos para mantenimiento de registros.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:454-479]()

---

## Resumen de Flujo de Datos

El flujo completo de pedido del cliente involucra transformación de datos a través de múltiples capas:

```mermaid
flowchart LR
    subgraph "Capa Sesión"
        Cart["VaadinSession<br/>List&lt;ProductList&gt;<br/>Datos carrito transitorio"]
    end
    
    subgraph "Capa DTO"
        ProductListDto["ProductListDto<br/>Instantánea producto<br/>para serialización"]
        
        OrderDto["OrderDto<br/>Vista pedido completa<br/>con info usuario/pago"]
    end
    
    subgraph "Capa Dominio"
        Order["Entidad Order<br/>@Entity<br/>Registro persistente"]
        
        Payment["Entidad Payment<br/>@Entity<br/>Detalles pago"]
        
        User["Entidad User<br/>@Entity<br/>Referencia cliente"]
    end
    
    subgraph "Base de Datos"
        OrdersTable["tabla orders<br/>columna items JSONB"]
        
        PaymentsTable["tabla payments"]
        
        UsersTable["tabla users"]
    end
    
    Cart -->|"Checkout:<br/>Transformar a DTO"| ProductListDto
    ProductListDto -->|"OrderService<br/>.addOrder()"| Order
    Order -->|"JPA save()"| OrdersTable
    Order -.referencia.-> Payment
    Order -.referencia.-> User
    Payment -->|"JPA save()"| PaymentsTable
    User -.existe en.-> UsersTable
    
    OrdersTable -->|"Consulta &<br/>fetch"| Order
    Order -->|"Conversión<br/>DTO"| OrderDto
    OrderDto -->|"Mostrar en"| MyOrdersView["MyOrdersView<br/>Grid&lt;OrderDto&gt;"]

```

**Puntos de Transformación Clave:**

1. **Carrito a DTO**: Ítems del carrito (`ProductList`) transformados a `ProductListDto` durante checkout [src/main/java/com/foodie/application/ui/views/CheckoutView.java:422-428]().
2. **DTO a Entidad**: `OrderService` crea entidad `Order` desde DTOs con serialización JSONB.
3. **Entidad a DTO**: `OrderService.getAllOrdersAsDto()` convierte entidades de regreso a DTOs para visualización [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:210]().
4. **Aislamiento de Sesión**: El carrito existe solo en `VaadinSession` hasta el envío del pedido.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:1-457](), [src/main/java/com/foodie/application/service/CartService.java:1-181](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:1-613]()