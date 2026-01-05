# Compras y Checkout

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/service/CartService.java](src/main/java/com/foodie/application/service/CartService.java)
* [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java](src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java)
* [src/main/java/com/foodie/application/ui/views/CheckoutView.java](src/main/java/com/foodie/application/ui/views/CheckoutView.java)

</details>

## Propósito y Alcance

Este documento cubre la funcionalidad de compras y checkout orientada al cliente en la aplicación Foodie. Describe cómo los usuarios navegan por los productos, gestionan su carrito de compras y completan la colocación del pedido. El sistema utiliza almacenamiento de carrito basado en sesión y un proceso de checkout de múltiples pasos con configuración de entrega y pago.

**Cobertura:**

* Interfaz de navegación de productos (`MenuView`).
* Gestión de carrito basado en sesión (`CartService`, `ShoppingCartComponent`).
* Checkout y finalización de pedido (`CheckoutView`).

**Documentación Relacionada:**

* Para la página de inicio y el punto de entrada inicial del cliente, ver [Página de Inicio](%235.1.1).
* Para el seguimiento de pedidos post-compra, ver [Seguimiento de Pedidos y Perfil](%235.1.3).
* Para detalles de arquitectura del servicio de carrito, ver [Servicio de Carrito](%234.3).
* Para lógica de negocio de creación de pedidos, ver [Servicio de Pedidos](%234.1).

---

## Arquitectura del Flujo de Compra

El sistema de compras y checkout sigue un flujo lineal desde el descubrimiento de productos a través de la gestión del carrito hasta la finalización del pedido. La arquitectura utiliza almacenamiento de sesión para el estado del carrito y se integra con múltiples servicios para el procesamiento de pedidos.

### Secuencia de Compra de Extremo a Extremo

```mermaid
sequenceDiagram
    participant Cliente
    participant MenuView
    participant CartService
    participant VaadinSession
    participant ShoppingCartComponent
    participant CheckoutView
    participant OrderService
    participant UserService

    Cliente->>MenuView: "Navegar productos"
    MenuView->>Cliente: "Mostrar productos"
    
    Cliente->>MenuView: "Clic Añadir al Carrito"
    MenuView->>CartService: "addToCart(productId, name, price, qty)"
    CartService->>VaadinSession: "Almacenar datos carrito"
    CartService->>ShoppingCartComponent: "Actualizar badge"
    ShoppingCartComponent->>Cliente: "Mostrar conteo ítems"
    
    Cliente->>ShoppingCartComponent: "Clic icono carrito"
    ShoppingCartComponent->>CartService: "getCartItems()"
    CartService->>VaadinSession: "Recuperar carrito"
    ShoppingCartComponent->>Cliente: "Mostrar diálogo carrito"
    
    Cliente->>ShoppingCartComponent: "Clic Checkout"
    ShoppingCartComponent->>CheckoutView: "Navegar a checkout"
    CheckoutView->>CartService: "getCart()"
    CheckoutView->>Cliente: "Mostrar formulario pedido"
    
    Cliente->>CheckoutView: "Enviar pedido"
    CheckoutView->>CheckoutView: "Validar entradas"
    CheckoutView->>UserService: "getCurrentUser()"
    UserService->>CheckoutView: "Retornar usuario"
    CheckoutView->>OrderService: "addOrder(userId, items, payment, address, notes)"
    OrderService->>CheckoutView: "Retornar orderId"
    CheckoutView->>CartService: "clearCart()"
    CheckoutView->>Cliente: "Mostrar éxito, navegar a Mis Pedidos"

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:1-457](), [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:1-283](), [src/main/java/com/foodie/application/service/CartService.java:1-181]()

---

## Gestión de Carrito Basada en Sesión

El sistema de carrito usa `VaadinSession` para almacenamiento temporal, manteniendo los datos del carrito en memoria sin persistencia en base de datos. Este diseño proporciona operaciones de carrito rápidas y limpieza automática cuando las sesiones expiran.

### Arquitectura de CartService

La clase `CartService` proporciona todas las operaciones del carrito y gestiona el atributo de sesión llamado `"foodie_shopping_cart"`.

**Métodos Principales:**

| Método | Propósito | Tipo de Retorno |
| --- | --- | --- |
| `getCart()` | Recupera carrito de sesión, crea si no existe | `List<ProductList>` |
| `addToCart(id, name, price, qty)` | Añade ítem o incrementa cantidad | `void` |
| `removeFromCart(productId)` | Elimina ítem completamente | `boolean` |
| `updateCartItemQuantity(id, qty)` | Actualiza cantidad o elimina si ≤ 0 | `boolean` |
| `clearCart()` | Vacía el carrito completo | `void` |
| `getCartItemCount()` | Suma de todas las cantidades | `Integer` |
| `getCartTotal()` | Suma de precio × cantidad | `Double` |
| `isCartEmpty()` | Verifica si el carrito tiene ítems | `boolean` |
| `getCartItems()` | Vista inmodificable del carrito | `List<ProductList>` |

### Patrón de Almacenamiento de Sesión

```mermaid
graph TB
    VaadinSession["VaadinSession<br/>Almacenamiento Sesión HTTP"]
    CartService["CartService<br/>@Service"]
    CartAttribute["Atributo Sesión<br/>Clave: 'foodie_shopping_cart'<br/>Valor: List&lt;ProductList&gt;"]
    ProductList["ProductList<br/>• productId: Integer<br/>• productName: String<br/>• price: Double<br/>• quantity: Integer"]
    
    CartService -->|"getAttribute(key)"| VaadinSession
    CartService -->|"setAttribute(key, cart)"| VaadinSession
    VaadinSession -->|"almacena"| CartAttribute
    CartAttribute -->|"contiene"| ProductList
    
    MenuView["MenuView"]
    ShoppingCartComponent["ShoppingCartComponent"]
    CheckoutView["CheckoutView"]
    
    MenuView -->|"addToCart()"| CartService
    ShoppingCartComponent -->|"getCartItems()"| CartService
    CheckoutView -->|"getCart()"| CartService
    CheckoutView -->|"clearCart()"| CartService

