# Flujo de Cumplimiento de Pedido

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/domain/Order.java](src/main/java/com/foodie/application/domain/Order.java)
* [src/main/java/com/foodie/application/domain/OrderStatus.java](src/main/java/com/foodie/application/domain/OrderStatus.java)
* [src/main/java/com/foodie/application/dto/OrderDto.java](src/main/java/com/foodie/application/dto/OrderDto.java)
* [src/main/java/com/foodie/application/service/OrderService.java](src/main/java/com/foodie/application/service/OrderService.java)
* [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java](src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java)
* [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java](src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java)

</details>

## Propósito y Alcance

Este documento describe el flujo de trabajo de cumplimiento de pedidos desde la confirmación del pedido hasta la entrega y finalización. Cubre el ciclo de vida del estado del pedido, interfaces administrativas para gestión de pedidos, reglas de transición de estado, y la integración entre la capa de presentación y la capa de servicio para operaciones de cumplimiento.

Para información sobre el proceso inicial de pedido del cliente (navegación, gestión del carrito, checkout), ver [Flujo de Pedido del Cliente](%237.1). Para operaciones administrativas más allá del cumplimiento de pedidos (gestión de productos, operaciones de caja), ver [Operaciones Administrativas](%237.3).

---

## Ciclo de Vida del Estado del Pedido

La aplicación Foodie implementa una máquina de estados para la progresión del pedido a través de ocho estados distintos definidos en el enum `OrderStatus`. Cada estado representa una etapa específica en la tubería de cumplimiento.

### Máquina de Estados de Estado

```mermaid
stateDiagram-v2
    [*] --> PENDING: "Pedido creado vía CheckoutView"
    
    PENDING --> CONFIRMED: "Admin confirma pedido"
    PENDING --> CANCELLED: "Cliente/Admin cancela"
    PENDING --> FAILED: "Fallo en pago"
    
    CONFIRMED --> PREPARING: "Cocina inicia preparación"
    CONFIRMED --> CANCELLED: "Admin cancela"
    
    PREPARING --> READY: "Pedido listo para retiro/entrega"
    PREPARING --> CANCELLED: "Admin cancela"
    
    READY --> ON_THE_WAY: "Entrega iniciada"
    READY --> COMPLETED: "Cliente recoge"
    READY --> CANCELLED: "Admin cancela"
    
    ON_THE_WAY --> COMPLETED: "Entrega confirmada"
    ON_THE_WAY --> FAILED: "Fallo en entrega"
    
    COMPLETED --> [*]: "Pedido archivado"
    CANCELLED --> [*]: "Pedido archivado"
    FAILED --> [*]: "Pedido archivado"

```

**Fuentes:** [src/main/java/com/foodie/application/domain/OrderStatus.java:1-51]()

### Definiciones de Estado

