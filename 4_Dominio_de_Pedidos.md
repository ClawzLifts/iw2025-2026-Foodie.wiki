# Dominio de Pedidos

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página wiki:

- [src/main/java/com/foodie/application/domain/Order.java](src/main/java/com/foodie/application/domain/Order.java)
- [src/main/java/com/foodie/application/domain/OrderStatus.java](src/main/java/com/foodie/application/domain/OrderStatus.java)
- [src/main/java/com/foodie/application/dto/OrderDto.java](src/main/java/com/foodie/application/dto/OrderDto.java)
- [src/main/java/com/foodie/application/service/OrderService.java](src/main/java/com/foodie/application/service/OrderService.java)

</details>

## Propósito y Alcance

Este documento describe el dominio de Pedidos en la aplicación Foodie, incluyendo la estructura de la entidad `Order`, el patrón de snapshot `ProductList` para el almacenamiento de ítems, el ciclo de vida de `OrderStatus` y las operaciones de la capa de servicios para la gestión de pedidos.

Para información sobre el procesamiento de pagos, consulta [[Servicios de Apoyo|12_Supporting_Services]]. Para los componentes de UI de rastreo de pedidos, consulta [[Seguimiento de Pedidos y Perfil|17_Order_Tracking_and_Profile]]. Para funciones administrativas de gestión de pedidos, consulta [[UI de Gestión de Pedidos|20_Order_Management_UI]].

---

## Estructura de la Entidad `Order`

La entidad `Order` representa la transacción de un cliente y actúa como raíz del agregado para la gestión de pedidos. Está definida en [src/main/java/com/foodie/application/domain/Order.java:13-54]() usando anotaciones JPA y Lombok para reducir código repetitivo.

### Campos de la Entidad

| Campo             | Tipo                | Restricciones            | Descripción                               |
| ----------------- | ------------------- | ------------------------ | ----------------------------------------- |
| `id`              | `Integer`           | PK, Auto-generado        | Identificador único del pedido            |
| `user`            | `User`              | Many-to-One, Obligatorio | Cliente que realizó el pedido             |
| `items`           | `List<ProductList>` | Columna JSONB            | Instantánea de los productos pedidos      |
| `payment`         | `Payment`           | One-to-One, Cascade ALL  | Registro de pago asociado                 |
| `date`            | `LocalDate`         | Obligatorio              | Fecha de creación del pedido              |
| `status`          | `OrderStatus`       | Obligatorio              | Estado actual del pedido                  |
| `notes`           | `String`            | Opcional                 | Observaciones o instrucciones del cliente |
| `deliveryAddress` | `String`            | Opcional                 | Dirección de entrega del pedido           |

### Diagrama de Relaciones

```mermaid
erDiagram
    Order ||--|| User : "belongs to"
    Order ||--|| Payment : "has payment"
    Order ||--o{ ProductList : "contains (JSON)"
    Order ||--|| OrderStatus : "has status"

    Order {
        Integer id PK
        Integer user_id FK
        Integer payment_id FK
        jsonb items
        LocalDate date
        OrderStatus status
        String notes
        String deliveryAddress
    }

    User {
        Integer id PK
        String username
    }

    Payment {
        Integer id PK
        PaymentMethod method
        Double amount
        PaymentStatus status
    }

    ProductList {
        Integer productId
        String productName
        Double price
        Integer quantity
    }

    OrderStatus {
        PENDING
        CONFIRMED
        PREPARING
        READY
        ON_THE_WAY
        COMPLETED
        CANCELLED
        FAILED
    }
```

**Sources:** [src/main/java/com/foodie/application/domain/Order.java:13-54]()

---

## Patrón Snapshot de `ProductList`

La entidad `Order` almacena sus items como un array JSON en una columna JSONB de PostgreSQL, implementando un patrón snapshot. Esta decisión de diseño garantiza precisión histórica y desacopla los pedidos de cambios en el catálogo de productos.

### ¿Por qué almacenar en JSONB?

Los ítems se almacenan como JSONB en lugar de usar una tabla de unión tradicional por las siguientes razones:

1. **Precisión histórica**: Nombres, precios y detalles del producto en el momento de la compra se preservan aunque el catálogo cambie posteriormente.
2. **Desnormalización**: Mejora el rendimiento de las consultas para recuperación de pedidos.
3. **Inmutabilidad**: Una vez creado, el snapshot del producto permanece sin cambios.
4. **Flexibilidad**: Permite almacenar datos de producto incluso si los productos son eliminados del catálogo.

### Estructura de `ProductList`

```mermaid
classDiagram
    class Order {
        +Integer id
        +List~ProductList~ items
        +LocalDate date
        +OrderStatus status
    }

    class ProductList {
        +Integer productId
        +String productName
        +Double price
        +Integer quantity
    }

    Order "1" --> "*" ProductList : contiene (JSONB)

    note for ProductList "Almacenado como array JSONB\nSnapshot inmutable\nNo es una tabla separada"
```

La anotación JSONB se aplica en [src/main/java/com/foodie/application/domain/Order.java:30-32]():

```
@JdbcTypeCode(SqlTypes.JSON)
@Column(columnDefinition = "jsonb")
private List<ProductList> items = new ArrayList<>();
```

### Creación de ítems en `OrderService`

Cuando se crean pedidos, los objetos `ProductListDto` se transforman en objetos valor `ProductList` y se almacenan como JSON en [src/main/java/com/foodie/application/service/OrderService.java:72-79]():

```
List<ProductList> productList = products.stream().map(productDto ->
    ProductList.builder()
        .productId(productDto.getProductId())
        .productName(productDto.getProductName())
        .price(productDto.getPrice())
        .quantity(productDto.getQuantity())
        .build()
).toList();
```

**Fuentes:** [src/main/java/com/foodie/application/domain/Order.java:30-32](), [src/main/java/com/foodie/application/service/OrderService.java:72-79]()

---

## OrderStatus Lifecycle

The `OrderStatus` enum defines eight possible states for an order, representing its progression from creation through completion or cancellation. The enum is defined at [src/main/java/com/foodie/application/domain/OrderStatus.java:1-51]().

### Status Definitions

| Status       | Description                               | Typical Next Status         |
| ------------ | ----------------------------------------- | --------------------------- |
| `PENDING`    | Order created but not yet confirmed       | `CONFIRMED` or `CANCELLED`  |
| `CONFIRMED`  | Order confirmed and awaiting preparation  | `PREPARING`                 |
| `PREPARING`  | Order being prepared by kitchen           | `READY`                     |
| `READY`      | Order ready for pickup or delivery        | `ON_THE_WAY` or `COMPLETED` |
| `ON_THE_WAY` | Order in transit to customer              | `COMPLETED`                 |
| `COMPLETED`  | Order successfully delivered or picked up | Terminal state              |
| `CANCELLED`  | Order cancelled by customer or restaurant | Terminal state              |
| `FAILED`     | Order encountered issues                  | Terminal state              |

### State Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> PENDING : Order Created

    PENDING --> CONFIRMED : Admin Confirms
    PENDING --> CANCELLED : Customer/Admin Cancels
    PENDING --> FAILED : Payment/System Issues

    CONFIRMED --> PREPARING : Kitchen Starts
    CONFIRMED --> CANCELLED : Customer Cancels

    PREPARING --> READY : Kitchen Completes
    PREPARING --> CANCELLED : Issues Arise

    READY --> ON_THE_WAY : Delivery Started
    READY --> COMPLETED : Pickup Completed

    ON_THE_WAY --> COMPLETED : Delivery Completed
    ON_THE_WAY --> FAILED : Delivery Issues

    COMPLETED --> [*]
    CANCELLED --> [*]
    FAILED --> [*]