```

**Detalles Clave de Implementación:**

El carrito se almacena como una lista sincronizada en la sesión [src/main/java/com/foodie/application/service/CartService.java:32-48]():

* Clave de sesión: `"foodie_shopping_cart"`.
* Crea `Collections.synchronizedList(new ArrayList<>())` si no está presente.
* Retorna lista vacía si `VaadinSession.getCurrent()` es nulo.

Al añadir ítems [src/main/java/com/foodie/application/service/CartService.java:60-82]():

* Verifica si el producto ya existe en el carrito por `productId`.
* Si existe: incrementa la cantidad existente.
* Si es nuevo: crea instancia `ProductList.builder()` y añade al carrito.

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:1-181]()

---

## Componente de Carrito de Compras

El `ShoppingCartComponent` proporciona un widget de carrito persistente en la cabecera de la aplicación, mostrando el conteo de ítems y proporcionando acceso rápido a los contenidos del carrito vía un diálogo.

### Estructura del Componente

```mermaid
graph TB
    ShoppingCartComponent["ShoppingCartComponent<br/>extiende Div"]
    
    CartIcon["Icon(VaadinIcon.CART)<br/>Icono carrito"]
    CartBadge["Span cartBadge<br/>Badge conteo ítems<br/>• Fondo rojo<br/>• Posición absoluta<br/>• top: -8px, right: -8px"]
    CartIconContainer["Div<br/>Contenedor icono<br/>• position: relative<br/>• cursor: pointer"]
    
    CartDialog["Dialog<br/>Ancho: 400px<br/>Cabecera: 'Carrito de Compras'"]
    CartContent["VerticalLayout cartContent<br/>Ancho máx: 400px"]
    
    ItemsList["Lista ítems"]
    CartItemDiv["Div por ítem<br/>• Nombre producto<br/>• Precio<br/>• Controles cantidad<br/>• Botón eliminar"]
    
    TotalSection["Sección Total<br/>• Separador<br/>• Visualización precio total"]
    
    ButtonSection["Sección Botones<br/>• Botón Ver Carrito<br/>• Botón Comprar"]
    
    ShoppingCartComponent --> CartIconContainer
    CartIconContainer --> CartIcon
    CartIconContainer --> CartBadge
    
    ShoppingCartComponent --> CartDialog
    CartDialog --> CartContent
    CartContent --> ItemsList
    ItemsList --> CartItemDiv
    CartContent --> TotalSection
    CartContent --> ButtonSection
    
    CartIconContainer -.->|"listener clic"| UpdateDisplay["updateCartDisplay()"]
    UpdateDisplay -.-> CartService

