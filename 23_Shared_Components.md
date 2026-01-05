# Componentes Compartidos

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/service/CartService.java](src/main/java/com/foodie/application/service/CartService.java)
* [src/main/java/com/foodie/application/ui/MainLayout.java](src/main/java/com/foodie/application/ui/MainLayout.java)
* [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java](src/main/java/com/foodie/application/ui/components/CashClosingComponent.java)
* [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java](src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java)
* [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java](src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java)
* [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java](src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java)
* [src/main/java/com/foodie/application/ui/views/CheckoutView.java](src/main/java/com/foodie/application/ui/views/CheckoutView.java)
* [src/main/java/com/foodie/application/ui/views/MyOrdersView.java](src/main/java/com/foodie/application/ui/views/MyOrdersView.java)
* [src/main/java/com/foodie/application/ui/views/ProfileView.java](src/main/java/com/foodie/application/ui/views/ProfileView.java)

</details>

## Propósito y Alcance

Este documento describe los componentes de UI reutilizables que son compartidos a través de múltiples vistas en la aplicación Foodie. Estos componentes proporcionan funcionalidad consistente para navegación, gestión del carrito de compras, procesamiento de pagos y generación de facturas. Todos los componentes compartidos están construidos usando el framework Vaadin Flow y siguen un patrón arquitectónico consistente de extender clases base de Vaadin (`AppLayout`, `Div`, `Dialog`) y aceptar dependencias de servicio vía inyección por constructor.

Para información sobre vistas públicas orientadas al cliente, ver [Compra y Checkout](%235.1.2). Para componentes específicos de administración, ver [UI de Gestión de Productos y Menús](%235.2.3).

---

## Visión General de Componentes

La aplicación Foodie implementa cuatro componentes compartidos primarios:

| Componente | Tipo | Responsabilidad Principal | Dependencias Clave |
| --- | --- | --- | --- |
| `MainLayout` | `AppLayout` | Navegación de aplicación, cabecera, menú de contexto de usuario | `CartService`, `UserService`, `ShoppingCartComponent` |
| `ShoppingCartComponent` | `Div` | Badge de icono de carrito, diálogo de visualización de ítems de carrito | `CartService` |
| `PaymentGatewayComponent` | `Dialog` | Selección de método de pago, procesamiento de pago | `OrderService` |
| `InvoiceDialogComponent` | Clase de Utilidad | Visualización e impresión de factura/ticket | Ninguna (métodos estáticos) |

**Fuentes:** [src/main/java/com/foodie/application/ui/MainLayout.java:1-141](), [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:1-283](), [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:1-325](), [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:1-324]()

---

## MainLayout - Framework de Navegación de la Aplicación

### Arquitectura

`MainLayout` extiende `AppLayout` de Vaadin y sirve como el contenedor de navegación primario para todas las vistas enrutadas en la aplicación. Las vistas declaran su asociación de layout usando la anotación `@Route(layout = MainLayout.class)`. El componente crea una cabecera persistente que permanece visible a través de todas las páginas y gestiona la visualización del estado de autenticación del usuario.

```mermaid
graph TB
    subgraph "Estructura MainLayout"
        MainLayout["MainLayout<br/>(AppLayout)"]
        Header["Cabecera<br/>(HorizontalLayout)"]
        Title["Título/Logo<br/>(RouterLink → MainView)"]
        CartComp["ShoppingCartComponent"]
        UserArea["Área de Usuario"]
        Avatar["Avatar + ContextMenu<br/>(autenticado)"]
        LoginBtn["Botón Login<br/>(no autenticado)"]
    end
    
    subgraph "Servicios"
        CartService["CartService"]
        UserService["UserService"]
    end
    
    subgraph "Vistas Usando Layout"
        MenuView["MenuView"]
        CheckoutView["CheckoutView"]
        MyOrdersView["MyOrdersView"]
        ProfileView["ProfileView"]
    end
    
    MainLayout -->|"crea"| Header
    Header -->|"contiene"| Title
    Header -->|"contiene"| CartComp
    Header -->|"contiene"| UserArea
    UserArea -->|"si autenticado"| Avatar
    UserArea -->|"si no autenticado"| LoginBtn
    
    MainLayout -->|"depende de"| CartService
    MainLayout -->|"depende de"| UserService
    CartComp -->|"usa"| CartService
    
    MenuView -.->|"@Route(layout=)"| MainLayout
    CheckoutView -.->|"@Route(layout=)"| MainLayout
    MyOrdersView -.->|"@Route(layout=)"| MainLayout
    ProfileView -.->|"@Route(layout=)"| MainLayout

```