```

### Status Updates in OrderService

Order status is updated via the `updateOrder` method at [src/main/java/com/foodie/application/service/OrderService.java:430-436]():

```
@Transactional
public void updateOrder(Integer orderID, OrderStatus newStatus) {
    Order order = orderRepository.findById(orderID)
        .orElseThrow(() -> new EntityNotFoundException("Order not found with id: " + orderID));
    order.setStatus(newStatus);
    orderRepository.save(order);
}
```

**Sources:** [src/main/java/com/foodie/application/domain/OrderStatus.java:1-51](), [src/main/java/com/foodie/application/service/OrderService.java:430-436]()

---

## Transformación a `OrderDto`

La clase `OrderDto` actúa como Data Transfer Object para exponer información de pedidos a la capa de presentación sin revelar la estructura interna del dominio. Está definida en [src/main/java/com/foodie/application/dto/OrderDto.java:1-53]().

### Estructura y propósito del DTO

```mermaid
classDiagram
    class Order {
        +Integer id
        +User user
        +List~ProductList~ items
        +Payment payment
        +LocalDate date
        +OrderStatus status
        +String notes
        +String deliveryAddress
    }

    class OrderDto {
        +Integer id
        +String username
        +List~ProductListDto~ items
        +PaymentDto payment
        +LocalDate date
        +OrderStatus status
        +String notes
        +String deliveryAddress
        +Double totalAmount
        +fromOrder(Order) OrderDto$
    }

    class ProductListDto {
        +Integer productId
        +String productName
        +Double price
        +Integer quantity
        +fromProductList(ProductList) ProductListDto$
    }

    class PaymentDto {
        +Integer id
        +PaymentMethod method
        +Double amount
        +PaymentStatus status
        +fromPayment(Payment) PaymentDto$
    }

    Order ..> OrderDto : se transforma a
    OrderDto --> ProductListDto : contiene
    OrderDto --> PaymentDto : contiene
```

### Lógica de transformación

El método fábrica estático `fromOrder` convierte entidades de dominio a DTOs en [src/main/java/com/foodie/application/dto/OrderDto.java:38-51]():

```
public static OrderDto fromOrder(Order order) {
    return OrderDto.builder()
        .id(order.getId())
        .username(order.getUser().getUsername())
        .date(order.getDate())
        .status(order.getStatus())
        .items(order.getItems().stream()
            .map(ProductListDto::fromProductList)
            .collect(Collectors.toList()))
        .payment(order.getPayment() != null ? PaymentDto.fromPayment(order.getPayment()) : null)
        .notes(order.getNotes())
        .deliveryAddress(order.getDeliveryAddress())
        .build();
}
```

Transformaciones clave:

- **Objeto User** → `username` (desnormalización)
- **Colección ProductList** → colección `ProductListDto` (transformación anidada)
- **Entidad Payment** → `PaymentDto` (con null-safety)
- Mapeo directo de campos primitivos y enums

**Fuentes:** [src/main/java/com/foodie/application/dto/OrderDto.java:1-53](), [src/main/java/com/foodie/application/dto/OrderDto.java:38-51]()

---

## Integración de Pagos

Cada `Order` tiene una relación uno-a-uno con una entidad `Payment`, establecida durante la creación del pedido. La relación utiliza operaciones de cascade para asegurar que los registros de pago se gestionen junto con sus pedidos.

### Flujo de creación Order-Payment

```mermaid
sequenceDiagram
    participant Client
    participant OrderService
    participant OrderRepository
    participant PaymentService
    participant DB

    Client->>OrderService: addOrder(userID, products, paymentMethod, address, notes)

    OrderService->>OrderService: Crear nueva entidad Order
    OrderService->>OrderService: Establecer user, items, date, status=PENDING
    OrderService->>OrderRepository: save(order)
    OrderRepository->>DB: INSERT INTO orders
    DB-->>OrderRepository: order con ID generado
    OrderRepository-->>OrderService: order persistido

    OrderService->>PaymentService: createPayment(order, paymentMethod)
    PaymentService->>DB: INSERT INTO payments
    DB-->>PaymentService: registro de payment
    PaymentService-->>OrderService: entidad payment

    OrderService->>OrderService: order.setPayment(payment)
    OrderService-->>Client: return order ID
