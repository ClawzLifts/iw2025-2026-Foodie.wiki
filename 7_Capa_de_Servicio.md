# Capa de Servicio

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/dto/ProductDto.java](https://www.google.com/search?q=src/main/java/com/foodie/application/dto/ProductDto.java)
* [src/main/java/com/foodie/application/service/CartService.java](https://www.google.com/search?q=src/main/java/com/foodie/application/service/CartService.java)
* [src/main/java/com/foodie/application/service/OrderService.java](https://www.google.com/search?q=src/main/java/com/foodie/application/service/OrderService.java)
* [src/main/java/com/foodie/application/service/ProductService.java](https://www.google.com/search?q=src/main/java/com/foodie/application/service/ProductService.java)
* [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java](https://www.google.com/search?q=src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java)
* [src/main/java/com/foodie/application/ui/views/CheckoutView.java](https://www.google.com/search?q=src/main/java/com/foodie/application/ui/views/CheckoutView.java)

</details>

## Propósito y Alcance

La Capa de Servicio implementa la lógica de negocio y sirve como fachada entre la Capa de Presentación (componentes UI de Vaadin) y la Capa de Acceso a Datos (repositorios Spring Data JPA). Esta capa es responsable de la gestión de transacciones, validación de datos, conversión de DTOs y la orquestación de operaciones complejas que abarcan múltiples entidades.

Para obtener información sobre las entidades del dominio y sus relaciones, consulta [Modelo de Dominio](https://www.google.com/search?q=%233). Para detalles sobre vistas específicas de la UI que consumen estos servicios, consulta [Capa de Interfaz de Usuario](https://www.google.com/search?q=%235). Para las implementaciones de los repositorios, consulta [Capa de Acceso a Datos](https://www.google.com/search?q=%236).

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:1-667](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/ProductService.java:1-354](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/CartService.java:1-180](https://www.google.com/search?q=)

---

## Arquitectura de la Capa de Servicio

La capa de servicio consta de 11 servicios especializados organizados en tres categorías: servicios de negocio principales (gestionan flujos de trabajo primarios del dominio), servicios de soporte (manejan operaciones auxiliares) y servicios basados en sesión (gestionan el estado transitorio del usuario).

### Jerarquía de Servicios y Dependencias

```mermaid
graph TB
    subgraph "Servicios de Negocio Principales"
        OrderService["OrderService<br/>• addOrder()<br/>• updateOrder()<br/>• filterOrders()<br/>• getSalesStatistics()"]
        ProductService["ProductService<br/>• createProduct()<br/>• updateProduct()<br/>• getAllProductsAsDto()<br/>• addProductAllergens()"]
        MenuService["MenuService<br/>• addMenu()<br/>• updateMenu()<br/>• getMenuItemsForDisplay()"]
        UserService["UserService<br/>• getCurrentUser()<br/>• updateUserProfile()<br/>• deleteUser()"]
    end
    
    subgraph "Servicios de Soporte"
        PaymentService["PaymentService<br/>• createPayment()<br/>• processPayment()"]
        MenuItemService["MenuItemService<br/>• addMenuItem()<br/>• updateMenuItem()<br/>• deleteMenuItem()"]
        AllergenService["AllergenService<br/>• createAllergen()<br/>• getAllAllergens()"]
        IngredientService["IngredientService<br/>• findOrCreateByNames()<br/>• getAllIngredients()"]
        CashClosingService["CashClosingService<br/>• openCash()<br/>• closeCash()"]
        EstablishmentService["EstablishmentService<br/>• getEstablishment()"]
    end
    
    subgraph "Servicios Basados en Sesión"
        CartService["CartService<br/>• addToCart()<br/>• removeFromCart()<br/>• getCartTotal()<br/>• clearCart()"]
    end
    
    subgraph "Capa Spring Data JPA"
        OrderRepository[("OrderRepository")]
        ProductRepository[("ProductRepository")]
        UserRepository[("UserRepository")]
        MenuRepository[("MenuRepository")]
        AllergenRepository[("AllergenRepository")]
        IngredientRepository[("IngredientRepository")]
    end
    
    subgraph "Almacenamiento de Sesión Vaadin"
        VaadinSession[("VaadinSession<br/>CART_SESSION_KEY")]
    end
    
    OrderService --> PaymentService
    OrderService --> UserRepository
    OrderService --> OrderRepository
    OrderService --> UserService
    
    ProductService --> AllergenService
    ProductService --> IngredientService
    ProductService --> ProductRepository
    ProductService --> AllergenRepository
    ProductService --> IngredientRepository
    
    MenuService --> MenuItemService
    MenuService --> MenuRepository
    MenuItemService --> ProductService
    MenuItemService --> MenuRepository
    MenuItemService --> ProductRepository
    
    CartService -.almacenamiento sesión.-> VaadinSession
    
    AllergenService --> AllergenRepository
    IngredientService --> IngredientRepository
    UserService --> UserRepository

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:34-54](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/ProductService.java:17-31](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/CartService.java:20-24](https://www.google.com/search?q=)

---

## Responsabilidades de la Capa de Servicio

| Responsabilidad | Implementación | Ejemplo |
| --- | --- | --- |
| **Gestión de Transacciones** | Anotaciones `@Transactional` en métodos que requieren operaciones atómicas | [OrderService.java:67-89](https://www.google.com/search?q=) `addOrder()` |
| **Conversión DTO** | Convertir entidades de dominio a DTOs para prevenir excepciones de carga diferida (lazy loading) en la UI | [ProductService.java:59-77](https://www.google.com/search?q=) `getAllProductsAsDto()` |
| **Lógica de Negocio** | Validación, cálculos y orquestación de operaciones multi-entidad | [OrderService.java:569-613](https://www.google.com/search?q=) `getSalesStatisticsByDate()` |
| **Gestión de Lazy Loading** | Inicializar colecciones de manera "eager" (ansiosa) dentro de los límites de la transacción | [ProductService.java:64-71](https://www.google.com/search?q=) inicialización forzada de colección |
| **Manejo de Errores** | Convertir excepciones de persistencia en excepciones significativas del dominio | [ProductService.java:89-95](https://www.google.com/search?q=) `EntityNotFoundException` |
| **Composición de Servicios** | Delegar a servicios especializados para preocupaciones transversales | [OrderService.java:86](https://www.google.com/search?q=) llama a `PaymentService.createPayment()` |

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:24-54](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/ProductService.java:53-77](https://www.google.com/search?q=)

---

## Patrones de Gestión de Transacciones

Todos los métodos de servicio que modifican datos o acceden a relaciones de carga diferida (lazy-loaded) están anotados con `@Transactional` para garantizar operaciones atómicas y una gestión de sesión adecuada.

### Patrón de Método Transaccional

```mermaid
sequenceDiagram
    participant UI as "Vista Vaadin"
    participant Service as "Método Servicio<br/>@Transactional"
    participant Repository as "Repositorio JPA"
    participant DB as "PostgreSQL"
    
    UI->>Service: Llamar método servicio
    activate Service
    Note over Service: Inicia transacción
    Service->>Repository: findById()
    Repository->>DB: Consulta SELECT
    DB-->>Repository: Entidad
    Repository-->>Service: Entidad (managed)
    Note over Service: Modificar entidad<br/>Acceder colecciones lazy
    Service->>Service: entity.getAllergens().size()
    Note over Service: Forzar inicialización
    Service->>Repository: save()
    Repository->>DB: UPDATE/INSERT
    DB-->>Repository: Éxito
    Note over Service: Commit transacción
    Service-->>UI: Retornar resultado
    deactivate Service

```

### Operaciones Transaccionales Clave

| Servicio | Método | Alcance Transacción | Propósito |
| --- | --- | --- | --- |
| `OrderService` | `addOrder()` | [67-89](https://www.google.com/search?q=) | Crea pedido, establece pago y persiste en una sola transacción |
| `OrderService` | `updateOrder()` | [430-436](https://www.google.com/search?q=) | Actualiza el estado del pedido atómicamente |
| `OrderService` | `getAllOrdersAsDto()` | [491-506](https://www.google.com/search?q=) | Carga relaciones ansiosamente (eagerly) antes de la conversión a DTO |
| `ProductService` | `createProductWithAllergenNamesAndIngredients()` | [202-221](https://www.google.com/search?q=) | Crea producto con asociaciones en una sola transacción |
| `ProductService` | `updateProductWithAllergenNamesAndIngredients()` | [293-320](https://www.google.com/search?q=) | Actualiza producto y limpia/establece asociaciones atómicamente |

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:67-89](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/ProductService.java:202-221](https://www.google.com/search?q=)

---

## Conversión DTO y Carga Diferida (Lazy Loading)

Los servicios convierten entidades de dominio a Objetos de Transferencia de Datos (DTOs) para prevenir la excepción `LazyInitializationException` en la capa de UI. Este patrón asegura que todos los datos requeridos se carguen dentro de los límites de la transacción.

### Flujo de Conversión DTO

```mermaid
graph LR
    subgraph "Capa de Servicio (@Transactional)"
        Entity["Entidad de Dominio<br/>(Product)"]
        Init["Forzar Inicialización<br/>Colecciones Lazy"]
        DTO["Objeto DTO<br/>(ProductDto)"]
        
        Entity --> Init
        Init --> DTO
    end
    
    subgraph "Capa de Presentación"
        View["Vista Vaadin"]
    end
    
    DTO --> View
    
    style Init fill:#fff9c4
    
    Note1["product.getAllergens().size()"]
    Note2["ProductDto.fromProduct()"]
    Init -.ejemplo.-> Note1
    DTO -.ejemplo.-> Note2

```

### Implementación del Patrón DTO

La clase `ProductDto` demuestra el patrón estándar de conversión DTO:

[src/main/java/com/foodie/application/dto/ProductDto.java:36-58](https://www.google.com/search?q=)

```java
public static ProductDto fromProduct(Product product) {
    Set<String> allergenNames = product.getAllergens() != null ?
            product.getAllergens().stream()
                    .map(Allergen::getName)
                    .collect(Collectors.toSet()) :
            java.util.Collections.emptySet();
    
    Set<String> ingredientNames = product.getIngredients() != null ?
            product.getIngredients().stream()
                    .map(Ingredient::getName)
                    .collect(Collectors.toSet()) :
            java.util.Collections.emptySet();
    
    return ProductDto.builder()
            .id(product.getId())
            .name(product.getName())
            // ... otros campos
            .allergenNames(allergenNames)
            .ingredients(ingredientNames)
            .build();
}

```

### Métodos de Servicio usando el Patrón DTO

| Servicio | Método | Colecciones Lazy Manejadas | Tipo DTO |
| --- | --- | --- | --- |
| `ProductService` | `getAllProductsAsDto()` | alérgenos, ingredientes | `ProductDto` |
| `OrderService` | `getAllOrdersAsDto()` | ítems, pago | `OrderDto` |
| `OrderService` | `getFilteredOrders()` | ítems, pago | `OrderDto` |

El patrón siempre sigue esta secuencia:

1. Obtener entidades del repositorio dentro de un método `@Transactional`.
2. Forzar la inicialización de colecciones lazy llamando a `.size()` o accediendo a los elementos.
3. Convertir a DTO usando un método de fábrica estático.
4. Retornar el DTO a la capa de presentación.

**Fuentes:** [src/main/java/com/foodie/application/dto/ProductDto.java:36-58](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/ProductService.java:59-77](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/OrderService.java:491-506](https://www.google.com/search?q=)

---

## Servicios de Negocio Principales

### OrderService

`OrderService` es el servicio más complejo, gestionando el ciclo de vida completo del pedido desde la creación hasta la finalización y proporcionando analíticas de ventas.

#### Métodos de Creación y Gestión de Pedidos

```mermaid
graph TB
    subgraph "Flujo de Creación de Pedido"
        AddOrder["addOrder(userID, products,<br/>paymentMethod, address, notes)"]
        CreateOrder["Crear nueva entidad Order"]
        ConvertProducts["Convertir ProductListDto<br/>a ProductList"]
        SaveOrder["orderRepository.save()"]
        CreatePayment["paymentService.createPayment()"]
        
        AddOrder --> CreateOrder
        CreateOrder --> ConvertProducts
        ConvertProducts --> SaveOrder
        SaveOrder --> CreatePayment
    end
    
    subgraph "Modificación de Pedido"
        UpdateOrder["updateOrder(orderID, newStatus)"]
        UpdateDetails["updateOrderDetails(orderID,<br/>notes, address)"]
        AddItem["addItem(orderID, product...)"]
        RemoveProduct["removeProduct(orderID, productID)"]
    end
    
    subgraph "Recuperación y Filtrado de Pedidos"
        FilterOrders["filterOrders(OrderFilterDto)"]
        GetByStatus["getOrdersByStatus(status)"]
        GetByDateRange["getOrdersByDateRange(start, end)"]
        GetByStatusAndDate["getOrdersByStatusAndDateRange()"]
        GetOrderById["getOrderById(orderID)"]
        GetByUserId["getOrdersByUserId(userID)"]
    end
    
    subgraph "Analíticas"
        SalesByDate["getSalesStatisticsByDate(start, end)"]
        SalesByProduct["getSalesStatisticsByProduct(start, end)"]
    end

```

#### Sistema de Filtrado Flexible

El método `filterOrders()` proporciona filtrado a nivel de base de datos con múltiples combinaciones de parámetros:

[src/main/java/com/foodie/application/service/OrderService.java:239-277](https://www.google.com/search?q=)

| Parámetros de Filtro | Método de Consulta | Descripción |
| --- | --- | --- |
| solo `status` | `findByStatus()` | Pedidos que coinciden con un estado específico |
| solo `startDate` + `endDate` | `findByDateRange()` | Pedidos dentro del rango de fechas |
| `status` + `startDate` + `endDate` | `findByStatusAndDateRange()` | Filtrado combinado |
| Ninguno (todos nulos) | `findAll()` | Todos los pedidos |

El método valida las entradas y convierte la cadena de estado al enum `OrderStatus`, lanzando `IllegalArgumentException` para valores inválidos.

#### Generación de Estadísticas de Ventas

Dos métodos de agregación proporcionan inteligencia de negocio:

**`getSalesStatisticsByDate()`** [569-613](https://www.google.com/search?q=): Agrupa pedidos completados por fecha, calculando:

* Ingresos totales por día
* Cantidad vendida por día
* Número de pedidos por día
* Valor promedio del pedido por día

**`getSalesStatisticsByProduct()`** [623-666](https://www.google.com/search?q=): Agrupa pedidos completados por producto, calculando:

* Ingresos totales por producto
* Cantidad total vendida por producto
* Número de pedidos que contienen el producto
* Valor promedio del pedido por producto

Ambos métodos filtran solo por `OrderStatus.COMPLETED` y retornan objetos `SalesStatisticsDto` ordenados por relevancia (fecha descendente para vista por fecha, ingresos descendentes para vista por producto).

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:67-89](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/OrderService.java:239-277](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/OrderService.java:569-666](https://www.google.com/search?q=)

---

### ProductService

`ProductService` gestiona el catálogo de productos con operaciones de creación, lectura, actualización y eliminación, y maneja asociaciones complejas con alérgenos e ingredientes.

#### Operaciones de Gestión de Productos

```mermaid
graph TB
    subgraph "Creación de Producto"
        CreateProduct["createProduct(name, description,<br/>price, imageUrl)"]
        CreateWithAllergens["createProductWithAllergenNames()<br/>+ allergenNames Set"]
        CreateWithBoth["createProductWithAllergenNamesAndIngredients()<br/>+ allergenNames + ingredientNames"]
    end
    
    subgraph "Actualizaciones de Producto"
        UpdateBasic["updateProduct(productId, name,<br/>description, price, imageUrl)"]
        UpdateWithAllergens["updateProductWithAllergenNames()<br/>+ allergenNames Set"]
        UpdateWithBoth["updateProductWithAllergenNamesAndIngredients()<br/>+ allergenNames + ingredientNames"]
        UpdatePrice["updateProductPrice()"]
        UpdateDescription["updateProductDescription()"]
        UpdateName["updateProductName()"]
    end
    
    subgraph "Gestión de Asociaciones"
        AddAllergens["addProductAllergens(productId,<br/>newAllergens Set)"]
        RemoveAllergens["removeProductAllergens(productId,<br/>allergensToRemove Set)"]
        AddIngredients["addProductIngredients(productId,<br/>newIngredients Set)"]
        RemoveIngredients["removeProductIngredients(productId,<br/>ingredientsToRemove Set)"]
    end
    
    subgraph "Recuperación de Productos"
        GetAll["getAllProducts(menuId)"]
        GetAllDto["getAllProductsAsDto()"]
        GetWithAllergens["getProductWithAllergens(productId)"]
    end
    
    subgraph "Dependencias"
        AllergenRepo[("AllergenRepository<br/>findByNameIn()")]
        IngredientSvc["IngredientService<br/>findOrCreateByNames()"]
        ProductRepo[("ProductRepository")]
    end
    
    CreateWithAllergens --> AllergenRepo
    CreateWithBoth --> AllergenRepo
    CreateWithBoth --> IngredientSvc
    UpdateWithBoth --> IngredientSvc
    AddAllergens --> AllergenRepo
    AddIngredients --> IngredientSvc

```

#### Patrón de Asociación de Alérgenos e Ingredientes

La creación y actualización de productos siguen un patrón consistente para gestionar relaciones muchos-a-muchos:

1. **Búsqueda por nombre**: Acepta `Set<String>` de nombres de alérgenos/ingredientes.
2. **Consulta al repositorio**: Usa `findByNameIn()` para obtener entidades existentes.
3. **Asociación**: Establece las relaciones en la entidad producto.
4. **Creación automática** (solo ingredientes): `IngredientService.findOrCreateByNames()` crea los ingredientes faltantes.

Ejemplo de [src/main/java/com/foodie/application/service/ProductService.java:293-320](https://www.google.com/search?q=):

```java
@Transactional
public void updateProductWithAllergenNamesAndIngredients(
    Integer productId, String name, String description,
    Double price, String imageUrl, Set<String> allergenNames,
    Set<String> ingredientNames) {
    
    Product product = productRepository.findById(productId)
            .orElseThrow(() -> new EntityNotFoundException(...));
    
    // Actualizar campos básicos
    product.setName(name);
    // ...
    
    // Actualizar alérgenos
    Set<Allergen> allergens = allergenRepository.findByNameIn(allergenNames);
    product.setAllergens(allergens);
    
    // Limpiar y actualizar ingredientes
    if (product.getIngredients() != null) {
        product.getIngredients().clear();
    }
    
    if (ingredientNames != null && !ingredientNames.isEmpty()) {
        Set<Ingredient> ingredients = 
            ingredientService.findOrCreateByNames(ingredientNames);
        product.setIngredients(ingredients);
    }
    
    productRepository.save(product);
}

```

#### Manejo de Carga Diferida (Lazy Loading)

Todos los métodos de recuperación que exponen entidades a la UI inicializan ansiosamente las colecciones:

[src/main/java/com/foodie/application/service/ProductService.java:42-51](https://www.google.com/search?q=)

```java
@Transactional
public List<Product> getAllProducts(Integer menuId) {
    List<Product> products = productRepository.findAll();
    // Carga ansiosa (eager) de alérgenos dentro de la transacción
    for (Product product : products) {
        if (product.getAllergens() != null) {
            product.getAllergens().size(); // Forzar inicialización
        }
    }
    return products;
}

```

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:164-221](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/ProductService.java:293-320](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/ProductService.java:42-77](https://www.google.com/search?q=)

---

### CartService (Basado en Sesión)

`CartService` es arquitectónicamente distinto a otros servicios: opera completamente en el estado de la sesión sin persistencia en base de datos. El carrito se almacena en `VaadinSession` bajo la clave `"foodie_shopping_cart"` y existe solo durante la duración de la sesión del usuario.

#### Gestión del Estado del Carrito

```mermaid
graph TB
    subgraph "Almacenamiento de Sesión Vaadin"
        Session["VaadinSession.getCurrent()"]
        SessionAttr["getAttribute('foodie_shopping_cart')"]
        CartList["List<ProductList><br/>(synchronized)"]
    end
    
    subgraph "Operaciones CartService"
        GetCart["getCart()"]
        AddToCart["addToCart(productId, name,<br/>price, quantity)"]
        RemoveFromCart["removeFromCart(productId)"]
        UpdateQuantity["updateCartItemQuantity(productId,<br/>newQuantity)"]
        ClearCart["clearCart()"]
        GetTotal["getCartTotal()"]
        GetItemCount["getCartItemCount()"]
    end
    
    subgraph "Patrón de Uso"
        UIComponent["Componente UI<br/>(MenuView, CheckoutView)"]
        AddProduct["Usuario añade producto"]
        ModifyCart["Usuario modifica cantidades"]
        Checkout["Usuario completa checkout"]
    end
    
    GetCart --> Session
    Session --> SessionAttr
    SessionAttr --> CartList
    
    AddToCart --> GetCart
    RemoveFromCart --> GetCart
    UpdateQuantity --> GetCart
    ClearCart --> GetCart
    
    UIComponent --> AddProduct
    AddProduct --> AddToCart
    UIComponent --> ModifyCart
    ModifyCart --> UpdateQuantity
    UIComponent --> Checkout
    Checkout --> ClearCart

```

#### Detalles Clave de Implementación

**Inicialización de Sesión** [32-48](https://www.google.com/search?q=):

```java
public List<ProductList> getCart() {
    VaadinSession session = VaadinSession.getCurrent();
    if (session == null) {
        log.warn("VaadinSession is null, returning empty cart");
        return new ArrayList<>();
    }
    
    List<ProductList> cart = 
        (List<ProductList>) session.getAttribute(CART_SESSION_KEY);
    
    if (cart == null) {
        cart = Collections.synchronizedList(new ArrayList<>());
        session.setAttribute(CART_SESSION_KEY, cart);
    }
    
    return cart;
}

```

El carrito utiliza `Collections.synchronizedList()` para seguridad de hilos, aunque el bloqueo de sesión de Vaadin típicamente previene el acceso concurrente.

**Añadir al Carrito con Fusión de Cantidades** [60-82](https://www.google.com/search?q=):
Si un producto ya existe en el carrito, su cantidad se incrementa en lugar de crear una entrada duplicada. Esto se implementa iterando sobre los ítems del carrito, buscando coincidencias por `productId` y actualizando la cantidad.

**Actualización de Cantidad con Auto-Eliminación** [106-125](https://www.google.com/search?q=):
Establecer la cantidad a cero o negativo elimina automáticamente el ítem del carrito. Esto previene estados inválidos del carrito.

**Totales del Carrito** [142-161](https://www.google.com/search?q=):

* `getCartItemCount()`: Suma cantidades a través de todos los ítems (no el conteo de productos distintos).
* `getCartTotal()`: Calcula precio × cantidad para cada ítem y suma.

#### Integración con Checkout (Pago)

El proceso de checkout consume el carrito:

[src/main/java/com/foodie/application/ui/views/CheckoutView.java:419-436](https://www.google.com/search?q=)

```java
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

// Limpiar carrito después de crear pedido
cartService.clearCart();

```

Los ítems del carrito se convierten a `ProductListDto` y se pasan a `OrderService.addOrder()`, lo cual los persiste como un array JSON en la entidad `Order`. Esto crea una instantánea histórica del pedido al momento de la compra.

**Fuentes:** [src/main/java/com/foodie/application/service/CartService.java:20-180](https://www.google.com/search?q=), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:419-436](https://www.google.com/search?q=)

---

## Servicios de Menú

`MenuService` y `MenuItemService` trabajan juntos para gestionar los menús y los productos que contienen. La entidad `MenuItem` actúa como una tabla de unión con metadatos adicionales (estado destacado, porcentaje de descuento).

### Colaboración del Servicio de Menú

```mermaid
graph TB
    subgraph "MenuService"
        AddMenu["addMenu(name)"]
        UpdateMenu["updateMenu(menuId, name)"]
        DeleteMenu["deleteMenu(menuId)"]
        GetMenuItems["getMenuItemsForDisplay(menuId)"]
    end
    
    subgraph "MenuItemService"
        AddMenuItem["addMenuItem(menuId, productId,<br/>featured, discount)"]
        UpdateMenuItem["updateMenuItem(menuItemId,<br/>featured, discount)"]
        DeleteMenuItem["deleteMenuItem(menuItemId)"]
        GetByMenuId["getMenuItemsByMenuId(menuId)"]
        GetByProductId["getMenuItemsByProductId(productId)"]
    end
    
    subgraph "Acceso a Datos"
        MenuRepo[("MenuRepository")]
        ProductRepo[("ProductRepository")]
        ProductService["ProductService<br/>getProductWithAllergens()"]
    end
    
    AddMenu --> MenuRepo
    UpdateMenu --> MenuRepo
    DeleteMenu --> MenuRepo
    GetMenuItems --> MenuRepo
    
    AddMenuItem --> MenuRepo
    AddMenuItem --> ProductRepo
    UpdateMenuItem --> MenuRepo
    DeleteMenuItem --> MenuRepo
    
    GetMenuItems --> MenuItemService
    MenuItemService --> ProductService

```

### Patrón de Visualización de MenuItem

`MenuService.getMenuItemsForDisplay()` proporciona una vista completa del contenido del menú al:

1. Obtener entidades `MenuItem` para el menú.
2. Cargar entidades `Product` asociadas con alérgenos (vía `ProductService.getProductWithAllergens()`).
3. Combinar metadatos de `MenuItem` (flag de destacado, descuento) con datos de `Product`.

Esto permite a la UI mostrar productos con decoraciones específicas del menú sin duplicar datos del producto.

**Fuentes:** Basado en diagramas arquitectónicos y patrones de servicio observados en `ProductService` y `OrderService`. Las implementaciones reales de `MenuService` y `MenuItemService` no se proporcionaron en la lista de archivos pero se referencian en la arquitectura de alto nivel.

---

## Servicios de Soporte

### AllergenService

Gestiona la lista maestra de alérgenos que pueden asociarse con productos. Proporciona operaciones CRUD para entidades de alérgenos y búsqueda por conjuntos de nombres para asociación de productos.

Métodos Clave:

* `createAllergen(name)`: Crea nuevo alérgeno.
* `getAllAllergens()`: Recupera todos los alérgenos para selección en UI.
* `findByNameIn(names)`: Usado por `ProductService` para búsquedas de asociación.

### IngredientService

Similar a `AllergenService` pero con capacidad de auto-creación a través de `findOrCreateByNames()`. Este método:

1. Consulta ingredientes existentes que coinciden con los nombres proporcionados.
2. Identifica ingredientes faltantes.
3. Crea nuevas entidades `Ingredient` para nombres faltantes.
4. Retorna el conjunto completo de ingredientes.

Este patrón simplifica la creación de productos en la UI—los usuarios pueden ingresar nombres de ingredientes sin pre-crearlos en el sistema.

[src/main/java/com/foodie/application/service/ProductService.java:216-217](https://www.google.com/search?q=):

```java
Set<Ingredient> ingredients = 
    ingredientService.findOrCreateByNames(ingredientNames);
product.setIngredients(ingredients);

```

### PaymentService

Maneja la creación y procesamiento de la entidad de pago. Llamado por `OrderService` durante la creación del pedido:

[src/main/java/com/foodie/application/service/OrderService.java:86](https://www.google.com/search?q=):

```java
newOrder.setPayment(paymentService.createPayment(newOrder, paymentMethod));

```

Crea una entidad `Payment` asociada con el pedido, almacenando el método de pago y el monto.

### UserService

Gestiona autenticación de usuarios, actualizaciones de perfil y contexto del usuario actual. Usado por el flujo de checkout para identificar al usuario que ordena:

[src/main/java/com/foodie/application/ui/views/CheckoutView.java:411-417](https://www.google.com/search?q=):

```java
var currentUser = userService.getCurrentUser();
if (currentUser == null) {
    Notification.show("Debes iniciar sesión para completar el pedido")
            .addThemeVariants(NotificationVariant.LUMO_ERROR);
    getUI().ifPresent(ui -> ui.navigate("login"));
    return;
}

```

### CashClosingService

Implementa la conciliación de efectivo al final del día mediante:

* Apertura de cajas con saldos iniciales por método de pago.
* Seguimiento de totales de ventas diarias.
* Cierre de cajas con montos reales contados.
* Cálculo de variaciones entre lo esperado y lo real.

### EstablishmentService

Proporciona acceso de solo lectura a la información del negocio (nombre, dirección, horario) mostrada en la página de aterrizaje y confirmaciones de pedido.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:39-54](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/ProductService.java:214-218](https://www.google.com/search?q=), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:411-417](https://www.google.com/search?q=)

---

## Resumen de Patrones de la Capa de Servicio

### Patrones de Diseño Aplicados

| Patrón | Implementación | Ejemplo |
| --- | --- | --- |
| **Fachada** | Los servicios ocultan la complejidad del repositorio a la UI | Todos los servicios abstraen llamadas al repositorio |
| **DTO** | Convertir entidades a objetos de valor para la capa UI | `ProductDto.fromProduct()`, `OrderDto.fromOrder()` |
| **Estrategia** | Filtrado flexible con parámetros opcionales | `OrderService.filterOrders(OrderFilterDto)` |
| **Fábrica** | Métodos de fábrica estáticos para creación de DTO | `ProductDto.fromProduct()` |
| **Estado de Sesión** | Almacenar datos transitorios en sesión de usuario | `CartService` usando `VaadinSession` |
| **Carga Ansiosa (Eager)** | Forzar inicialización dentro de la transacción | `product.getAllergens().size()` |
| **Composición de Servicios** | Servicios dependen de otros servicios | `OrderService` → `PaymentService`, `ProductService` → `IngredientService` |

### Reglas de Límites de Transacción

1. **Todas las operaciones de escritura usan `@Transactional**`: Asegura atomicidad y rollback automático en excepciones.
2. **Acceso a colección lazy dentro de la transacción**: Forzar inicialización con `.size()` antes de retornar a la UI.
3. **Conversión DTO dentro de la transacción**: Asegura que todos los datos lazy sean cargados antes de cerrar la sesión.
4. **Llamadas servicio-a-servicio heredan transacción**: Llamadas a servicios anidados participan en la transacción del llamador.

### Estrategia de Manejo de Errores

Los servicios lanzan `EntityNotFoundException` cuando las entidades no se encuentran por ID:

[src/main/java/com/foodie/application/service/OrderService.java:286-288](https://www.google.com/search?q=):

```java
public Order getOrderById(Integer orderID) {
    return orderRepository.findById(orderID)
            .orElseThrow(() -> new EntityNotFoundException(
                "Order not found with id: " + orderID));
}

```

Los errores de validación (e.g., cadenas de estado inválidas, rangos de fecha inválidos) lanzan `IllegalArgumentException`:

[src/main/java/com/foodie/application/service/OrderService.java:247-250](https://www.google.com/search?q=):

```java
if (hasDateRange && filter.getStartDate().isAfter(filter.getEndDate())) {
    throw new IllegalArgumentException(
        "Start date cannot be after end date");
}

```

La capa de UI captura estas excepciones y muestra mensajes de error amigables para el usuario vía componentes `Notification` de Vaadin.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:67-89](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/ProductService.java:59-77](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/CartService.java:32-48](https://www.google.com/search?q=)