# Servicio de Carrito

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/service/CartService.java](src/main/java/com/foodie/application/service/CartService.java)
* [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java](src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java)
* [src/main/java/com/foodie/application/ui/views/CheckoutView.java](src/main/java/com/foodie/application/ui/views/CheckoutView.java)

</details>

## Propósito y Alcance

El Servicio de Carrito (`CartService`) proporciona la gestión del carrito de compras basado en sesión para la aplicación Foodie. Este servicio almacena los datos del carrito en `VaadinSession` en lugar de persistirlos en la base de datos, permitiendo operaciones rápidas sin sobrecarga de base de datos. El servicio gestiona la adición, eliminación y modificación de productos en el carrito del usuario, calcula totales y administra el estado del carrito durante toda la sesión de compra.

Para la creación y persistencia de pedidos tras el checkout, consulta [[Servicio de Pedidos|8_Order_Service]]. Para los componentes de UI que muestran el contenido del carrito, consulta [[Compras y Checkout|16_Shopping_and_Checkout]].

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:1-181]()

---

## Arquitectura de Almacenamiento Basada en Sesión

`CartService` utiliza `VaadinSession` como mecanismo de almacenamiento, haciendo que el carrito sea transitorio y específico de la sesión de usuario. Esta decisión prioriza el rendimiento sobre la persistencia.

### Diagrama de Implementación del Almacenamiento

```mermaid
graph TB
    subgraph "Ámbito de Sesión de Usuario"
        VaadinSession["VaadinSession"]
        CartData["CART_SESSION_KEY<br/>'foodie_shopping_cart'<br/>List&lt;ProductList&gt;"]
    end

    subgraph "Capa de Servicios"
        CartService["CartService"]
        getCart["getCart()"]
        addToCart["addToCart()"]
        removeFromCart["removeFromCart()"]
        clearCart["clearCart()"]
    end

    subgraph "Modelo de Dominio"
        ProductList["ProductList<br/>• productId: Integer<br/>• productName: String<br/>• price: Double<br/>• quantity: Integer"]
    end

    CartService --> getCart
    CartService --> addToCart
    CartService --> removeFromCart
    CartService --> clearCart

    getCart --> VaadinSession
    addToCart --> VaadinSession
    removeFromCart --> VaadinSession
    clearCart --> VaadinSession

    VaadinSession --> CartData
    CartData --> ProductList

    CheckoutView["CheckoutView<br/>flujo de checkout"] --> CartService
    ShoppingCartComponent["ShoppingCartComponent<br/>visualización en cabecera"] --> CartService
    MenuView["MenuView<br/>añadir al carrito"] --> CartService

```

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:24-48](), [src/main/java/com/vaadin/flow/server/VaadinSession]()

### Clave de Sesión e Inicialización

El carrito se almacena bajo una clave de sesión constante y se inicializa de forma perezosa en el primer acceso:

| Constante | Valor | Propósito |
| --- | --- | --- |
| `CART_SESSION_KEY` | `"foodie_shopping_cart"` | Clave de atributo de sesión para el carrito |

El método `getCart()` [src/main/java/com/foodie/application/service/CartService.java:32-48]() recupera el carrito de la sesión. Si no existe, crea una lista sincronizada y la almacena en la sesión. Esto asegura acceso seguro en hilos.

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:24-48]()

---

## Operaciones Principales del Carrito

`CartService` proporciona ocho operaciones principales para la gestión del carrito:

### Añadir al Carrito

```mermaid
flowchart TD
    Start["addToCart(productId, productName, price, quantity)"]
    GetCart["getCart()"]
    Search["Buscar si existe<br/>productId en el carrito"]
    Exists{¿Producto<br/>existe?}
    Increment["Incrementar cantidad<br/>item.quantity += quantity"]
    CreateNew["Crear nuevo ProductList<br/>con patrón builder"]
    AddNew["Añadir a la lista del carrito"]
    Log["Registrar operación"]
    End["Retornar"]

    Start --> GetCart
    GetCart --> Search
    Search --> Exists
    Exists -->|Sí| Increment
    Exists -->|No| CreateNew
    Increment --> Log
    CreateNew --> AddNew
    AddNew --> Log
    Log --> End

```

El método `addToCart()` [src/main/java/com/foodie/application/service/CartService.java:60-82]() incrementa la cantidad de un producto existente o añade un nuevo elemento `ProductList`. Utiliza streams de Java con `Optional` para encontrar elementos existentes.

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:60-82]()

### Eliminar del Carrito