```

El pago se crea después de que el pedido se persista en [src/main/java/com/foodie/application/service/OrderService.java:85-86]():

```
newOrder = orderRepository.save(newOrder);
newOrder.setPayment(paymentService.createPayment(newOrder, paymentMethod));
```

Este proceso en dos pasos garantiza:

1. El pedido existe con un ID generado antes de la creación del pago
2. El pago puede referenciar el ID del pedido
3. Las operaciones de cascade gestionan actualizaciones posteriores

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:67-89](), [src/main/java/com/foodie/application/domain/Order.java:34-36]()

---

## Operaciones en `OrderService`

La clase `OrderService` en [src/main/java/com/foodie/application/service/OrderService.java:1-667]() provee la lógica de negocio completa para la gestión de pedidos, organizada en varias categorías funcionales.

### Operaciones CRUD

```mermaid
classDiagram
    class OrderService {
        -UserRepository userRepository
        -OrderRepository orderRepository
        -PaymentService paymentService

        +addOrder(userID, products, paymentMethod, deliveryAddress, notes) Integer
        +addOrder(userID, products, paymentMethod) Integer
        +getOrderById(orderID) Order
        +getOrdersByUserId(userID) List~Order~
        +getAllOrders() List~Order~
        +updateOrder(orderID, newStatus) void
        +updateOrderDetails(orderID, notes, deliveryAddress) void
        +updateOrderNotes(orderID, notes) void
        +updateDeliveryAddress(orderID, deliveryAddress) void
        +deleteOrder(orderID) void
    }
```

#### Creación de Pedido

El método principal `addOrder` en [src/main/java/com/foodie/application/service/OrderService.java:67-89]() crea pedidos con los siguientes pasos:

1. Obtener el usuario por ID desde `UserRepository`
2. Transformar `ProductListDto` a objetos valor `ProductList`
3. Establecer la fecha del pedido a la fecha actual
4. Establecer el estado inicial a `PENDING`
5. Establecer dirección de entrega y notas
6. Persistir el pedido en la base de datos
7. Crear el pago asociado vía `PaymentService`
8. Devolver el ID generado del pedido

#### Recuperación de Pedidos

Varios métodos de recuperación soportan distintos patrones de acceso:

| Método              | Parámetros        | Tipo de retorno | Propósito                 |
| ------------------- | ----------------- | --------------- | ------------------------- |
| `getOrderById`      | `Integer orderID` | `Order`         | Recuperar un pedido       |
| `getOrdersByUserId` | `Integer userID`  | `List<Order>`   | Historial de usuario      |
| `getAllOrders`      | Ninguno           | `List<Order>`   | Todos los pedidos (admin) |

#### Order Updates

The service provides granular update methods:

- **Status Update**: [src/main/java/com/foodie/application/service/OrderService.java:430-436]() - Updates order status for workflow progression
- **Order Details**: [src/main/java/com/foodie/application/service/OrderService.java:446-453]() - Updates both notes and delivery address
- **Notes Only**: [src/main/java/com/foodie/application/service/OrderService.java:462-468]() - Updates customer notes
- **Delivery Address**: [src/main/java/com/foodie/application/service/OrderService.java:477-483]() - Updates delivery address

**Sources:** [src/main/java/com/foodie/application/service/OrderService.java:67-89](), [src/main/java/com/foodie/application/service/OrderService.java:286-289](), [src/main/java/com/foodie/application/service/OrderService.java:297-299](), [src/main/java/com/foodie/application/service/OrderService.java:218-220](), [src/main/java/com/foodie/application/service/OrderService.java:430-483]()

---

## Order Filtering and Querying

The `OrderService` implements flexible filtering capabilities to support both customer and administrative needs. Filtering is performed at the database level for optimal performance.

### Filtering Methods Overview

```mermaid
graph TB
    filterOrders["filterOrders(OrderFilterDto)"]
    getOrdersByStatus1["getOrdersByStatus(String)"]
    getOrdersByStatus2["getOrdersByStatus(OrderStatus)"]
    getOrdersByDateRange["getOrdersByDateRange(startDate, endDate)"]
    getOrdersByStatusAndDateRange1["getOrdersByStatusAndDateRange(String, startDate, endDate)"]
    getOrdersByStatusAndDateRange2["getOrdersByStatusAndDateRange(OrderStatus, startDate, endDate)"]

    OrderRepository[(OrderRepository)]

    filterOrders --> OrderRepository
    getOrdersByStatus1 --> getOrdersByStatus2
    getOrdersByStatus2 --> OrderRepository
    getOrdersByDateRange --> OrderRepository
    getOrdersByStatusAndDateRange1 --> getOrdersByStatusAndDateRange2
    getOrdersByStatusAndDateRange2 --> OrderRepository

    UI[UI Layer] --> filterOrders
    UI --> getOrdersByStatus1
    UI --> getOrdersByStatusAndDateRange1

    ServiceLayer[Other Services] --> getOrdersByStatus2
    ServiceLayer --> getOrdersByStatusAndDateRange2