| Estado | Descripción | Transiciones Permitidas | Código de Color Visual |
| --- | --- | --- | --- |
| `PENDING` | Pedido creado, esperando confirmación de pago | CONFIRMED, CANCELLED, FAILED | Naranja (#FFA500) |
| `CONFIRMED` | Pago recibido, pedido aceptado por restaurante | PREPARING, CANCELLED | Verde (#4CAF50) |
| `PREPARING` | Cocina está preparando activamente el pedido | READY, CANCELLED | Azul (#2196F3) |
| `READY` | Pedido preparado y listo para retiro/entrega | ON_THE_WAY, COMPLETED, CANCELLED | Naranja (#FF9800) |
| `ON_THE_WAY` | Pedido en tránsito al cliente (solo entrega) | COMPLETED, FAILED | Gris (#757575) |
| `COMPLETED` | Pedido entregado o recogido exitosamente | Estado final | Verde (#4CAF50) |
| `CANCELLED` | Pedido cancelado antes de completarse | Estado final | Rojo (#F44336) |
| `FAILED` | Pedido fallido debido a problemas de pago o entrega | Estado final | Gris (#757575) |

**Fuentes:** [src/main/java/com/foodie/application/domain/OrderStatus.java:10-50](), [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:169-213]()

---

## Interfaz de Gestión de Pedidos Administrativa

El `OrderManagementComponent` proporciona la interfaz primaria para que los administradores gestionen el cumplimiento de pedidos. Este componente se muestra en la pestaña "Pedidos" de la `AdminPanelView`.

### Arquitectura del Componente

```mermaid
graph TB
    AdminPanelView["AdminPanelView<br/>(Contenedor Pestaña)"]
    OrderManagementComponent["OrderManagementComponent<br/>src/main/java/...ui/components"]
    
    OrderService["OrderService<br/>src/main/java/...service"]
    OrderRepository["OrderRepository<br/>(Spring Data JPA)"]
    
    FilterSection["Controles Filtro<br/>DatePicker, Select, Botones"]
    OrderGrid["Grid&lt;OrderDto&gt;<br/>Componente Grid Vaadin"]
    DetailsDialog["Diálogo Detalles Pedido<br/>Ítems producto, Pago, Dirección"]
    PaymentGateway["PaymentGatewayComponent<br/>Procesamiento pago"]
    InvoiceDialog["InvoiceDialogComponent<br/>Generación factura"]
    
    AdminPanelView --> OrderManagementComponent
    
    OrderManagementComponent --> FilterSection
    OrderManagementComponent --> OrderGrid
    OrderManagementComponent --> OrderService
    
    OrderGrid --> DetailsDialog
    OrderGrid --> PaymentGateway
    OrderGrid --> InvoiceDialog
    
    OrderService --> OrderRepository
    
    FilterSection -.filtra.-> OrderGrid
    PaymentGateway -.actualiza.-> OrderService

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:1-425]()

### Visualización de Grilla de Pedidos

La grilla principal muestra pedidos con las siguientes columnas:

| Columna | Fuente de Datos | Propósito |
| --- | --- | --- |
| ID | `OrderDto.getId()` | Identificador único de pedido |
| Usuario | `OrderDto.getUsername()` | Cliente que realizó el pedido |
| Fecha | `OrderDto.getDate()` | Fecha de creación del pedido |
| Estado | `OrderDto.getStatus()` | Estado actual con chip codificado por color |
| Acciones | Botones dinámicos | Actualización estado, ver detalles, pago, factura |

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:105-164]()

---

## Filtrado y Recuperación de Pedidos

Los administradores pueden filtrar pedidos usando tres criterios: rango de fecha (inicio/fin), estado, y combinaciones de los mismos. El sistema de filtrado usa `OrderFilterDto` para encapsular parámetros de filtro.

### Diagrama de Flujo de Filtrado

```mermaid
sequenceDiagram
    participant Admin as "Usuario Admin"
    participant UI as "OrderManagementComponent"
    participant Filter as "filterOrders()"
    participant Service as "OrderService"
    participant Repo as "OrderRepository"
    
    Admin->>UI: "Seleccionar rango fecha y/o estado"
    Admin->>UI: "Clic botón Filtrar"
    
    UI->>Filter: "filterOrders(fromDate, toDate, status)"
    Filter->>Filter: "Crear OrderFilterDto.builder()"
    Filter->>Service: "getFilteredOrders(filterDto)"
    
    Service->>Service: "Validar parámetros filtro"
    Service->>Repo: "findAll() + filtro stream"
    Repo-->>Service: "List<Order>"
    
    Service->>Service: "Inicializar ansiosamente relaciones"
    Service->>Service: "Convertir a List<OrderDto>"
    Service-->>UI: "List<OrderDto>"
    
    UI->>UI: "ordersGrid.setItems(filteredOrders)"
    UI-->>Admin: "Mostrar resultados filtrados"

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:218-227](), [src/main/java/com/foodie/application/service/OrderService.java:515-559]()

### Detalles de Implementación del Filtro

El método `OrderService.getFilteredOrders()` realiza la lógica de filtrado:

1. **Cargar todos los pedidos** con inicialización de relación ansiosa para evitar excepciones de carga diferida.
2. **Aplicar filtro de estado** si se proporciona: convertir cadena a enum `OrderStatus` y comparar.
3. **Aplicar filtro de fecha inicio** si se proporciona: excluir pedidos antes de `startDate`.
4. **Aplicar filtro de fecha fin** si se proporciona: excluir pedidos después de `endDate`.
5. **Transformar a DTOs** usando `OrderDto.fromOrder()` para consumo de UI.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:515-559]()

---

## Operaciones de Actualización de Estado

Los administradores actualizan el estado del pedido a través de dos mecanismos: selección de menú desplegable con botón de actualización, o actualizaciones automáticas durante el procesamiento de pagos.

### Flujo de Actualización de Estado Manual

```mermaid
sequenceDiagram
    participant Admin as "Usuario Admin"
    participant Grid as "Grilla OrderManagementComponent"
    participant UpdateBtn as "Manejador Botón Actualizar"
    participant Service as "OrderService.updateOrder()"
    participant Repo as "OrderRepository"
    participant DB as "PostgreSQL"
    
    Admin->>Grid: "Seleccionar nuevo estado de dropdown"
    Admin->>UpdateBtn: "Clic botón Actualizar"
    
    UpdateBtn->>Service: "updateOrder(orderId, newStatus)"
    activate Service
    
    Service->>Repo: "findById(orderId)"
    Repo->>DB: "SELECT * FROM orders WHERE id = ?"
    DB-->>Repo: "Entidad Order"
    Repo-->>Service: "Order"
    
    Service->>Service: "order.setStatus(newStatus)"
    Service->>Repo: "save(order)"
    Repo->>DB: "UPDATE orders SET status = ? WHERE id = ?"
    DB-->>Repo: "Éxito"
    Repo-->>Service: "Order Actualizado"
    
    deactivate Service
    Service-->>UpdateBtn: "Transacción confirmada"
    
    UpdateBtn->>UpdateBtn: "Mostrar notificación éxito"
    UpdateBtn->>Grid: "loadOrders() - refrescar grilla"
    Grid-->>Admin: "Mostrar estado actualizado"

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:129-136](), [src/main/java/com/foodie/application/service/OrderService.java:430-436]()

### Método de Servicio de Actualización de Estado

El método `OrderService.updateOrder()` es transaccional y realiza lo siguiente:

```
@Transactional
public void updateOrder(Integer orderID, OrderStatus newStatus)
  1. Buscar pedido por ID (lanza EntityNotFoundException si no se encuentra)
  2. Establecer nuevo estado: order.setStatus(newStatus)
  3. Guardar en repositorio (auto-commit en finalización de transacción)

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:430-436]()

---

## Acciones Condicionales por Estado

La columna de acciones de la grilla muestra dinámicamente botones basados en el estado actual del pedido:

### Renderizado de Botones Dependiente del Estado

| Estado Actual | Acciones Disponibles |
| --- | --- |
| `PENDING` | Dropdown estado, Actualizar, Ver Detalles, **Pagar** (pasarela pago) |
| `CONFIRMED` | Dropdown estado, Actualizar, Ver Detalles |
| `PREPARING` | Dropdown estado, Actualizar, Ver Detalles |
| `READY` | Dropdown estado, Actualizar, Ver Detalles |
| `ON_THE_WAY` | Dropdown estado, Actualizar, Ver Detalles |
| `COMPLETED` | Dropdown estado, Actualizar, Ver Detalles, **Ticket/Factura** (factura) |
| `CANCELLED` | Dropdown estado, Actualizar, Ver Detalles |
| `FAILED` | Dropdown estado, Actualizar, Ver Detalles |

**Implementación de Código:**

```
if (orderDto.getStatus() == OrderStatus.PENDING) {
    Button payBtn = new Button("Pagar", new Icon(VaadinIcon.CREDIT_CARD));
    payBtn.addClickListener(e -> openPaymentGateway(orderDto));
    statusLayout.add(payBtn);
}

if (orderDto.getStatus() == OrderStatus.COMPLETED) {
    Button invoiceBtn = new Button("Ticket/Factura", new Icon(VaadinIcon.FILE_TEXT));
    invoiceBtn.addClickListener(e -> InvoiceDialogComponent.showInvoice(orderDto));
    statusLayout.add(invoiceBtn);
}

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:143-156]()

---

## Diálogo de Detalles del Pedido

El botón "Ver Detalles" abre un diálogo completo mostrando toda la información del pedido en un diseño estructurado.

### Estructura del Diálogo de Detalles

```mermaid
graph TB
    Dialog["Diálogo<br/>Ancho: 900px, Alto: 700px"]
    
    Header["Cabecera: 'Detalles del Pedido #' + orderId"]
    InfoLayout["Fila Info Pedido<br/>Usuario, Fecha, Chip Estado"]
    ItemsGrid["Grid&lt;ProductListDto&gt;<br/>Productos con cantidades y totales"]
    BottomLayout["Diseño de tres columnas"]
    
    PaymentSection["Sección Pago<br/>Método, Estado, Monto"]
    DeliverySection["Sección Dirección Entrega<br/>Dirección o 'No especificada'"]
    NotesSection["Sección Notas<br/>Notas cliente o 'Sin notas'"]
    
    CloseBtn["Botón Cerrar"]
    
    Dialog --> Header
    Dialog --> InfoLayout
    Dialog --> ItemsGrid
    Dialog --> BottomLayout
    Dialog --> CloseBtn
    
    BottomLayout --> PaymentSection
    BottomLayout --> DeliverySection
    BottomLayout --> NotesSection

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:232-401]()

### Columnas de Grilla de Ítems

La grilla anidada muestra ítems del pedido con totales calculados:

| Columna | Fuente | Formato |
| --- | --- | --- |
| Nombre | `ProductListDto.getProductName()` | String |
| Cantidad | `ProductListDto.getQuantity()` | Integer |
| Precio (€) | `ProductListDto.getPrice()` | Double |
| Total (€) | `precio * cantidad` | String.format("%.2f") |

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:267-293]()

---

## Integración de Procesamiento de Pagos

Para pedidos en estado `PENDING`, los administradores pueden procesar pagos vía `PaymentGatewayComponent`.

### Invocación de Pasarela de Pago

```mermaid
sequenceDiagram
    participant Admin as "Usuario Admin"
    participant Grid as "OrderManagementComponent"
    participant Gateway as "PaymentGatewayComponent"
    participant Service as "OrderService"
    
    Admin->>Grid: "Clic botón Pagar en pedido PENDING"
    Grid->>Grid: "openPaymentGateway(orderDto)"
    
    Grid->>Gateway: "new PaymentGatewayComponent(order, service, callback)"
    Gateway->>Gateway: "open() - mostrar diálogo"
    Gateway-->>Admin: "Mostrar formulario pago"
    
    Admin->>Gateway: "Ingresar detalles pago y enviar"
    Gateway->>Service: "Procesar pago y actualizar estado"
    Service-->>Gateway: "Pago confirmado"
    
    Gateway->>Grid: "Ejecutar callback: loadOrders()"
    Grid->>Service: "getAllOrdersAsDto()"
    Service-->>Grid: "Lista pedidos actualizada"
    Grid-->>Admin: "Refrescar grilla con estado actualizado"

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:417-424]()

El mecanismo de callback asegura que la grilla se refresque después de un procesamiento de pago exitoso:

```java
private void openPaymentGateway(OrderDto order) {
    PaymentGatewayComponent paymentGateway = new PaymentGatewayComponent(
            order,
            orderService,
            this::loadOrders  // Callback para refrescar grilla
    );
    paymentGateway.open();
}

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:417-424]()

---

## Generación de Factura

Para pedidos en estado `COMPLETED`, el sistema genera facturas vía `InvoiceDialogComponent`.

### Invocación de Diálogo de Factura

La generación de factura se dispara a través de una llamada a método estático:

```java
if (orderDto.getStatus() == OrderStatus.COMPLETED) {
    Button invoiceBtn = new Button("Ticket/Factura", new Icon(VaadinIcon.FILE_TEXT));
    invoiceBtn.addClickListener(e -> InvoiceDialogComponent.showInvoice(orderDto));
    statusLayout.add(invoiceBtn);
}

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:151-156]()

Esto muestra una factura formateada conteniendo:

* Detalles del pedido (ID, fecha, cliente).
* Lista de productos detallada con cantidades y precios.
* Información de pago.
* Dirección de entrega.
* Monto total.

---

## Analíticas de Ventas y Reportes

Los pedidos completados alimentan el sistema de estadísticas de ventas para inteligencia de negocio.

### Métodos de Servicio de Estadísticas

El `OrderService` proporciona dos métodos de agregación para pedidos completados:

```mermaid
graph LR
    Service["OrderService"]
    
    ByDate["getSalesStatisticsByDate()<br/>LocalDate startDate, endDate"]
    ByProduct["getSalesStatisticsByProduct()<br/>LocalDate startDate, endDate"]
    
    Repo["OrderRepository.findByStatusAndDateRange()<br/>OrderStatus.COMPLETED"]
    
    DateMap["Map<LocalDate, SalesStatisticsDto><br/>Agregar por fecha"]
    ProductMap["Map<String, SalesStatisticsDto><br/>Agregar por producto"]
    
    DateList["List<SalesStatisticsDto><br/>Ordenado por fecha descendente"]
    ProductList["List<SalesStatisticsDto><br/>Ordenado por ingresos descendente"]
    
    Service --> ByDate
    Service --> ByProduct
    
    ByDate --> Repo
    ByProduct --> Repo
    
    ByDate --> DateMap
    ByProduct --> ProductMap
    
    DateMap --> DateList
    ProductMap --> ProductList

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:569-666]()

### Lógica de Cálculo de Estadísticas

Ambos métodos siguen un patrón similar:

1. **Obtener pedidos completados** en rango de fecha usando `getOrdersByStatusAndDateRange(OrderStatus.COMPLETED, startDate, endDate)`.
2. **Inicializar mapa de agregación** (por fecha o clave de producto).
3. **Iterar a través de pedidos** y acumular:
* Cantidad vendida.
* Ingresos totales.
* Número de pedidos.


4. **Calcular valor promedio de pedido** para cada grupo.
5. **Ordenar resultados** (por fecha descendente o ingresos descendentes).
6. **Retornar lista DTO** para consumo de UI.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:569-666]()