**Fuentes:** [src/main/java/com/foodie/application/ui/MainLayout.java:24-141]()

### Constructor e Inicialización

El constructor de `MainLayout` acepta `CartService` y `UserService` como dependencias y realiza la siguiente secuencia de inicialización:

1. Almacena referencias de servicio [src/main/java/com/foodie/application/ui/MainLayout.java:30-32]().
2. Aplica padding horizontal al contenedor del layout [src/main/java/com/foodie/application/ui/MainLayout.java:35-37]().
3. Invoca `createHeader()` para construir la cabecera de navegación [src/main/java/com/foodie/application/ui/MainLayout.java:40]().

### Construcción de la Cabecera

El método `createHeader()` construye una barra de navegación responsiva con los siguientes elementos:

#### Título y Branding

Crea un `RouterLink` clicable envolviendo "Foodie 🍔" que navega a `MainView.class`. El enlace usa estilo CSS para remover el subrayado por defecto y heredar el color [src/main/java/com/foodie/application/ui/MainLayout.java:46-56]().

#### Integración del Carrito de Compras

Instancia `ShoppingCartComponent` con la dependencia `CartService` y lo añade a la sección final de la cabecera [src/main/java/com/foodie/application/ui/MainLayout.java:58-73]().

#### Visualización del Contexto de Usuario

La cabecera verifica el estado de autenticación llamando a `userService.getCurrentUser()` [src/main/java/com/foodie/application/ui/MainLayout.java:76](). Basado en el resultado:

**Ruta de Usuario Autenticado:**

* Crea un componente `Avatar` con el nombre de usuario [src/main/java/com/foodie/application/ui/MainLayout.java:79-81]().
* Adjunta un `ContextMenu` con comportamiento de clic para abrir [src/main/java/com/foodie/application/ui/MainLayout.java:83-84]().
* Añade ítems de menú:
* Navegación a Perfil (👤 username) [src/main/java/com/foodie/application/ui/MainLayout.java:87-90]().
* Navegación a Mis Pedidos (📦 Mis Pedidos) [src/main/java/com/foodie/application/ui/MainLayout.java:92-94]().
* Navegación a Panel de Administración (⚙️ Panel de Administración) - solo visible si el rol de usuario es "admin" [src/main/java/com/foodie/application/ui/MainLayout.java:97-101]().
* Acción de Cerrar Sesión (🚪 Cerrar Sesión) - dispara `SecurityContextLogoutHandler` y cierra la sesión [src/main/java/com/foodie/application/ui/MainLayout.java:107-114]().



**Ruta de Usuario No Autenticado:**

* Crea un botón "Iniciar Sesión" que navega a la vista de login [src/main/java/com/foodie/application/ui/MainLayout.java:119-125]().

**Fuentes:** [src/main/java/com/foodie/application/ui/MainLayout.java:43-129]()

### API de Refresco de Carrito

`MainLayout` expone un método público `refreshCart()` que las vistas hijas pueden invocar para actualizar la visualización del carrito de compras después de modificar los contenidos del carrito:

```java
public void refreshCart() {
    if (shoppingCart != null) {
        shoppingCart.refresh();
    }
}

```

Este método delega a `ShoppingCartComponent.refresh()` para actualizar el conteo del badge y los contenidos del diálogo [src/main/java/com/foodie/application/ui/MainLayout.java:135-139]().

**Fuentes:** [src/main/java/com/foodie/application/ui/MainLayout.java:131-140]()

---

## ShoppingCartComponent - Visualización de Carrito Basada en Sesión

### Arquitectura y Almacenamiento de Sesión

`ShoppingCartComponent` extiende `Div` y proporciona una representación visual del carrito de compras usando un icono con badge superpuesto que abre un diálogo al hacer clic. El componente recupera datos del carrito desde `CartService`, el cual almacena ítems en `VaadinSession` usando la clave `"foodie_shopping_cart"` [src/main/java/com/foodie/application/service/CartService.java:24]().