```

### Filter Combinations

The `filterOrders` method at [src/main/java/com/foodie/application/service/OrderService.java:239-277]() accepts an `OrderFilterDto` with optional parameters, supporting these combinations:

| Status   | Date Range | Behavior                             |
| -------- | ---------- | ------------------------------------ |
| Provided | Provided   | Filter by both status and date range |
| Provided | Null       | Filter by status only                |
| Null     | Provided   | Filter by date range only            |
| Null     | Null       | Return all orders                    |

### Filter Decision Logic

```mermaid
flowchart TD
    Start["filterOrders(OrderFilterDto)"]
    CheckNull{"filter == null?"}

    CheckStatus{"hasStatus?"}
    CheckDateRange{"hasDateRange?"}

    ValidateDates["Validate dates"]
    ConvertStatus["Convert status string to enum"]

    BothFilters["findByStatusAndDateRange"]
    StatusOnly["findByStatus"]
    DateOnly["findByDateRange"]
    AllOrders["findAll"]

    Start --> CheckNull
    CheckNull -->|Yes| AllOrders
    CheckNull -->|No| CheckStatus

    CheckStatus -->|Yes| ConvertStatus
    CheckStatus -->|No| CheckDateRange

    ConvertStatus --> CheckDateRange

    CheckDateRange -->|Yes| ValidateDates
    CheckDateRange -->|No| StatusOnly

    ValidateDates --> BothFilters
```

### Status Filtering with String Overloading

The service provides two overloaded methods for status filtering:

1. **String-based** at [src/main/java/com/foodie/application/service/OrderService.java:328-336]() - Accepts status as string, converts to enum, suitable for UI layer
2. **Enum-based** at [src/main/java/com/foodie/application/service/OrderService.java:349-351]() - Accepts `OrderStatus` enum directly, suitable for service-to-service calls

This pattern bridges the presentation layer (string-based) with the domain layer (enum-based).

**Sources:** [src/main/java/com/foodie/application/service/OrderService.java:239-277](), [src/main/java/com/foodie/application/service/OrderService.java:328-336](), [src/main/java/com/foodie/application/service/OrderService.java:349-351](), [src/main/java/com/foodie/application/service/OrderService.java:365-371](), [src/main/java/com/foodie/application/service/OrderService.java:387-421]()

---

## DTO Conversion with Lazy Loading

The service provides transactional methods for converting entities to DTOs, ensuring proper initialization of lazy-loaded relationships.

### Lazy Loading Issue and Solution

JPA entities use lazy loading for performance. When entities are accessed outside a transaction context, lazy collections throw `LazyInitializationException`. The service solves this by eagerly initializing relationships within transactions.

```mermaid
sequenceDiagram
    participant Controller as Vaadin UI
    participant Service as OrderService
    participant Repo as OrderRepository
    participant Hibernate as Hibernate Session

    Controller->>Service: getAllOrdersAsDto()
    activate Service
    Note over Service: @Transactional begins

    Service->>Repo: findAll()
    Repo->>Hibernate: SELECT orders
    Hibernate-->>Repo: List<Order> (with lazy proxies)
    Repo-->>Service: orders

    loop For each order
        Service->>Service: order.getItems().size()
        Note over Service: Force initialization of items
        Service->>Service: order.getPayment().getId()
        Note over Service: Force initialization of payment
    end

    Service->>Service: Convert to DTOs
    Note over Service: @Transactional commits
    deactivate Service

    Service-->>Controller: List<OrderDto> (fully initialized)