```

### Interfaz del Diálogo del Carrito

El diálogo del carrito se abre cuando el usuario hace clic en el icono del carrito [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:85-88]() y muestra:

1. **Estado Vacío**: Muestra el mensaje "Tu carrito está vacío" [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:114-117]().
2. **Lista de Ítems**: Cada ítem muestra [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:195-271]():
* Nombre del producto y precio.
* Controles de cantidad (-, conteo, +).
* Botón eliminar (icono de basura).


3. **Sección Resumen**:
* Cálculo de precio total desde `cartService.getCartTotal()` [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:146]().
* Botones "Ver Carrito" y "Comprar" [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:168-184]().



### Gestión de Cantidad

Los controles de cantidad se implementan con listeners de botón en línea [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:232-256]():

| Acción | Lógica | Llamada a Servicio |
| --- | --- | --- |
| Disminuir (-) | Si cantidad > 1: decrementar<br>

<br>Si cantidad = 1: eliminar ítem | `updateCartItemQuantity()` o `removeFromCart()` |
| Aumentar (+) | Incrementar cantidad en 1 | `updateCartItemQuantity()` |
| Eliminar (basura) | Eliminar ítem completamente | `removeFromCart()` |

Después de cada operación, se llama a `updateCartDisplay()` para refrescar el diálogo y el badge.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:1-283]()

---

## Vista de Checkout

La `CheckoutView` proporciona una interfaz completa de finalización de pedido con diseño de dos columnas: detalles del pedido a la izquierda y resumen del pedido con opciones de configuración a la derecha.

### Estructura de la Vista

```mermaid
graph TB
    CheckoutView["CheckoutView<br/>@Route('checkout')<br/>@PageTitle('Checkout | Foodie')<br/>extiende VerticalLayout"]
    
    MainContent["HorizontalLayout mainContent<br/>Diseño dos columnas<br/>Gap: 2rem"]
    
    LeftSection["VerticalLayout leftSection<br/>Flex-grow: 1"]
    H2Title["H2: 'Detalle de tu Pedido'"]
    CartGrid["Grid&lt;ProductList&gt; cartGrid<br/>Cols: Nombre, Cantidad, Precio, Subtotal, Eliminar"]
    
    RightSection["VerticalLayout rightSection<br/>Ancho: 400px<br/>Ancho-min: 350px"]
    SummarySection["Resumen Pedido<br/>• Conteo ítems<br/>• Subtotal<br/>• Envío: Gratis<br/>• Total (negrita, grande)"]
    
    DeliverySection["Opciones Entrega<br/>ComboBox deliveryTypeCombo<br/>• 'Recoger/Mesa'<br/>• 'A Domicilio'"]
    AddressSection["TextField addressField<br/>Visible si entrega = 'A Domicilio'"]
    
    NotesSection["TextArea notesField<br/>Altura: 80px<br/>Placeholder: 'Alergias, instrucciones...'"]
    
    PaymentSection["ComboBox&lt;PaymentMethod&gt;<br/>• CASH: 'Efectivo'<br/>• CARD: 'Tarjeta'<br/>• BIZUM: 'Bizum'<br/>• PAYPAL: 'PayPal'"]
    
    ButtonSection["Layout botones<br/>• 'Volver al Menú' (terciario)<br/>• 'Completar Pedido' (primario éxito)"]
    
    CheckoutView --> MainContent
    MainContent --> LeftSection
    MainContent --> RightSection
    
    LeftSection --> H2Title
    LeftSection --> CartGrid
    
    RightSection --> SummarySection
    RightSection --> DeliverySection
    RightSection --> AddressSection
    RightSection --> NotesSection
    RightSection --> PaymentSection
    RightSection --> ButtonSection
    
    CartGrid -.->|"Clic botón Eliminar"| RemoveFromCart["cartService.removeFromCart()"]
    RemoveFromCart -.-> RefreshCart["refreshCart()"]
    
    ButtonSection -.->|"Clic 'Completar Pedido'"| CompleteOrder["completeOrder()"]

