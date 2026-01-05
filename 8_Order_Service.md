# Servicio de Pedidos (Order Service)

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/domain/Order.java](https://www.google.com/search?q=src/main/java/com/foodie/application/domain/Order.java)
* [src/main/java/com/foodie/application/domain/OrderStatus.java](https://www.google.com/search?q=src/main/java/com/foodie/application/domain/OrderStatus.java)
* [src/main/java/com/foodie/application/dto/OrderDto.java](https://www.google.com/search?q=src/main/java/com/foodie/application/dto/OrderDto.java)
* [src/main/java/com/foodie/application/service/OrderService.java](https://www.google.com/search?q=src/main/java/com/foodie/application/service/OrderService.java)

</details>

## Propósito y Alcance

El **OrderService** es el componente central de lógica de negocio responsable de gestionar todas las operaciones de pedidos en la aplicación Foodie. Maneja la creación de pedidos, gestión de ítems, seguimiento de estado, filtrado y generación de analíticas de ventas. Este servicio actúa como la interfaz principal entre la capa de presentación y la capa de persistencia de pedidos.

Para información sobre la entidad de dominio Order y sus relaciones, ver [Dominio de Pedidos](https://www.google.com/search?q=%233.1). Para componentes de UI que consumen este servicio, ver [UI de Gestión de Pedidos](https://www.google.com/search?q=%235.2.2) y [Seguimiento de Pedidos y Perfil](https://www.google.com/search?q=%235.1.3). Para operaciones del carrito de compras previas a la creación del pedido, ver [Servicio de Carrito](https://www.google.com/search?q=%234.3).

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:1-667](https://www.google.com/search?q=)

---

## Arquitectura del Servicio y Dependencias

### Estructura de la Clase

La clase `OrderService` está anotada con `@Service` y gestiona tres dependencias principales a través de inyección por constructor:

| Dependencia | Tipo | Propósito |
| --- | --- | --- |
| `userRepository` | `UserRepository` | Recupera entidades de usuario al crear/consultar pedidos |
| `orderRepository` | `OrderRepository` | Proporciona acceso a datos para entidades Order |
| `paymentService` | `PaymentService` | Crea y procesa registros de pago |

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:34-54](https://www.google.com/search?q=)

### Diagrama de Dependencias del Servicio

```mermaid
graph TB
    OrderService["OrderService"]
    UserRepository["UserRepository"]
    OrderRepository["OrderRepository"]
    PaymentService["PaymentService"]
    OrderEntity["Entidad Order"]
    OrderDto["OrderDto"]
    OrderFilterDto["OrderFilterDto"]
    SalesStatisticsDto["SalesStatisticsDto"]
    OrderStatus["Enum OrderStatus"]
    ProductList["ProductList"]
    
    OrderService --> UserRepository
    OrderService --> OrderRepository
    OrderService --> PaymentService
    
    OrderService --> OrderEntity
    OrderService --> OrderDto
    OrderService --> OrderFilterDto
    OrderService --> SalesStatisticsDto
    OrderService --> OrderStatus
    
    OrderEntity --> ProductList
    OrderEntity --> OrderStatus
    OrderDto --> OrderEntity

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:34-54](https://www.google.com/search?q=)

---

## Operaciones CRUD Principales

### Creación de Pedidos

El método `addOrder` crea nuevos pedidos con dos firmas sobrecargadas:

**Firma Completa:**

```java
@Transactional
public Integer addOrder(Integer userID, List<ProductListDto> products, 
                       String paymentMethod, String deliveryAddress, String notes)

```

**Firma Simplificada:**

```java
@Transactional
public Integer addOrder(Integer userID, List<ProductListDto> products, 
                       String paymentMethod)

```

El proceso de creación sigue estos pasos:

1. Recupera la entidad `User` por `userID`.
2. Convierte ítems `ProductListDto` a objetos de instantánea (snapshot) `ProductList` usando el patrón builder.
3. Establece `date` a `LocalDate.now()`.
4. Inicializa el estado como `PENDING`.
5. Guarda el pedido para obtener un ID.
6. Crea un registro de `Payment` vía `PaymentService`.
7. Retorna el ID del pedido.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:56-104](https://www.google.com/search?q=)

### Recuperación de Pedidos

| Método | Tipo de Retorno | Descripción |
| --- | --- | --- |
| `getAllOrders()` | `List<Order>` | Recupera todos los pedidos sin filtrar |
| `getOrderById(Integer orderID)` | `Order` | Recupera un pedido específico por ID |
| `getOrdersByUserId(Integer userID)` | `List<Order>` | Recupera todos los pedidos de un usuario específico |
| `getAllOrdersAsDto()` | `List<OrderDto>` | Recupera todos los pedidos como DTOs con inicialización ansiosa (eager) |

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:213-220](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/OrderService.java:280-299](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/OrderService.java:486-506](https://www.google.com/search?q=)

### Eliminación de Pedidos

El método `deleteOrder` proporciona eliminación transaccional:

```java
@Transactional
public void deleteOrder(Integer orderID)

```

Lanza `EntityNotFoundException` si el pedido no existe.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:302-312](https://www.google.com/search?q=)

---

## Sistema de Filtrado de Pedidos

### Filtrado Flexible con OrderFilterDto

El servicio implementa un sistema de filtrado sofisticado a través del método `filterOrders`:

```java
public List<Order> filterOrders(OrderFilterDto filter)

```

#### Combinaciones de Filtros Soportadas

```mermaid
graph TD
    FilterInput["filterOrders(OrderFilterDto)"]
    
    CheckNull{"filter == null?"}
    CheckStatus{"¿Tiene estado?"}
    CheckDateRange{"¿Tiene rango fechas?"}
    
    AllOrders["getAllOrders()"]
    StatusOnly["findByStatus(status)"]
    DateRangeOnly["findByDateRange(start, end)"]
    StatusAndDate["findByStatusAndDateRange(...)"]
    
    FilterInput --> CheckNull
    CheckNull -->|Sí| AllOrders
    CheckNull -->|No| CheckStatus
    
    CheckStatus -->|Sí| CheckDateRange
    CheckStatus -->|No| CheckDateRange
    
    CheckDateRange -->|Estado + Fechas| StatusAndDate
    CheckDateRange -->|Solo Estado| StatusOnly
    CheckDateRange -->|Solo Fechas| DateRangeOnly
    CheckDateRange -->|Ninguno| AllOrders

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:222-277](https://www.google.com/search?q=)

#### Variantes de Métodos de Filtrado

El servicio proporciona múltiples métodos de filtrado para diferentes casos de uso:

| Firma del Método | String/Enum | Caso de Uso |
| --- | --- | --- |
| `getOrdersByStatus(String status)` | String → Enum | Llamadas de capa de presentación |
| `getOrdersByStatus(OrderStatus status)` | Enum | Llamadas internas del servicio |
| `getOrdersByDateRange(LocalDate start, LocalDate end)` | N/A | Consultas basadas en fecha |
| `getOrdersByStatusAndDateRange(String, LocalDate, LocalDate)` | String → Enum | Filtrado combinado desde UI |
| `getOrdersByStatusAndDateRange(OrderStatus, LocalDate, LocalDate)` | Enum | Filtrado combinado interno |

Los métodos basados en String convierten al enum `OrderStatus` y lanzan `IllegalArgumentException` con mensajes útiles listando los estados válidos si la conversión falla.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:315-421](https://www.google.com/search?q=)

### Filtrado Basado en DTO

El método `getFilteredOrders` aplica filtrado en memoria después de la carga ansiosa:

```java
@Transactional
public List<OrderDto> getFilteredOrders(OrderFilterDto filterDto)

```

Este método:

1. Carga todos los pedidos con contexto `@Transactional`.
2. Inicializa ansiosamente las relaciones `items` y `payment` llamando a `.size()` y `.getId()`.
3. Aplica filtros usando Stream API.
4. Convierte a `OrderDto` usando `OrderDto.fromOrder()`.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:508-559](https://www.google.com/search?q=)

---

## Gestión de Estado del Pedido

### Ciclo de Vida del Estado

El enum `OrderStatus` define ocho estados posibles:

```mermaid
stateDiagram-v2
    [*] --> PENDING: "Pedido creado"
    
    PENDING --> CONFIRMED: "Restaurante confirma"
    PENDING --> CANCELLED: "Usuario/admin cancela"
    PENDING --> FAILED: "Pago falla"
    
    CONFIRMED --> PREPARING: "Cocina inicia"
    CONFIRMED --> CANCELLED: "Usuario/admin cancela"
    
    PREPARING --> READY: "Comida preparada"
    
    READY --> ON_THE_WAY: "Reparto inicia"
    READY --> COMPLETED: "Recogida completada"
    
    ON_THE_WAY --> COMPLETED: "Entregado"
    
    COMPLETED --> [*]
    CANCELLED --> [*]
    FAILED --> [*]

```

**Fuentes:** [src/main/java/com/foodie/application/domain/OrderStatus.java:1-51](https://www.google.com/search?q=)

### Métodos de Actualización de Estado

```java
@Transactional
public void updateOrder(Integer orderID, OrderStatus newStatus)

```

Este método:

* Recupera el pedido por ID.
* Establece el nuevo estado.
* Persiste el cambio.
* Lanza `EntityNotFoundException` si el pedido no existe.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:423-436](https://www.google.com/search?q=)

---

## Gestión de Ítems del Pedido

### Operaciones de Ítems

El servicio proporciona métodos para manipular el array JSON `items` dentro de los pedidos:

#### Añadir Ítems

```java
@Transactional
public void addItem(Integer orderID, Integer productId, String productName, 
                   Double price, Integer quantity)

```

Lógica:

* Si el producto existe en el pedido, incrementa la cantidad.
* Si el producto no existe, añade una nueva entrada `ProductList`.
* Usa el patrón `ifPresentOrElse` para lógica condicional.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:107-141](https://www.google.com/search?q=)

#### Actualizar Cantidad

```java
@Transactional
public boolean updateProductQuantity(Integer orderID, Integer productId, 
                                    Double price, String name, Integer newQuantity)

```

Retorna `true` si el producto fue encontrado y actualizado, `false` de lo contrario.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:144-173](https://www.google.com/search?q=)

#### Eliminar Productos

```java
@Transactional
public boolean removeProduct(String orderID, Integer productID)

```

Usa el predicado `removeIf` para eliminar ítems coincidentes de la lista.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:176-194](https://www.google.com/search?q=)

#### Limpiar Todos los Ítems

```java
@Transactional
public void clearItems(Integer orderID)

```

Limpia la lista de ítems completa si existe y no está vacía.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:196-210](https://www.google.com/search?q=)

### Patrón de Almacenamiento de Ítems

Los pedidos usan el **Patrón de Instantánea (Snapshot)** para almacenar ítems:

```mermaid
graph LR
    ProductCatalog["Entidad Product<br/>(catálogo)"]
    ProductList["ProductList<br/>(instantánea en Order)"]
    Order["Entidad Order"]
    
    ProductCatalog -->|"Copia al momento del pedido"| ProductList
    ProductList -->|"Almacenado como JSONB"| Order
    
    Note1["Precisión histórica:<br/>Precio capturado en compra"]
    ProductList -.-> Note1

```

La clase `ProductList` almacena:

* `productId`: Referencia al producto.
* `productName`: Nombre al momento del pedido.
* `price`: Precio al momento del pedido.
* `quantity`: Cantidad pedida.

Esto asegura que los pedidos reflejen precios históricos incluso si el catálogo de productos cambia.

**Fuentes:** [src/main/java/com/foodie/application/domain/Order.java:30-32](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/OrderService.java:72-79](https://www.google.com/search?q=)

---

## Gestión de Detalles del Pedido

### Actualización de Información de Entrega

El servicio proporciona métodos granulares para actualizar metadatos del pedido:

| Método | Parámetros | Propósito |
| --- | --- | --- |
| `updateOrderDetails` | `orderID`, `notes`, `deliveryAddress` | Actualiza ambos campos |
| `updateOrderNotes` | `orderID`, `notes` | Actualiza solo notas |
| `updateDeliveryAddress` | `orderID`, `deliveryAddress` | Actualiza solo dirección |

Todos los métodos están anotados con `@Transactional` y lanzan `EntityNotFoundException` si el pedido no existe.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:438-483](https://www.google.com/search?q=)

---

## Analíticas de Ventas

### Flujo de Generación de Estadísticas

```mermaid
graph TB
    GetStats["getSalesStatisticsByDate()<br/>getSalesStatisticsByProduct()"]
    FilterOrders["Filtro: COMPLETED<br/>pedidos en rango fechas"]
    CreateMap["Crear HashMap<br/>para agregación"]
    IterateOrders["Iterar sobre<br/>pedidos"]
    ProcessItems["Procesar ítems en<br/>cada pedido"]
    Calculate["Calcular:<br/>- cantidad vendida<br/>- ingresos<br/>- conteo pedidos"]
    ComputeAverage["Computar valor<br/>promedio pedido"]
    SortResults["Ordenar resultados:<br/>por fecha DESC o<br/>ingresos DESC"]
    ReturnDto["Retornar Lista de<br/>SalesStatisticsDto"]
    
    GetStats --> FilterOrders
    FilterOrders --> CreateMap
    CreateMap --> IterateOrders
    IterateOrders --> ProcessItems
    ProcessItems --> Calculate
    Calculate --> ComputeAverage
    ComputeAverage --> SortResults
    SortResults --> ReturnDto

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:562-666](https://www.google.com/search?q=)

### Estadísticas Basadas en Fecha

```java
@Transactional
public List<SalesStatisticsDto> getSalesStatisticsByDate(LocalDate startDate, 
                                                         LocalDate endDate)

```

Agrega datos de ventas agrupados por `LocalDate`:

1. Recupera pedidos `COMPLETED` en rango de fechas usando `getOrdersByStatusAndDateRange`.
2. Crea `Map<LocalDate, SalesStatisticsDto>` para agregación.
3. Para cada pedido:
* Itera a través de la lista `items`.
* Acumula `quantitySold` (suma de cantidades).
* Acumula `totalRevenue` (suma de precio × cantidad).
* Incrementa `numberOfOrders`.


4. Calcula `averageOrderValue` = `totalRevenue / numberOfOrders`.
5. Ordena por fecha descendente.
6. Retorna como lista.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:562-613](https://www.google.com/search?q=)

### Estadísticas Basadas en Producto

```java
@Transactional
public List<SalesStatisticsDto> getSalesStatisticsByProduct(LocalDate startDate, 
                                                           LocalDate endDate)

```

Agrega datos de ventas agrupados por producto:

1. Recupera pedidos `COMPLETED` en rango de fechas.
2. Crea `Map<String, SalesStatisticsDto>` donde la clave es `productId + "_" + productName`.
3. Para cada producto en cada pedido:
* Acumula `quantitySold`.
* Acumula `totalRevenue`.
* Incrementa `numberOfOrders` (número de pedidos conteniendo este producto).


4. Calcula `averageOrderValue` por producto.
5. Ordena por `totalRevenue` descendente (identifica los más vendidos).
6. Retorna como lista.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:615-666](https://www.google.com/search?q=)

### Estructura de SalesStatisticsDto

El DTO puede representar tanto estadísticas basadas en fecha como en producto:

| Campo | Tipo | Usado En | Propósito |
| --- | --- | --- | --- |
| `date` | `LocalDate` | Estadísticas fecha | Clave de agrupación para fecha |
| `productId` | `Integer` | Estadísticas producto | Identificador de producto |
| `productName` | `String` | Estadísticas producto | Nombre visible del producto |
| `quantitySold` | `Integer` | Ambos | Unidades totales vendidas |
| `totalRevenue` | `Double` | Ambos | Monto total de ventas |
| `numberOfOrders` | `Integer` | Ambos | Conteo de pedidos |
| `averageOrderValue` | `Double` | Ambos | Métrica computada |

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:577-613](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/OrderService.java:624-666](https://www.google.com/search?q=)

---

## Transformación DTO

### Conversión OrderDto

El servicio proporciona métodos de conversión DTO para consumo de la capa de presentación:

#### Patrón de Carga Ansiosa Manual

```java
@Transactional
public List<OrderDto> getAllOrdersAsDto() {
    List<Order> orders = orderRepository.findAll();
    // Inicializar ansiosamente (eagerly) relaciones dentro de la transacción
    orders.forEach(order -> {
        if (order.getItems() != null) {
            order.getItems().size();  // Dispara carga diferida (lazy loading)
        }
        if (order.getPayment() != null) {
            order.getPayment().getId();  // Dispara carga diferida (lazy loading)
        }
    });
    return orders.stream()
            .map(OrderDto::fromOrder)
            .collect(Collectors.toList());
}

```

Este patrón previene `LazyInitializationException` al:

1. Ejecutar dentro del contexto `@Transactional`.
2. Tocar colecciones/referencias lazy antes de que cierre la transacción.
3. Convertir a DTOs mientras la sesión de Hibernate está activa.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:486-506](https://www.google.com/search?q=)

### Estructura de OrderDto

La clase `OrderDto` contiene:

```mermaid
classDiagram
    class OrderDto {
        +Integer id
        +String username
        +LocalDate date
        +OrderStatus status
        +Double totalAmount
        +List~ProductListDto~ items
        +PaymentDto payment
        +String notes
        +String deliveryAddress
        +fromOrder(Order) OrderDto$
    }
    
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
    
    OrderDto ..> Order : "convierte desde"

```

El método de fábrica estático `OrderDto.fromOrder(Order order)` realiza la transformación, extrayendo `username` de la relación `User` y convirtiendo colecciones anidadas a DTOs.

**Fuentes:** [src/main/java/com/foodie/application/dto/OrderDto.java:1-53](https://www.google.com/search?q=)

---

## Gestión de Transacciones

### Métodos Transaccionales

El servicio usa la anotación `@Transactional` para operaciones que modifican estado:

| Categoría de Método | ¿Transaccional? | Justificación |
| --- | --- | --- |
| Creación de pedido (`addOrder`) | Sí | Crea Pedido + Pago atómicamente |
| Gestión de ítems (`addItem`, `updateProductQuantity`, etc.) | Sí | Modifica colección de ítems del pedido |
| Actualización de estado (`updateOrder`, `updateOrderDetails`) | Sí | Modifica campos del pedido |
| Eliminación (`deleteOrder`) | Sí | Elimina pedido de la base de datos |
| Recuperación DTO (`getAllOrdersAsDto`, `getFilteredOrders`) | Sí | Previene LazyInitializationException |
| Generación de estadísticas | Sí | Accede colecciones lazy en pedidos |
| Consultas solo lectura (`getOrderById`, `filterOrders`) | No | Sin modificación de estado |

### Ejemplo de Límites de Transacción

```mermaid
sequenceDiagram
    participant UI as "Capa UI"
    participant OS as "OrderService"
    participant OR as "OrderRepository"
    participant UR as "UserRepository"
    participant PS as "PaymentService"
    participant DB as "Base de Datos"
    
    UI->>OS: "addOrder(userID, products, method)"
    activate OS
    Note over OS: "Inicia @Transactional"
    
    OS->>UR: "findById(userID)"
    UR->>DB: "SELECT user"
    DB-->>UR: "Entidad User"
    UR-->>OS: "User"
    
    OS->>OR: "save(order)"
    OR->>DB: "INSERT order"
    DB-->>OR: "Order con ID"
    OR-->>OS: "Order guardado"
    
    OS->>PS: "createPayment(order, method)"
    PS->>DB: "INSERT payment"
    DB-->>PS: "Entidad Payment"
    PS-->>OS: "Payment"
    
    Note over OS: "Commit @Transactional"
    deactivate OS
    OS-->>UI: "ID del Pedido"

```

Todas las operaciones de base de datos dentro del límite de la transacción se confirman (commit) o revierten (rollback) atómicamente.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:67-89](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/OrderService.java:119-141](https://www.google.com/search?q=)

---

## Manejo de Errores

El servicio lanza excepciones específicas para condiciones de error:

| Tipo de Excepción | Lanzada Cuando | Métodos |
| --- | --- | --- |
| `EntityNotFoundException` | Pedido no encontrado por ID | `getOrderById`, `deleteOrder`, `updateOrder`, `addItem`, etc. |
| `EntityNotFoundException` | Usuario no encontrado por ID | `addOrder` |
| `IllegalArgumentException` | Cadena de estado inválida | `getOrdersByStatus`, `filterOrders` |
| `IllegalArgumentException` | Fecha inicio posterior a fecha fin | `getOrdersByDateRange`, `filterOrders` |

Los mensajes de excepción incluyen contexto útil, tal como listar valores `OrderStatus` válidos cuando se proporciona un estado inválido.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:121-122](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/OrderService.java:247-260](https://www.google.com/search?q=), [src/main/java/com/foodie/application/service/OrderService.java:328-336](https://www.google.com/search?q=)

---

## Puntos de Integración

### Consumido Por (Capa de Presentación)

* `CheckoutView`: Llama a `addOrder` para finalizar pedidos de clientes.
* `MyOrdersView`: Llama a `getOrdersByUserId` y `getOrderById` para seguimiento de pedidos.
* `OrderManagementComponent`: Usa métodos de filtrado y actualizaciones de estado.
* `SalesStatisticsComponent`: Consume `getSalesStatisticsByDate` y `getSalesStatisticsByProduct`.
* `PaymentGatewayComponent`: Puede interactuar con pedidos durante el procesamiento de pagos.

### Consume (Dependencias)

* `UserRepository`: Para búsqueda de usuarios durante la creación de pedidos.
* `OrderRepository`: Para todas las operaciones de persistencia de pedidos.
* `PaymentService`: Para crear y gestionar registros de pago.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:34-54](https://www.google.com/search?q=)