```

### DTO Conversion Methods

#### getAllOrdersAsDto

At [src/main/java/com/foodie/application/service/OrderService.java:491-506](), this method:

1. Fetches all orders within transaction
2. Eagerly initializes `items` collection via `size()` call
3. Eagerly initializes `payment` relationship via `getId()` call
4. Transforms entities to DTOs using `OrderDto.fromOrder()`
5. Returns fully initialized DTOs outside transaction context

#### getFilteredOrders

At [src/main/java/com/foodie/application/service/OrderService.java:515-559](), this method performs in-memory filtering after eager initialization. It:

1. Fetches all orders and initializes relationships
2. Applies stream filters for status matching
3. Applies stream filters for date range (start date and end date)
4. Transforms matching entities to DTOs

**Sources:** [src/main/java/com/foodie/application/service/OrderService.java:491-506](), [src/main/java/com/foodie/application/service/OrderService.java:515-559]()

---

## Sales Statistics Generation

The `OrderService` provides analytics capabilities by aggregating completed orders to generate sales statistics, supporting both time-based and product-based views.

### Statistics Architecture

```mermaid
graph TB
    subgraph "OrderService Statistics Methods"
        DateStats["getSalesStatisticsByDate(startDate, endDate)"]
        ProductStats["getSalesStatisticsByProduct(startDate, endDate)"]
    end

    subgraph "Data Flow"
        FilterCompleted["Filter COMPLETED orders in date range"]
        DateAggregation["Aggregate by LocalDate"]
        ProductAggregation["Aggregate by Product ID + Name"]
        BuildDTO["Build SalesStatisticsDto"]
    end

    subgraph "Repository Layer"
        OrderRepo["OrderRepository"]
        StatusDateQuery["findByStatusAndDateRange(COMPLETED, start, end)"]
    end

    DateStats --> FilterCompleted
    ProductStats --> FilterCompleted

    FilterCompleted --> StatusDateQuery
    StatusDateQuery --> OrderRepo
    OrderRepo --> DateAggregation
    OrderRepo --> ProductAggregation

    DateAggregation --> BuildDTO
    ProductAggregation --> BuildDTO
```

### Sales Statistics by Date

The method at [src/main/java/com/foodie/application/service/OrderService.java:569-613]() generates time-series statistics:

**Aggregation Process:**

1. Retrieve all completed orders in date range
2. Group orders by `order.getDate()`
3. For each date, accumulate:
   - `quantitySold` - Total quantity of all items
   - `totalRevenue` - Sum of (price × quantity) for all items
   - `numberOfOrders` - Count of orders
4. Calculate `averageOrderValue` = totalRevenue / numberOfOrders
5. Sort by date descending

**Output:** `List<SalesStatisticsDto>` with date-based aggregation

### Sales Statistics by Product

The method at [src/main/java/com/foodie/application/service/OrderService.java:623-666]() generates product performance statistics:

**Aggregation Process:**

1. Retrieve all completed orders in date range
2. Group by product key (productId + "\_" + productName)
3. For each product, accumulate:
   - `quantitySold` - Total quantity sold
   - `totalRevenue` - Sum of (price × quantity)
   - `numberOfOrders` - Number of orders containing this product
4. Calculate `averageOrderValue` = totalRevenue / numberOfOrders
5. Sort by totalRevenue descending (best sellers first)

**Output:** `List<SalesStatisticsDto>` with product-based aggregation

### Statistics Data Structure

The `SalesStatisticsDto` supports both aggregation types:

| Field               | Type        | Date-Based               | Product-Based              |
| ------------------- | ----------- | ------------------------ | -------------------------- |
| `date`              | `LocalDate` | Aggregation key          | Not used                   |
| `productId`         | `Integer`   | Not used                 | Product identifier         |
| `productName`       | `String`    | Not used                 | Aggregation key            |
| `quantitySold`      | `Integer`   | Total items sold on date | Total units sold           |
| `totalRevenue`      | `Double`    | Revenue for date         | Revenue for product        |
| `numberOfOrders`    | `Integer`   | Orders on date           | Orders containing product  |
| `averageOrderValue` | `Double`    | Avg per order on date    | Avg per order with product |

**Sources:** [src/main/java/com/foodie/application/service/OrderService.java:569-613](), [src/main/java/com/foodie/application/service/OrderService.java:623-666]()

---

## Item Management Operations

Although orders use a JSONB snapshot pattern, the `OrderService` provides methods for modifying order items post-creation. These are primarily used for order editing before finalization.

### Item Operation Methods

```mermaid
classDiagram
    class OrderService {
        +addItem(orderID, productId, name, price, quantity)
        +updateProductQuantity(orderID, productId, price, name, newQuantity) boolean
        +removeProduct(orderID, productID) boolean
        +clearItems(orderID)
    }

    class Order {
        +List~ProductList~ items
    }

    class ProductList {
        +Integer productId
        +String productName
        +Double price
        +Integer quantity
    }

    OrderService ..> Order : modifies
    Order *-- ProductList : contains