```

### Sección Izquierda: Detalles del Pedido

La sección izquierda muestra los contenidos del carrito en un `Grid<ProductList>` [src/main/java/com/foodie/application/ui/views/CheckoutView.java:107-144]():

**Columnas de la Grilla:**

1. **Producto**: Nombre del producto, ancho automático, flex-grow 2.
2. **Cantidad**: Cantidad, alineada al centro.
3. **Precio Unitario**: Precio por ítem, formateado como "%.2f €", alineado a la derecha.
4. **Subtotal**: Precio × cantidad, alineado a la derecha.
5. **Acción**: Botón eliminar con icono de basura.

Cada fila tiene un botón de eliminar que llama [src/main/java/com/foodie/application/ui/views/CheckoutView.java:129-137]():

```
cartService.removeFromCart(item.getProductId());
refreshCart();

```

### Sección Derecha: Configuración del Pedido

La sección derecha [src/main/java/com/foodie/application/ui/views/CheckoutView.java:152-309]() contiene:

**Visualización Resumen Pedido:**

* Conteo de ítems: Suma de todas las cantidades.
* Subtotal: Valor total del carrito.
* Envío: "Gratis" (siempre gratuito).
* Total: Resaltado en texto grande y negrita.

**Selección Tipo de Entrega:**
Un `ComboBox<String>` con dos opciones [src/main/java/com/foodie/application/ui/views/CheckoutView.java:224-233]():

* "Recoger/Mesa" (pickup/en local).
* "A Domicilio" (entrega).

La visibilidad del campo de dirección es controlada por esta selección vía listener de cambio de valor.

**Campo Dirección Condicional:**
El `TextField addressField` [src/main/java/com/foodie/application/ui/views/CheckoutView.java:236-244]() es visible solo cuando se selecciona "A Domicilio". La visibilidad se alterna por el listener del combo box de tipo de entrega [src/main/java/com/foodie/application/ui/views/CheckoutView.java:228-232]().

**Selección Método de Pago:**
Un `ComboBox<PaymentMethod>` con valores enum mapeados a etiquetas en español [src/main/java/com/foodie/application/ui/views/CheckoutView.java:260-272]():

| Valor Enum | Etiqueta Visualización |
| --- | --- |
| `CASH` | Efectivo |
| `CARD` | Tarjeta |
| `BIZUM` | Bizum |
| `PAYPAL` | PayPal |

**Fuentes:** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:1-457]()

---

## Flujo de Finalización de Pedido

El proceso de finalización de pedido valida todos los campos requeridos, crea el pedido vía `OrderService` y maneja la navegación post-pedido.

### Secuencia de Validación y Envío

```mermaid
flowchart TD
    Start["Usuario hace clic<br/>'Completar Pedido'"]
    
    Start --> ValidateDelivery{"deliveryTypeCombo<br/>isEmpty()?"}
    ValidateDelivery -->|Sí| ShowDeliveryError["Notificación:<br/>'Selecciona tipo de entrega'<br/>LUMO_WARNING"]
    ShowDeliveryError --> End1[Fin]
    
    ValidateDelivery -->|No| CheckDeliveryType{"deliveryType ==<br/>'A Domicilio'?"}
    CheckDeliveryType -->|Sí| ValidateAddress{"addressField<br/>isEmpty()?"}
    CheckDeliveryType -->|No| ValidatePayment
    
    ValidateAddress -->|Sí| ShowAddressError["Notificación:<br/>'Ingresa dirección'<br/>LUMO_WARNING"]
    ShowAddressError --> End2[Fin]
    
    ValidateAddress -->|No| ValidatePayment{"paymentMethodCombo<br/>isEmpty()?"}
    ValidatePayment -->|Sí| ShowPaymentError["Notificación:<br/>'Selecciona método de pago'<br/>LUMO_WARNING"]
    ShowPaymentError --> End3[Fin]
    
    ValidatePayment -->|No| CheckCart{"cart == null ||<br/>cart.isEmpty()?"}
    CheckCart -->|Sí| ShowCartError["Notificación:<br/>'Carrito vacío'<br/>LUMO_WARNING"]
    ShowCartError --> End4[Fin]
    
    CheckCart -->|No| CalculateTotal["Calcular totalAmount<br/>= Σ(precio × cantidad)"]
    CalculateTotal --> ShowConfirmDialog["ConfirmDialog<br/>Cabecera: 'Confirmar Pedido'<br/>Texto: monto y dirección"]
    
    ShowConfirmDialog --> UserResponse{¿Usuario hace clic?}
    UserResponse -->|Cancelar| End5[Fin]
    UserResponse -->|Confirmar| GetUser["userService.getCurrentUser()"]
    
    GetUser --> CheckUser{"currentUser<br/>== null?"}
    CheckUser -->|Sí| ShowLoginError["Notificación:<br/>'Debes iniciar sesión'<br/>LUMO_ERROR"]
    ShowLoginError --> NavigateLogin["Navegar a 'login'"]
    NavigateLogin --> End6[Fin]
    
    CheckUser -->|No| CreateOrder["orderService.addOrder(<br/>  userId,<br/>  cartItems como ProductListDto,<br/>  paymentMethod,<br/>  address,<br/>  notes<br/>)"]
    
    CreateOrder --> GetOrderId["Recibir orderId"]
    GetOrderId --> ClearCart["cartService.clearCart()"]
    ClearCart --> ShowSuccess["Notificación:<br/>'Pedido completado #' + orderId<br/>LUMO_SUCCESS<br/>5000ms, posición MIDDLE"]
    ShowSuccess --> NavigateOrders["Navegar a 'myorders'"]
    NavigateOrders --> End7[Fin]
    
    CreateOrder -.->|Excepción| ShowError["Notificación:<br/>'Error: ' + ex.getMessage()<br/>LUMO_ERROR"]
    ShowError --> End8[Fin]