```mermaid
graph TB
    subgraph "Ciclo de Vida ShoppingCartComponent"
        Constructor["Constructor<br/>(CartService)"]
        CreateIcon["Crear Icono Carrito<br/>+ Superposición Badge"]
        CreateDialog["Crear Diálogo Carrito<br/>(inicialmente oculto)"]
        UpdateBadge["updateBadge()<br/>Establecer conteo badge"]
    end
    
    subgraph "Interacción Usuario"
        Click["Usuario Clickea Icono"]
        UpdateDisplay["updateCartDisplay()"]
        ShowDialog["Dialog.open()"]
    end
    
    subgraph "Operaciones Carrito"
        AddQty["Incrementar Cantidad<br/>(botón +)"]
        RemoveQty["Decrementar Cantidad<br/>(botón -)"]
        RemoveItem["Remover Ítem<br/>(icono basura)"]
        UpdateService["CartService<br/>métodos actualización"]
        Refresh["refresh()<br/>actualizar UI"]
    end
    
    subgraph "VaadinSession"
        Session["VaadinSession"]
        CartData["Ítems Carrito<br/>(List&lt;ProductList&gt;)"]
    end
    
    Constructor --> CreateIcon
    Constructor --> CreateDialog
    Constructor --> UpdateBadge
    
    Click --> UpdateDisplay
    UpdateDisplay --> ShowDialog
    UpdateDisplay --> UpdateBadge
    
    AddQty --> UpdateService
    RemoveQty --> UpdateService
    RemoveItem --> UpdateService
    UpdateService --> Session
    Session --> CartData
    UpdateService --> Refresh
    Refresh --> UpdateDisplay
    
    UpdateBadge -.->|"getCartItemCount()"| UpdateService
    UpdateDisplay -.->|"getCartItems()"| UpdateService

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:26-94](), [src/main/java/com/foodie/application/service/CartService.java:22-180]()

### Constructor e Inicialización de UI

El constructor realiza los siguientes pasos de inicialización [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:38-94]():

1. **Creación de Icono de Carrito:** Crea un icono `VaadinIcon.CART` con estilo de cursor pointer [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:42-43]().
2. **Creación de Badge:** Crea un elemento `Span` estilizado como un badge circular con:
* Posicionamiento absoluto (top: -8px, right: -8px).
* Color de fondo de error (rojo).
* Color de texto de contraste primario (blanco).
* Fuente negrita, tamaño 12px.
* Ancho mínimo 24px, 50% border-radius para forma circular.
[src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:46-61]()


3. **Ensamblaje del Contenedor:** Envuelve el icono y el badge en un `Div` con posicionamiento relativo para permitir la superposición del badge [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:64-68]().
4. **Construcción del Diálogo:** Crea un `Dialog` con:
* Título de cabecera: "Carrito de Compras".
* Ancho: 400px.
* Contenedor de contenido VerticalLayout.
* Botón cerrar en el pie.
[src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:71-82]()


5. **Manejador de Clic:** Adjunta un listener de clic al icono que llama a `updateCartDisplay()` y `dialog.open()` [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:85-88]().
6. **Actualización Inicial de Badge:** Llama a `updateBadge()` para mostrar el conteo actual de ítems del carrito [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:93]().

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:38-94]()

### Lógica de Actualización de Badge

El método `updateBadge()` recupera el conteo total de ítems de `CartService.getCartItemCount()` y actualiza la visibilidad del badge. El badge es solo visible cuando el conteo > 0 [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:99-103]().

### Renderizado de Visualización del Carrito

El método `updateCartDisplay()` reconstruye el contenido del diálogo cada vez que es invocado [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:108-187]():

**Estado de Carrito Vacío:**
Si `cartService.getCartItems()` retorna una lista vacía, muestra un mensaje de color secundario "Tu carrito está vacío" [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:114-117]().

**Estado de Carrito Poblado:**

1. Muestra el título "Carrito de Compras" [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:120-122]().
2. Itera sobre los ítems del carrito, llamando a `createCartItemDiv()` para cada uno [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:129-132]().
3. Añade un separador visual (1px altura, fondo contraste-20pct) [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:137-142]().
4. Muestra el precio total desde `cartService.getCartTotal()` formateado como "€XX.XX" en color de éxito [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:146-159]().
5. Añade botones de acción:
* "Ver Carrito" (variante primaria, 48% ancho) - actualmente sin navegación.
* "Comprar" (variante éxito, 48% ancho) - navega a "checkout".
[src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:162-185]()



**Fuentes:** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:108-187]()

### Renderizado de Ítem de Carrito

El método `createCartItemDiv()` crea una tarjeta visual para cada ítem `ProductList` con tres secciones [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:195-271]():

**Sección de Información del Ítem:**

* Nombre del producto (font-weight: 500).
* Precio formateado como "€XX.XX" en color secundario, fuente 13px.
[src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:210-223]()

**Sección de Controles de Cantidad:**

* Botón Disminuir ("-") - decrementa cantidad o remueve ítem si cantidad = 1 [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:232-244]().
* Span Cantidad (centrado, ancho mínimo 24px) [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:246-247]().
* Botón Aumentar ("+") - incrementa cantidad [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:249-256]().

Todas las modificaciones de cantidad invocan `cartService.updateCartItemQuantity()` seguido de `updateCartDisplay()` para refrescar la UI.

**Botón Eliminar:**

* Botón icono basura (variante error).
* Etiqueta Aria "Eliminar del carrito".
* Llama a `cartService.removeFromCart()` y `updateCartDisplay()`.
[src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:261-267]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:195-271]()

### API de Refresco Externo

El método público `refresh()` permite a componentes externos (como `MainLayout`) disparar actualizaciones de la UI del carrito. Llama a `updateBadge()` y condicionalmente a `updateCartDisplay()` si el diálogo está actualmente abierto [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:276-281]().

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:273-282]()

---

## PaymentGatewayComponent - Diálogo de Procesamiento de Pago

### Arquitectura y Patrón de Diseño

`PaymentGatewayComponent` extiende `Dialog` e implementa una interfaz de pago modal para procesar pedidos pendientes. El componente sigue un patrón de callback, aceptando un `OrderDto`, `OrderService`, y un callback `Runnable` que se ejecuta tras un pago exitoso [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:25-41]().

```mermaid
sequenceDiagram
    participant View as MyOrdersView
    participant Gateway as PaymentGatewayComponent
    participant OrderService as OrderService
    participant UI as Vaadin UI
    
    View->>Gateway: new PaymentGatewayComponent(order, service, callback)
    Gateway->>Gateway: setupDialog()
    Gateway->>Gateway: buildContent()
    View->>Gateway: open()
    
    Note over Gateway: Usuario selecciona método de pago
    
    Gateway->>Gateway: processPayment()
    Gateway->>Gateway: Deshabilitar payButton
    Gateway->>UI: ui.access(() -> {})
    Note over Gateway: Thread.sleep(1500)
    Gateway->>OrderService: updateOrder(id, CONFIRMED)
    OrderService-->>Gateway: éxito
    Gateway->>Gateway: Mostrar notificación éxito
    Gateway->>View: onPaymentSuccess.run()
    Gateway->>Gateway: close()

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:20-288]()