---

## Objetos de Transferencia de Datos

El sistema de cumplimiento confía en DTOs para transferir datos de pedido del servicio a la capa de presentación sin exponer entidades de dominio.

### Estructura DTO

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
        +fromOrder(Order) OrderDto
    }
    
    class ProductListDto {
        +Integer productId
        +String productName
        +Double price
        +Integer quantity
        +fromProductList(ProductList) ProductListDto
    }
    
    class PaymentDto {
        +Integer id
        +String paymentMethod
        +Double paymentAmount
        +String paymentStatus
        +fromPayment(Payment) PaymentDto
    }
    
    OrderDto --> ProductListDto : "contiene muchos"
    OrderDto --> PaymentDto : "tiene uno"

```

**Fuentes:** [src/main/java/com/foodie/application/dto/OrderDto.java:1-53]()

### Conversión DTO

El método de fábrica estático `OrderDto.fromOrder()` realiza la transformación:

```java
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

**Fuentes:** [src/main/java/com/foodie/application/dto/OrderDto.java:38-51]()

---

## Gestión de Transacciones

Todas las actualizaciones y modificaciones de estado de pedido están envueltas en límites `@Transactional` de Spring para asegurar consistencia de datos.

### Métodos Transaccionales

| Método | Alcance Transacción | Propósito |
| --- | --- | --- |
| `OrderService.updateOrder()` | Actualización de estado única | Cambio de estado atómico |
| `OrderService.getAllOrdersAsDto()` | Fetch solo lectura + conversión DTO | Carga ansiosa dentro de transacción |
| `OrderService.getFilteredOrders()` | Fetch solo lectura + filtrado | Carga ansiosa dentro de transacción |
| `OrderService.getSalesStatisticsByDate()` | Agregación solo lectura | Fetch de datos completo para analíticas |
| `OrderService.getSalesStatisticsByProduct()` | Agregación solo lectura | Fetch de datos completo para analíticas |

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:430-436](), [src/main/java/com/foodie/application/service/OrderService.java:491-506](), [src/main/java/com/foodie/application/service/OrderService.java:515-559](), [src/main/java/com/foodie/application/service/OrderService.java:569-613](), [src/main/java/com/foodie/application/service/OrderService.java:623-666]()