```

### Implementación de Creación de Pedido

El método `completeOrder()` [src/main/java/com/foodie/application/ui/views/CheckoutView.java:364-456]() ejecuta los siguientes pasos:

**Paso 1: Validación de Campos** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:366-390]()

* Valida que el tipo de entrega esté seleccionado.
* Si el tipo de entrega es "A Domicilio", valida campo dirección.
* Valida que el método de pago esté seleccionado.
* Valida que el carrito no esté vacío.

**Paso 2: Diálogo de Confirmación** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:392-407]()

```
ConfirmDialog dialog = new ConfirmDialog();
dialog.setHeader("Confirmar Pedido");
dialog.setText(String.format("¿Confirmas tu pedido por %.2f €?\n\nEntrega: %s", 
    totalAmount, addressField.getValue()));

```

**Paso 3: Verificación de Autenticación de Usuario** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:411-417]()

```
var currentUser = userService.getCurrentUser();
if (currentUser == null) {
    // Mostrar error y redirigir a login
}

```

**Paso 4: Creación de Pedido** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:420-433]()

```
Integer orderId = orderService.addOrder(
    currentUser.getId(),
    cart.stream()
        .map(item -> new ProductListDto(
            item.getProductId(),
            item.getProductName(),
            item.getPrice(),
            item.getQuantity()
        ))
        .toList(),
    paymentMethodCombo.getValue().toString(),
    addressField.getValue(),
    notesField.getValue()
);