El método `removeFromCart(productId)` [src/main/java/com/foodie/application/service/CartService.java:90-97]() elimina un producto completamente del carrito usando `List.removeIf()`. Retorna `true` si el producto fue encontrado y eliminado, `false` en caso contrario.

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:90-97]()

### Actualizar Cantidad

El método `updateCartItemQuantity(productId, newQuantity)` [src/main/java/com/foodie/application/service/CartService.java:106-125]() modifica la cantidad de un elemento existente. Si la nueva cantidad es cero o negativa, elimina el elemento del carrito.

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:106-125]()

### Métodos de Cálculo del Carrito

| Método | Tipo Retorno | Descripción | Implementación |
| --- | --- | --- | --- |
| `getCartItemCount()` | `Integer` | Suma de todas las cantidades de productos | `mapToInt(ProductList::getQuantity).sum()` |
| `getCartTotal()` | `Double` | Precio total (suma de precio × cantidad) | `mapToDouble(item -> price * quantity).sum()` |
| `isCartEmpty()` | `boolean` | Verifica si el carrito está vacío | `getCart().isEmpty()` |
| `getCartItems()` | `List<ProductList>` | Vista de lista no modificable | `Collections.unmodifiableList(getCart())` |
| `clearCart()` | `void` | Elimina todos los elementos | `getCart().clear()` |

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:130-180]()

---

## Ciclo de Vida del Carrito e Integración

### Flujo Completo del Ciclo de Vida del Carrito

```mermaid
sequenceDiagram
    participant Usuario
    participant MenuView
    participant CartService
    participant Sesion["VaadinSession"]
    participant ShoppingCartComponent
    participant CheckoutView
    participant OrderService

    Usuario->>MenuView: Navega productos
    MenuView->>CartService: addToCart(productId, name, price, qty)
    CartService->>Sesion: getAttribute(CART_SESSION_KEY)
    Sesion-->>CartService: retorna List<ProductList>
    CartService->>Sesion: setAttribute(CART_SESSION_KEY, updatedCart)
    CartService-->>MenuView: producto añadido

    Usuario->>ShoppingCartComponent: Clic en icono carrito
    ShoppingCartComponent->>CartService: getCartItems()
    CartService->>Sesion: getAttribute(CART_SESSION_KEY)
    Sesion-->>CartService: retorna List<ProductList>
    CartService-->>ShoppingCartComponent: List<ProductList>
    ShoppingCartComponent-->>Usuario: Muestra contenido carrito

    Usuario->>ShoppingCartComponent: Modifica cantidad
    ShoppingCartComponent->>CartService: updateCartItemQuantity(productId, newQty)
    CartService->>Sesion: Actualiza carrito en sesión
    CartService-->>ShoppingCartComponent: actualizado

    Usuario->>CheckoutView: Ir a checkout
    CheckoutView->>CartService: getCart()
    CartService-->>CheckoutView: List<ProductList>
    CheckoutView-->>Usuario: Muestra resumen pedido

    Usuario->>CheckoutView: Completa pedido
    CheckoutView->>OrderService: addOrder(userId, items, payment, address, notes)
    OrderService-->>CheckoutView: orderId
    CheckoutView->>CartService: clearCart()
    CartService->>Sesion: Limpia carrito de la sesión
    CartService-->>CheckoutView: limpiado
    CheckoutView-->>Usuario: Confirmación de pedido

```

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:1-181](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:1-459](), [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:1-284]()

### Integración con Componentes de UI

`CartService` se inyecta en múltiples componentes de UI mediante inyección de dependencias de Spring:

#### Integración con CheckoutView

`CheckoutView` [src/main/java/com/foodie/application/ui/views/CheckoutView.java:62-64]() recibe `CartService` como parámetro de constructor. Puntos clave de integración:

1. **Before Enter Guard** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:312-324]() - Valida que el carrito no esté vacío antes de mostrar el checkout.
2. **Visualización del Carrito** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:329-344]() - Muestra los productos en una grid con botones para eliminar.
3. **Eliminación de Elementos** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:132-136]() - Permite eliminar productos durante el checkout.
4. **Finalización de Pedido** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:385-390]() - Recupera el carrito para crear el pedido.
5. **Limpieza del Carrito** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:436]() - Limpia el carrito tras pedido exitoso.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/CheckoutView.java:42-90](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:311-456]()

#### Integración con ShoppingCartComponent

`ShoppingCartComponent` [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:38-94]() muestra el contenido del carrito en la cabecera de la aplicación:

1. **Actualización de Badge** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:99-103]() - Muestra el número de productos usando `getCartItemCount()`.
2. **Visualización del Carrito** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:108-187]() - Muestra todos los productos usando `getCartItems()`.
3. **Controles de Cantidad** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:232-256]() - Incrementa/decrementa vía `updateCartItemQuantity()`.
4. **Eliminación de Elementos** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:261-267]() - Botón de eliminar llama a `removeFromCart()`.
5. **Cálculo de Total** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:146]() - Muestra el total vía `getCartTotal()`.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:28-94](), [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java:99-282]()

---

## Modelo de Datos y Seguridad de Hilos

### Estructura de ProductList

El carrito almacena objetos `ProductList`, un DTO ligero que representa un producto en el carrito:

| Campo | Tipo | Propósito |
| --- | --- | --- |
| `productId` | `Integer` | Identificador del producto (FK a entidad Product) |
| `productName` | `String` | Nombre del producto (snapshot) |
| `price` | `Double` | Precio en el momento de añadir |
| `quantity` | `Integer` | Número de unidades en el carrito |

La clase `ProductList` usa el patrón `@Builder` de Lombok [src/main/java/com/foodie/application/service/CartService.java:73-78]() para instanciación conveniente.

**Fuentes:** [src/main/java/com/foodie/application/domain/ProductList.java]()

### Consideraciones de Seguridad de Hilos

El carrito se almacena como `Collections.synchronizedList()` [src/main/java/com/foodie/application/service/CartService.java:43]() para acceso seguro en hilos. Sin embargo, `VaadinSession` es monohilo por usuario, así que la sincronización protege principalmente contra operaciones concurrentes del framework.

El método `getCartItems()` [src/main/java/com/foodie/application/service/CartService.java:177-179]() retorna una vista no modificable usando `Collections.unmodifiableList()` para evitar modificaciones externas del estado del carrito.

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:43-44](), [src/main/java/com/foodie/application/service/CartService.java:177-179]()

---

## Transición de Estado: Carrito vs Pedido

```mermaid
stateDiagram-v2
    [*] --> EmptyCart: Inicio de sesión de usuario
    EmptyCart --> ActiveCart: addToCart()
    ActiveCart --> ActiveCart: addToCart()<br/>updateQuantity()<br/>removeFromCart()
    ActiveCart --> EmptyCart: clearCart()
    ActiveCart --> CheckoutView: Ir a checkout
    CheckoutView --> OrderCreated: OrderService.addOrder()
    OrderCreated --> EmptyCart: CartService.clearCart()
    EmptyCart --> [*]: Fin de sesión

    note right of ActiveCart
        Almacenamiento solo en sesión
        Sin persistencia en base de datos
        Guardado en VaadinSession
    end note

    note right of OrderCreated
        Almacenamiento persistente
        Guardado en base de datos
        ProductList copiado a Order.items (JSONB)
    end note

```

El carrito es **transitorio**: existe solo en la sesión de usuario y nunca se persiste en la base de datos. Cuando se completa un pedido, el contenido del carrito se copia en la columna JSONB `Order.items` [src/main/java/com/foodie/application/ui/views/CheckoutView.java:420-433](), luego el carrito se limpia [src/main/java/com/foodie/application/ui/views/CheckoutView.java:436](). Esto crea un snapshot histórico que permanece inalterado aunque los precios de los productos cambien posteriormente.

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:130-134](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:420-436]()

---

## Registro y Depuración

`CartService` utiliza SLF4J vía la anotación `@Slf4j` de Lombok [src/main/java/com/foodie/application/service/CartService.java:20-21]() para registrar operaciones del carrito:

| Nivel de Log | Operación | Patrón de Mensaje |
| --- | --- | --- |
| `WARN` | Sesión no disponible | `"VaadinSession is null, returning empty cart"` |
| `DEBUG` | Producto añadido | `"Added product {} to cart"` |
| `DEBUG` | Cantidad actualizada | `"Updated product {} quantity in cart"` |
| `DEBUG` | Producto eliminado | `"Removed product {} from cart"` |
| `DEBUG` | Cantidad actualizada | `"Updated product {} quantity to {}"` |
| `DEBUG` | Carrito limpiado | `"Shopping cart cleared"` |

Estos logs facilitan la depuración de problemas relacionados con el carrito y el seguimiento del comportamiento de compra del usuario durante el desarrollo.

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:20-21](), [src/main/java/com/foodie/application/service/CartService.java:35-36](), [src/main/java/com/foodie/application/service/CartService.java:70-80](), [src/main/java/com/foodie/application/service/CartService.java:94-96](), [src/main/java/com/foodie/application/service/CartService.java:116-120](), [src/main/java/com/foodie/application/service/CartService.java:133]()