### Prevención de Carga Diferida

Los métodos `getAllOrdersAsDto()` y `getFilteredOrders()` inicializan explícitamente relaciones de carga diferida dentro del contexto de transacción:

```java
@Transactional
public List<OrderDto> getAllOrdersAsDto() {
    List<Order> orders = orderRepository.findAll();
    // Inicializar ansiosamente relaciones dentro de la transacción
    orders.forEach(order -> {
        if (order.getItems() != null) {
            order.getItems().size();  // Forzar inicialización
        }
        if (order.getPayment() != null) {
            order.getPayment().getId();  // Forzar inicialización
        }
    });
    return orders.stream()
            .map(OrderDto::fromOrder)
            .collect(Collectors.toList());
}

```

Esto previene `LazyInitializationException` cuando se accede a los DTOs en la capa de UI.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:491-506](), [src/main/java/com/foodie/application/service/OrderService.java:518-528]()

---

## Resumen

El flujo de cumplimiento de pedidos en Foodie se gestiona a través de:

1. **Ciclo de vida de estado** definido por enum `OrderStatus` con 8 estados y reglas de transición específicas.
2. **Interfaz administrativa** vía `OrderManagementComponent` con visualización de grilla, filtrado y botones de acción.
3. **Coordinación de capa de servicio** a través de `OrderService` con actualizaciones transaccionales y conversión DTO.
4. **Operaciones condicionales** incluyendo procesamiento de pagos para pedidos pendientes y generación de facturas para pedidos completados.
5. **Integración de analíticas** donde los pedidos completados alimentan estadísticas de ventas para reportes de negocio.

La arquitectura separa las preocupaciones limpiamente: entidades de dominio (`Order`, `Payment`) manejan persistencia, DTOs (`OrderDto`, `ProductListDto`) transfieren datos a la UI, y métodos de servicio coordinan la lógica de negocio con garantías transaccionales.