### Constructor y Configuración

El constructor acepta tres parámetros:

* `OrderDto order` - el pedido para procesar pago.
* `OrderService orderService` - servicio para actualizar estado del pedido.
* `Runnable onPaymentSuccess` - callback ejecutado tras pago exitoso.

Llama a `setupDialog()` para configurar propiedades del diálogo y `buildContent()` para construir la UI [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:34-41]().

El método `setupDialog()` configura:

* Título de cabecera: "Pasarela de Pago".
* Ancho: 500px, máx-ancho: 90vw.
* Modal: true.
* Cerrar al Esc: true.
[src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:43-49]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:34-49]()

### Estructura de Contenido

El método `buildContent()` construye cinco secciones principales separadas por reglas horizontales [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:51-79]():

1. Tarjeta Resumen de Pedido.
2. Sección Métodos de Pago.
3. Información de Seguridad.
4. Botones de Acción.

#### Tarjeta Resumen de Pedido

El método `createOrderSummary()` construye una tarjeta estilizada mostrando [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:81-129]():

* ID de Pedido formateado como "Pedido #XX".
* Conteo de ítems (número de productos distintos).
* Monto total de pago desde `order.getPayment().getPaymentAmount()` formateado como "XX.XX €".

La tarjeta usa clases de utilidad Lumo para fondo, padding, border-radius y estilizado de box-shadow [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:83-88]().