```

Los ítems del carrito se convierten a objetos `ProductListDto` antes de pasarse a `OrderService.addOrder()`.

**Paso 5: Acciones Post-Pedido** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:436-447]()

1. Limpiar carrito: `cartService.clearCart()`.
2. Mostrar notificación de éxito con ID de pedido.
3. Navegar a vista "myorders".

**Manejo de Errores:**
Todas las operaciones están envueltas en try-catch [src/main/java/com/foodie/application/ui/views/CheckoutView.java:449-452](). Cualquier excepción muestra una notificación de error con el mensaje de la excepción.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:364-456]()

---

## Puntos de Integración

El sistema de compras y checkout se integra con múltiples servicios y componentes a través de la aplicación.

### Dependencias de Servicio

```mermaid
graph LR
    CheckoutView["CheckoutView"]
    ShoppingCartComponent["ShoppingCartComponent"]
    MenuView["MenuView<br/>(Navegación productos)"]
    
    CartService["CartService<br/>@Service"]
    OrderService["OrderService<br/>@Service"]
    UserService["UserService<br/>@Service"]
    
    VaadinSession["VaadinSession<br/>Almacenamiento sesión"]
    OrderRepository["OrderRepository<br/>Spring Data JPA"]
    
    MenuView -->|"addToCart()"| CartService
    ShoppingCartComponent -->|"getCartItems()<br/>getCartTotal()<br/>removeFromCart()<br/>updateCartItemQuantity()"| CartService
    CheckoutView -->|"getCart()<br/>clearCart()"| CartService
    
    CartService <-->|"getAttribute()<br/>setAttribute()"| VaadinSession
    
    CheckoutView -->|"addOrder()"| OrderService
    CheckoutView -->|"getCurrentUser()"| UserService
    
    OrderService -->|"save()"| OrderRepository

```

**Uso de CartService:**

* **MenuView**: Llama a `addToCart()` cuando el usuario añade producto.
* **ShoppingCartComponent**: Llama a `getCartItems()`, `getCartTotal()`, `removeFromCart()`, `updateCartItemQuantity()` para gestión del carrito.
* **CheckoutView**: Llama a `getCart()` para mostrar ítems, `clearCart()` después de completar pedido.

**Integración OrderService:**

* Llamado solo desde `CheckoutView.completeOrder()` [src/main/java/com/foodie/application/ui/views/CheckoutView.java:420-433]().
* Recibe ítems del carrito como `List<ProductListDto>`.
* Retorna `orderId` para visualización de confirmación.
* Crea entidad `Order` y entidad `Payment`.

**Integración UserService:**

* Llamado para obtener `getCurrentUser()` [src/main/java/com/foodie/application/ui/views/CheckoutView.java:411]().
* El ID de usuario es requerido para creación de pedido.
* Si no hay usuario autenticado, redirige a login.

### Flujo de Navegación

| Vista Origen | Disparador | Destino | Referencia de Código |
| --- | --- | --- | --- |
| MenuView | Clic icono carrito | Diálogo ShoppingCartComponent | [ShoppingCartComponent:85-88]() |
| ShoppingCartComponent | Clic "Comprar" | CheckoutView | [ShoppingCartComponent:176-180]() |
| CheckoutView | Clic "Volver al Menú" | MenuView (ruta foodmenu) | [CheckoutView:280-282]() |
| CheckoutView | Carrito vacío al cargar | MenuView (forward) | [CheckoutView:317]() |
| CheckoutView | Éxito pedido | MyOrdersView (ruta myorders) | [CheckoutView:447]() |
| CheckoutView | Usuario no autenticado | Vista Login | [CheckoutView:415]() |

### Hook BeforeEnterObserver

La `CheckoutView` implementa `BeforeEnterObserver` [src/main/java/com/foodie/application/ui/views/CheckoutView.java:40]() para validar el estado del carrito antes de renderizar [src/main/java/com/foodie/application/ui/views/CheckoutView.java:312-324]():

```
@Override
public void beforeEnter(BeforeEnterEvent event) {
    List<ProductList> cart = cartService.getCart();
    
    // Si el carrito está vacío, redirigir a menú
    if (cart == null || cart.isEmpty()) {
        event.forwardTo(MenuView.class);
        Notification.show("Tu carrito está vacío")
                .addThemeVariants(NotificationVariant.LUMO_WARNING);
        return;
    }
    
    refreshCart();
}

```

Esto evita que los usuarios accedan a la página de checkout con un carrito vacío.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:1-457](), [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:1-283](), [src/main/java/com/foodie/application/service/CartService.java:1-181]()