```

### Add Item Logic

At [src/main/java/com/foodie/application/service/OrderService.java:119-141](), the `addItem` method:

1. Retrieves order by ID
2. Initializes items list if null
3. Searches for existing item with same `productId`
4. If found: increments existing item's quantity
5. If not found: creates new `ProductList` and adds to items

This implements an upsert pattern on the JSON array.

### Update Quantity Logic

At [src/main/java/com/foodie/application/service/OrderService.java:155-173](), the `updateProductQuantity` method:

1. Retrieves order by ID
2. Returns false if items list is null or empty
3. Searches for item with matching `productId`
4. Updates quantity if found, returns true
5. Returns false if item not found

### Remove Product Logic

At [src/main/java/com/foodie/application/service/OrderService.java:184-194](), the `removeProduct` method:

1. Retrieves order by ID (accepts String, converts to Integer)
2. Returns false if items list is null or empty
3. Uses `removeIf` predicate to remove item with matching `productId`
4. Returns true if item was removed, false otherwise

### Clear Items Logic

At [src/main/java/com/foodie/application/service/OrderService.java:203-210](), the `clearItems` method:

1. Retrieves order by ID
2. Checks if items list is not null and not empty
3. Calls `clear()` on the items collection

All item modification methods are annotated with `@Transactional` to ensure atomic updates to the JSONB column.

**Sources:** [src/main/java/com/foodie/application/service/OrderService.java:119-141](), [src/main/java/com/foodie/application/service/OrderService.java:155-173](), [src/main/java/com/foodie/application/service/OrderService.java:184-194](), [src/main/java/com/foodie/application/service/OrderService.java:203-210]()

---

## Transaction Management

All mutating operations in `OrderService` use Spring's `@Transactional` annotation to ensure data consistency and proper JPA session management.

### Transactional Methods

| Method Category    | Annotation Location                      | Purpose                                         |
| ------------------ | ---------------------------------------- | ----------------------------------------------- |
| Order Creation     | [OrderService.java:67]()                 | Ensure order and payment are created atomically |
| Item Modifications | [OrderService.java:119, 155, 184, 203]() | Ensure JSONB updates are atomic                 |
| Order Updates      | [OrderService.java:430, 446, 462, 477]() | Ensure status and detail updates are persisted  |
| Order Deletion     | [OrderService.java:307]()                | Ensure cascade operations complete              |
| DTO Conversions    | [OrderService.java:491, 515, 569, 623]() | Keep Hibernate session open for lazy loading    |

### Transaction Boundary Example

```mermaid
sequenceDiagram
    participant Client
    participant OrderService
    participant EntityManager
    participant Database

    Client->>OrderService: updateOrder(orderID, newStatus)
    activate OrderService
    Note over OrderService: @Transactional begins

    OrderService->>EntityManager: findById(orderID)
    EntityManager->>Database: SELECT order WHERE id = ?
    Database-->>EntityManager: Order entity
    EntityManager-->>OrderService: Managed Order

    OrderService->>OrderService: order.setStatus(newStatus)
    Note over OrderService: Entity state changed

    OrderService->>EntityManager: save(order)
    Note over EntityManager: Dirty checking

    Note over OrderService: @Transactional commits
    EntityManager->>Database: UPDATE orders SET status = ? WHERE id = ?
    Database-->>EntityManager: Success

    deactivate OrderService
    OrderService-->>Client: void (success)
```

The transaction ensures:

1. Entity retrieval and modification occur in same persistence context
2. Changes are flushed to database before transaction completion
3. Rollback occurs if any exception is thrown
4. Lazy-loaded collections remain accessible within transaction scope

**Sources:** [src/main/java/com/foodie/application/service/OrderService.java:67](), [src/main/java/com/foodie/application/service/OrderService.java:119](), [src/main/java/com/foodie/application/service/OrderService.java:430](), [src/main/java/com/foodie/application/service/OrderService.java:491]()