#### Sección Métodos de Pago

El método `createPaymentMethodsSection()` crea un `RadioButtonGroup` con cuatro opciones de pago [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:131-160]():

* "credit_card".
* "debit_card".
* "paypal".
* "bank_transfer".

Selección por defecto: "credit_card" [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:148]().

Cada método de pago se renderiza como una tarjeta clicable vía `createPaymentMethodCard()`, que muestra:

* Icono de método de pago (desde `getPaymentMethodIcon()`).
* Nombre del método (desde `getPaymentMethodLabel()`).
* Descripción del método (desde `getPaymentMethodDescription()`).

La tarjeta tiene un listener de clic que actualiza `paymentMethodGroup.setValue()` [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:194-197]().

**Fuentes:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:131-204]()

#### Mapeo de Etiquetas de Método de Pago

El componente proporciona métodos de traducción para cadenas de método de pago:

**Mapeo de Icono** (`getPaymentMethodIcon()`):
| Método | Icono |
|--------|------|
| credit_card | VaadinIcon.CREDIT_CARD |
| debit_card | VaadinIcon.CREDIT_CARD |
| paypal | VaadinIcon.WALLET (color azul) |
| bank_transfer | VaadinIcon.BUILDING |

[src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:290-302]()

**Mapeo de Etiqueta** (`getPaymentMethodLabel()`):
| Método | Etiqueta |
|--------|-------|
| credit_card | Tarjeta de Crédito |
| debit_card | Tarjeta de Débito |
| paypal | PayPal |
| bank_transfer | Transferencia Bancaria |

[src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:304-312]()

**Mapeo de Descripción** (`getPaymentMethodDescription()`):
| Método | Descripción |
|--------|-------------|
| credit_card | Visa, Mastercard, American Express |
| debit_card | Tarjetas de débito internacionales |
| paypal | Pago seguro con tu cuenta PayPal |
| bank_transfer | Transferencia bancaria directa |

[src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:314-322]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:290-322]()

#### Visualización de Información de Seguridad

El método `createSecurityInfo()` muestra un icono de candado (color verde #4CAF50) con el texto "Tu pago es seguro y está encriptado con SSL" [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:206-225]().

#### Botones de Acción

El método `createActionButtons()` crea dos botones:

* "Cancelar" (variante terciaria) - cierra el diálogo [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:233-235]().
* "Realizar Pago" (variante éxito primaria, ancho 150px) - llama a `processPayment()` [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:237-240]().

**Fuentes:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:227-244]()

### Lógica de Procesamiento de Pago

El método `processPayment()` implementa la siguiente secuencia [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:246-288]():

1. **Validación:** Verifica si se ha seleccionado un método de pago; muestra notificación de advertencia si no [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:249-253]().
2. **Deshabilitación de Botón:** Deshabilita `payButton` para prevenir envíos de doble clic [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:256]().
3. **Procesamiento Asíncrono:** Usa `ui.access()` para ejecutar lógica de pago:
* Simula retraso de llamada API con `Thread.sleep(1500)` [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:262]().
* Actualiza estado del pedido a `OrderStatus.CONFIRMED` (no COMPLETED) vía `orderService.updateOrder()` [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:265]().
* Muestra notificación de éxito [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:267-272]().
* Ejecuta callback si se proporciona [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:275-277]().
* Cierra diálogo [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:280]().


4. **Manejo de Errores:** Captura `InterruptedException`, rehabilita botón y muestra notificación de error [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:281-286]().

**Fuentes:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:246-288]()

---

## InvoiceDialogComponent - Visualización e Impresión de Factura

### Patrón de Utilidad Estática

`InvoiceDialogComponent` está implementado como una clase de utilidad estática sin estado de instancia. Proporciona un único método público `showInvoice(OrderDto order)` que crea y muestra un diálogo modal conteniendo datos de factura formateados [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:24-243]().

### Estructura del Diálogo de Factura

El método `showInvoice()` construye un diálogo con las siguientes secciones [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:24-243]():

**Configuración de Cabecera:**

* Título: "Ticket/Factura #XX" donde XX es ID del pedido.
* Ancho: 600px, alto-máx: 90vh.
[src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:25-28]()

**Estructura de Contenido:**
Todo el contenido usa familia de fuente monoespaciada para lograr apariencia tipo ticket [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:33]().

1. **Cabecera Restaurante:**
* Título: "🍔 FOODIE" (H2, centrado).
* Subtítulo: "Restaurant & Food Service".
* Línea separadora punteada.
[src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:36-49]()


2. **Detalles Factura:**
* Número de ticket.
* Fecha desde `order.getDate()`.
* Nombre cliente desde `order.getUsername()`.
* Separador punteado.
[src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:52-70]()


3. **Tabla de Ítems:**
* Fila cabecera: Descripción (50%), Cant. (15%), P.Unit (17%), Total (18%).
* Línea separadora sólida.
* Filas de ítems con nombre producto, cantidad, precio unitario y subtotal.
* Línea separadora sólida después de ítems.
[src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:73-148]()


4. **Cálculos de Precio con Desglose de IVA:**
La factura calcula el IVA (Impuesto sobre el Valor Añadido) asumiendo que los precios incluyen 21% IVA:
* `totalWithIVA` = suma de todos los totales de ítems (precios ya incluyen IVA).
* `subtotal` = `totalWithIVA / 1.21` (precio sin IVA).
* `iva` = `totalWithIVA - subtotal` (monto IVA).


Muestra tres filas:
* Subtotal (sin IVA).
* IVA (21%).
* TOTAL (con IVA) - en negrita.
[src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:150-198]()


5. **Pie:**
* "¡Gracias por su compra!".
* "Vuelva pronto".
[src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:208-221]()


6. **Botones de Acción:**
* "Imprimir" (variante primaria) - llama funcionalidad de impresión.
* "Cerrar" - cierra diálogo.
[src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:224-239]()



**Fuentes:** [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:24-243]()

### Funcionalidad de Impresión

La característica de impresión se implementa vía dos métodos auxiliares:

#### Generación HTML

El método `generatePrintContent()` crea un documento HTML completo con CSS en línea para impresión [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:245-305]():

**Estilizado CSS:**

* Body: fuente monoespaciada, ancho 300px, márgenes centrados, padding 10px.
* H2: centrado, márgenes mínimos.
* Separadores: borde superior punteado.
* Ítems: bordes superior/inferior sólidos.
* Filas: layout flexbox con space-between.
* Sección Total: negrita, tamaño fuente 14px.

**Generación de Contenido:**
Refleja la estructura del diálogo pero formateada para salida de impresión:

* Cabecera restaurante.
* Detalles factura (ticket #, fecha, cliente).
* Lista ítems con nombres producto y totales calculados.
* Desglose IVA (subtotal, IVA 21%, total).
* Mensaje pie.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:245-305]()

#### Ejecución de Impresión JavaScript

El método `printTicket()` usa `UI.getCurrent().getPage().executeJs()` de Vaadin para ejecutar JavaScript que:

1. Abre una nueva ventana de navegador con `window.open('', '_blank')`.
2. Escribe el contenido HTML a la ventana.
3. Cierra el stream del documento.
4. Dispara el diálogo de impresión del navegador con `win.print()`.
5. Cierra la ventana emergente después de imprimir.

[src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:307-321]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:307-321]()

---

## Patrones de Integración de Componentes

### Integración Vista-Componente

El diagrama abajo ilustra cómo los componentes compartidos son instanciados y usados a través de diferentes vistas en la aplicación:

```mermaid
graph TB
    subgraph "Vistas"
        MainView["MainView"]
        MenuView["MenuView"]
        CheckoutView["CheckoutView"]
        MyOrdersView["MyOrdersView"]
        ProfileView["ProfileView"]
        AdminPanel["AdminPanelView"]
    end
    
    subgraph "Componentes Compartidos"
        MainLayout["MainLayout<br/>(todas las vistas)"]
        ShoppingCart["ShoppingCartComponent<br/>(en MainLayout)"]
        PaymentGateway["PaymentGatewayComponent<br/>(diálogo)"]
        Invoice["InvoiceDialogComponent<br/>(utilidad estática)"]
    end
    
    subgraph "Servicios"
        CartService["CartService"]
        UserService["UserService"]
        OrderService["OrderService"]
    end
    
    MainView -.->|"@Route(layout=)"| MainLayout
    MenuView -.->|"@Route(layout=)"| MainLayout
    CheckoutView -.->|"@Route(layout=)"| MainLayout
    MyOrdersView -.->|"@Route(layout=)"| MainLayout
    ProfileView -.->|"@Route(layout=)"| MainLayout
    AdminPanel -.->|"@Route(layout=)"| MainLayout
    
    MainLayout -->|"instancia"| ShoppingCart
    MainLayout -->|"depende de"| CartService
    MainLayout -->|"depende de"| UserService
    
    ShoppingCart -->|"depende de"| CartService
    
    MyOrdersView -->|"new PaymentGatewayComponent()"| PaymentGateway
    PaymentGateway -->|"depende de"| OrderService
    
    MyOrdersView -->|"showInvoice()"| Invoice
    
    CheckoutView -.->|"usa layout"| MainLayout

```

**Fuentes:** [src/main/java/com/foodie/application/ui/MainLayout.java:24-141](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:1-612](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:1-458]()

### Ciclo de Vida del Componente y Flujo de Datos

El siguiente diagrama muestra el ciclo de vida típico y flujo de datos para flujos de trabajo de pago y factura:

```mermaid
sequenceDiagram
    participant User
    participant MyOrdersView
    participant PaymentGateway
    participant OrderService
    participant InvoiceDialog
    
    User->>MyOrdersView: Clic "Pagar" en pedido pendiente
    MyOrdersView->>PaymentGateway: new PaymentGatewayComponent(orderDto, service, callback)
    PaymentGateway->>PaymentGateway: Crear UI diálogo
    PaymentGateway->>User: Mostrar opciones pago
    
    User->>PaymentGateway: Seleccionar método pago
    User->>PaymentGateway: Clic "Realizar Pago"
    PaymentGateway->>PaymentGateway: Deshabilitar botón
    PaymentGateway->>PaymentGateway: Thread.sleep(1500)
    PaymentGateway->>OrderService: updateOrder(id, CONFIRMED)
    OrderService-->>PaymentGateway: Pedido actualizado
    PaymentGateway->>PaymentGateway: Mostrar notificación éxito
    PaymentGateway->>MyOrdersView: callback.run()
    MyOrdersView->>MyOrdersView: loadOrders()
    PaymentGateway->>PaymentGateway: close()
    
    Note over User,MyOrdersView: Más tarde, tras completar pedido...
    
    User->>MyOrdersView: Clic "Ticket/Factura" en pedido completado
    MyOrdersView->>InvoiceDialog: showInvoice(orderDto)
    InvoiceDialog->>InvoiceDialog: Crear diálogo con contenido factura
    InvoiceDialog->>User: Mostrar factura
    
    User->>InvoiceDialog: Clic "Imprimir"
    InvoiceDialog->>InvoiceDialog: generatePrintContent()
    InvoiceDialog->>InvoiceDialog: printTicket() - ejecutar JS
    InvoiceDialog->>User: Abrir diálogo impresión

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:536-543](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:170-175](), [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:246-288](), [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:24-243]()

### Gestión de Estado de Carrito Basada en Sesión

El diagrama abajo ilustra cómo `ShoppingCartComponent` y `CartService` interactúan con `VaadinSession` para persistencia del carrito:

```mermaid
graph TB
    subgraph "Sesión Navegador"
        User["Navegador Usuario"]
    end
    
    subgraph "Servidor Vaadin"
        subgraph "VaadinSession"
            SessionAttr["Atributo Sesión<br/>foodie_shopping_cart"]
            CartList["List&lt;ProductList&gt;<br/>lista sincronizada"]
        end
        
        subgraph "Componentes"
            MainLayout["MainLayout"]
            ShoppingCart["ShoppingCartComponent"]
            MenuView["MenuView"]
        end
        
        subgraph "Capa de Servicio"
            CartService["CartService"]
        end
    end
    
    User -->|"HTTP/WebSocket"| MainLayout
    MainLayout -->|"instancia"| ShoppingCart
    MenuView -->|"addToCart()"| CartService
    ShoppingCart -->|"getCartItems()"| CartService
    ShoppingCart -->|"updateCartItemQuantity()"| CartService
    ShoppingCart -->|"removeFromCart()"| CartService
    
    CartService -->|"getCart()"| SessionAttr
    SessionAttr -->|"almacena"| CartList
    CartService -->|"addToCart() modifica"| CartList
    CartService -->|"removeFromCart() modifica"| CartList
    
    ShoppingCart -.->|"refresh() dispara"| ShoppingCart
    MainLayout -.->|"refreshCart() llama"| ShoppingCart

```

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:22-180](), [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:26-282]()

---

## Reusabilidad de Componentes y Puntos de Extensión

### Inyección de Dependencias por Constructor

Todos los componentes aceptan sus dependencias vía parámetros de constructor, siguiendo el patrón de inyección de dependencias de Spring:

* `MainLayout(CartService, UserService)` [src/main/java/com/foodie/application/ui/MainLayout.java:30]().
* `ShoppingCartComponent(CartService)` [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:38]().
* `PaymentGatewayComponent(OrderDto, OrderService, Runnable)` [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:34]().
* `InvoiceDialogComponent.showInvoice(OrderDto)` [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:24]().

Este diseño permite:

* Pruebas unitarias fáciles con servicios simulados (mock).
* Desacoplamiento de detalles de implementación de servicio.
* Visibilidad clara de dependencias.

**Fuentes:** [src/main/java/com/foodie/application/ui/MainLayout.java:30-32](), [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:38-39](), [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:34-37]()

### Uso de DTO para Transferencia de Datos

Tanto `PaymentGatewayComponent` como `InvoiceDialogComponent` aceptan `OrderDto` en lugar de la entidad `Order`. Este patrón:

* Previene excepciones de carga perezosa JPA en la capa de UI.
* Reduce el acoplamiento al modelo de dominio.
* Proporciona un contrato estable para componentes de UI.

El `OrderDto` contiene todos los campos necesarios para visualización:

* `id`, `username`, `date`, `status`.
* `items` (Lista de `ProductListDto`).
* `payment` (con amount, method, status).
* `deliveryAddress`, `notes`.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:27](), [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:24]()

### Patrón de Callback para Éxito de Pago

`PaymentGatewayComponent` acepta un callback `Runnable onPaymentSuccess` que se ejecuta tras procesamiento de pago exitoso. Esto permite a la vista llamante refrescar datos sin acoplar el componente a lógica de vista específica.

Uso ejemplo en `MyOrdersView`:

```java
PaymentGatewayComponent paymentGateway = new PaymentGatewayComponent(
    order,
    orderService,
    this::loadOrders  // Referencia a método como callback
);
paymentGateway.open();

```

[src/main/java/com/foodie/application/ui/views/MyOrdersView.java:537-542]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:29](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:536-543]()

---

## Estilizado e Integración de Temas

Todos los componentes compartidos usan clases de utilidad de tema Lumo de Vaadin para estilizado consistente:

**Clases de Color:**

* `LumoUtility.TextColor.PRIMARY`
* `LumoUtility.TextColor.SECONDARY`
* `LumoUtility.TextColor.SUCCESS`
* `LumoUtility.TextColor.ERROR`
* `LumoUtility.Background.BASE`
* `LumoUtility.Background.ERROR`

**Clases de Layout:**

* `LumoUtility.Padding.MEDIUM`
* `LumoUtility.Margin.Top.NONE`
* `LumoUtility.BorderRadius.MEDIUM`
* `LumoUtility.BoxShadow.SMALL`

**Clases de Tipografía:**

* `LumoUtility.FontSize.LARGE`
* `LumoUtility.FontWeight.BOLD`

Estas clases de utilidad aseguran consistencia visual a través de componentes y vistas mientras aprovechan el sistema de temas de Vaadin para personalización potencial.

**Fuentes:** [src/main/java/com/foodie/application/ui/MainLayout.java:50-53](), [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:48-51](), [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:83-88](), [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:37-38]()