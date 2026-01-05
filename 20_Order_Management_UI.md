# UI de Gestión de Pedidos

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/service/OrderService.java](src/main/java/com/foodie/application/service/OrderService.java)
* [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java](src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java)
* [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java](src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java)

</details>

## Propósito y Alcance

Este documento describe el `OrderManagementComponent`, la interfaz administrativa para ver, filtrar y gestionar pedidos de clientes. Este componente proporciona actualizaciones de estado de pedidos, procesamiento de pagos y capacidades de inspección de detalles de pedidos. Para información sobre la lógica de negocio subyacente, ver [Servicio de Pedidos](%234.1). Para características de analíticas y reportes, ver [Analíticas y Operaciones de Caja](%235.2.4). Para el contenedor del tablero de administración, ver [Tablero de Administración](%235.2.1).

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:31-36]()

---

## Arquitectura del Componente

El `OrderManagementComponent` extiende `VerticalLayout` y es instanciado por la `AdminPanelView` con inyección de dependencias de `OrderService`. El componente inicializa su UI en el constructor y proporciona una interfaz completa de gestión de pedidos.

```mermaid
graph TB
    AdminPanelView["AdminPanelView<br/>(Contenedor de Pestañas)"]
    OrderManagementComponent["OrderManagementComponent<br/>extiende VerticalLayout"]
    OrderService["OrderService<br/>(Lógica de Negocio)"]
    
    subgraph "Componentes UI"
        TitleSection["Título H2<br/>'Gestión de Pedidos'"]
        FilterLayout["HorizontalLayout<br/>Controles de Filtro"]
        OrdersGrid["Grid&lt;OrderDto&gt;<br/>Visualización de Pedidos"]
    end
    
    subgraph "Controles de Filtro"
        FromDatePicker["DatePicker<br/>fromDatePicker"]
        ToDatePicker["DatePicker<br/>toDatePicker"]
        StatusFilter["Select&lt;OrderStatus&gt;<br/>statusFilter"]
        FilterBtn["Button<br/>filterBtn"]
        ClearBtn["Button<br/>clearBtn"]
    end
    
    subgraph "Columnas de la Grilla"
        IdCol["Columna ID"]
        UsernameCol["Columna Usuario"]
        DateCol["Columna Fecha"]
        StatusCol["Chip de Estado<br/>createStatusChip()"]
        ActionsCol["Columna Acciones<br/>Select Estado + Botones"]
    end
    
    subgraph "Diálogos"
        DetailsDialog["Dialog<br/>openOrderDetailsDialog()"]
        PaymentDialog["PaymentGatewayComponent<br/>openPaymentGateway()"]
        InvoiceDialog["InvoiceDialogComponent<br/>showInvoice()"]
    end
    
    AdminPanelView -->|"instancia con<br/>OrderService"| OrderManagementComponent
    OrderManagementComponent -->|"inyecta"| OrderService
    
    OrderManagementComponent --> TitleSection
    OrderManagementComponent --> FilterLayout
    OrderManagementComponent --> OrdersGrid
    
    FilterLayout --> FromDatePicker
    FilterLayout --> ToDatePicker
    FilterLayout --> StatusFilter
    FilterLayout --> FilterBtn
    FilterLayout --> ClearBtn
    
    OrdersGrid --> IdCol
    OrdersGrid --> UsernameCol
    OrdersGrid --> DateCol
    OrdersGrid --> StatusCol
    OrdersGrid --> ActionsCol
    
    ActionsCol -->|"pedidos PENDING"| PaymentDialog
    ActionsCol -->|"pedidos COMPLETED"| InvoiceDialog
    ActionsCol -->|"todos los pedidos"| DetailsDialog
    
    FilterBtn -->|"filterOrders()"| OrderService
    ClearBtn -->|"loadOrders()"| OrderService
    ActionsCol -->|"updateOrder()"| OrderService
    DetailsDialog -->|"muestra"| OrderService

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:37-165]()

---

## Configuración de la Grilla

La grilla de pedidos muestra objetos `OrderDto` en un formato tabular con renderizadores de columna personalizados. La grilla está configurada con la variante de tema `LUMO_COMPACT` y modo de selección `NONE`.

### Columnas de la Grilla

| Columna | Tipo | Configuración | Propósito |
| --- | --- | --- | --- |
| ID | Simple | `OrderDto::getId` | Muestra identificador del pedido |
| Usuario | Simple | `OrderDto::getUsername` | Muestra nombre de usuario del cliente |
| Fecha | Simple | `OrderDto::getDate` | Muestra fecha del pedido |
| Estado | Componente | `createStatusChip()` | Insignia de estado coloreada |
| Acciones | Componente | Layout Complejo | Controles de actualización de estado y botones de acción |

La columna **Acciones** contiene:

* `Select<OrderStatus>` para selección de estado.
* Botón Actualizar (`VaadinIcon.CHECK`).
* Botón Ver Detalles (`VaadinIcon.EYE`).
* Botón Pagar Condicional (`VaadinIcon.CREDIT_CARD`) - solo para pedidos `PENDING`.
* Botón Factura Condicional (`VaadinIcon.FILE_TEXT`) - solo para pedidos `COMPLETED`.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:105-161]()

---

## Visualización de Estado

El método `createStatusChip()` genera elementos `Div` estilizados que muestran el estado del pedido con fondos codificados por color. Cada chip es un bloque en línea con esquinas redondeadas, texto blanco en negrita y un ancho mínimo de 80px.

### Mapeo de Color de OrderStatus

```mermaid
graph LR
    PENDING["PENDING<br/>#FFA500<br/>(Naranja)"]
    CONFIRMED["CONFIRMED<br/>#4CAF50<br/>(Verde)"]
    PREPARING["PREPARING<br/>#2196F3<br/>(Azul)"]
    READY["READY<br/>#FF9800<br/>(Naranja)"]
    COMPLETED["COMPLETED<br/>#4CAF50<br/>(Verde)"]
    CANCELLED["CANCELLED<br/>#F44336<br/>(Rojo)"]
    DEFAULT["Otro<br/>#757575<br/>(Gris)"]
    
    OrderStatus["Enum OrderStatus"] --> PENDING
    OrderStatus --> CONFIRMED
    OrderStatus --> PREPARING
    OrderStatus --> READY
    OrderStatus --> COMPLETED
    OrderStatus --> CANCELLED
    OrderStatus --> DEFAULT

```

La declaración switch en [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:189-210]() mapea cada valor del enum `OrderStatus` a su color de fondo correspondiente.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:170-213]()

---

## Capacidades de Filtrado

El componente proporciona filtrado multi-criterio a través de rango de fechas y selección de estado. El estado del filtro es gestionado por componentes de formulario de Vaadin, y la lógica de filtrado usa `OrderFilterDto` como objeto de transferencia de datos.

```mermaid
flowchart TD
    Start["Usuario Interactúa con Filtros"]
    
    SetFromDate["Establecer fromDatePicker<br/>(LocalDate)"]
    SetToDate["Establecer toDatePicker<br/>(LocalDate)"]
    SetStatus["Establecer statusFilter<br/>(OrderStatus)"]
    ClickFilter["Clic filterBtn"]
    ClickClear["Clic clearBtn"]
    
    Start --> SetFromDate
    Start --> SetToDate
    Start --> SetStatus
    Start --> ClickFilter
    Start --> ClickClear
    
    ClickFilter --> BuildFilterDto["filterOrders()<br/>Construir OrderFilterDto"]
    BuildFilterDto --> OrderFilterDto["OrderFilterDto.builder()<br/>.startDate(fromDate)<br/>.endDate(toDate)<br/>.status(statusFilter)"]
    OrderFilterDto --> CallService["orderService.getFilteredOrders(filterDto)"]
    CallService --> UpdateGrid["ordersGrid.setItems(filteredOrders)"]
    
    ClickClear --> ClearInputs["Limpiar todas las entradas de filtro<br/>fromDatePicker.clear()<br/>toDatePicker.clear()<br/>statusFilter.clear()"]
    ClearInputs --> LoadAll["loadOrders()<br/>orderService.getAllOrdersAsDto()"]
    LoadAll --> UpdateGrid
    
    UpdateGrid --> Display["Mostrar pedidos filtrados en grilla"]

```

### Detalles de Implementación del Filtro

El método `filterOrders()` en [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:218-227]() construye un `OrderFilterDto` con:

* `startDate`: Inicio del rango de fecha (nullable).
* `endDate`: Fin del rango de fecha (nullable).
* `status`: Estado del pedido como string (nullable).

El método `OrderService.getFilteredOrders()` procesa este DTO y aplica filtros en memoria después de cargar todos los pedidos con relaciones inicializadas.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:64-102](), [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:218-227](), [src/main/java/com/foodie/application/service/OrderService.java:515-559]()

---

## Actualizaciones de Estado del Pedido

Las actualizaciones de estado se realizan a través de un patrón de menú desplegable y botón en la columna Acciones. Cuando el usuario selecciona un nuevo estado y hace clic en "Actualizar", el componente llama a `OrderService.updateOrder()` y refresca la grilla.

```mermaid
sequenceDiagram
    participant User
    participant StatusSelect as Select&lt;OrderStatus&gt;
    participant UpdateBtn as Botón Actualizar
    participant Component as OrderManagementComponent
    participant Service as OrderService
    participant Repository as OrderRepository
    participant Grid as ordersGrid
    participant Notification as Notification
    
    User->>StatusSelect: Seleccionar nuevo OrderStatus
    User->>UpdateBtn: Clic "Actualizar"
    UpdateBtn->>Component: Manejador evento clic
    Component->>Service: updateOrder(orderId, newStatus)
    Service->>Repository: findById(orderId)
    Repository-->>Service: Entidad Pedido
    Service->>Service: order.setStatus(newStatus)
    Service->>Repository: save(order)
    Repository-->>Service: Pedido Actualizado
    Service-->>Component: Éxito
    Component->>Notification: show("Pedido actualizado")
    Component->>Component: loadOrders()
    Component->>Service: getAllOrdersAsDto()
    Service-->>Component: List&lt;OrderDto&gt;
    Component->>Grid: setItems(allOrders)
    Grid-->>User: Mostrar pedidos actualizados

```

El listener de clic del botón de actualización se define en [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:131-136]() y usa la anotación `@Transactional` en el método del servicio para asegurar actualizaciones atómicas en la base de datos.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:118-161](), [src/main/java/com/foodie/application/service/OrderService.java:430-436]()

---

## Diálogo de Detalles del Pedido

El método `openOrderDetailsDialog()` crea un diálogo modal que muestra información completa del pedido en un diseño estructurado con tres secciones principales: información del pedido, grilla de ítems y detalles adicionales.

### Estructura del Diálogo

```mermaid
graph TB
    Dialog["Diálogo<br/>900px × 700px"]
    
    subgraph "Cabecera"
        Title["'Detalles del Pedido #' + orderId"]
    end
    
    subgraph "Contenido - VerticalLayout"
        InfoLayout["HorizontalLayout<br/>Info Pedido"]
        ItemsSection["Sección Ítems"]
        BottomLayout["HorizontalLayout<br/>Info Adicional"]
    end
    
    subgraph "Componentes InfoLayout"
        UserDiv["Div: Usuario"]
        DateDiv["Div: Fecha"]
        StatusDiv["Div: Chip de Estado"]
    end
    
    subgraph "Sección Ítems"
        ItemsTitle["H3: 'Productos:'"]
        ItemsGrid["Grid&lt;ProductListDto&gt;<br/>altura 300px"]
    end
    
    subgraph "Columnas ItemsGrid"
        NameCol["NombreProducto"]
        QtyCol["Cantidad"]
        PriceCol["Precio"]
        TotalCol["Total (Precio × Cantidad)"]
    end
    
    subgraph "BottomLayout - 33% Cada Uno"
        PaymentSection["Info Pago<br/>Método, Estado, Monto"]
        DeliverySection["Dirección de Entrega"]
        NotesSection["Notas del Pedido"]
    end
    
    subgraph "Pie"
        CloseBtn["Botón: 'Cerrar'"]
    end
    
    Dialog --> Title
    Dialog --> Content
    Dialog --> Footer
    
    Content --> InfoLayout
    Content --> ItemsSection
    Content --> BottomLayout
    
    InfoLayout --> UserDiv
    InfoLayout --> DateDiv
    InfoLayout --> StatusDiv
    
    ItemsSection --> ItemsTitle
    ItemsSection --> ItemsGrid
    
    ItemsGrid --> NameCol
    ItemsGrid --> QtyCol
    ItemsGrid --> PriceCol
    ItemsGrid --> TotalCol
    
    BottomLayout --> PaymentSection
    BottomLayout --> DeliverySection
    BottomLayout --> NotesSection
    
    Footer --> CloseBtn

```

### Configuración de la Grilla de Ítems

La grilla de ítems en [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:267-293]() muestra objetos `ProductListDto` con cuatro columnas:

1. **Nombre**: Nombre del producto (ordenable, flex-grow 1).
2. **Cantidad**: Cantidad (ancho fijo 100px).
3. **Precio**: Precio unitario en euros (ancho fijo 120px).
4. **Total**: Calculado como `precio × cantidad` (ancho fijo 120px).

La grilla usa el tema `LUMO_COMPACT` y modo de selección `NONE`, con una altura fija de 300px para proporcionar contenido desplazable dentro del diálogo.

### Layout de Información Adicional

El layout horizontal inferior en [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:296-393]() divide el espacio igualmente entre tres secciones:

* **Sección de Pago** (izquierda 33%): Muestra método de pago, estado y monto total si el pago existe.
* **Sección de Entrega** (centro 33%): Muestra dirección de entrega o "No especificada".
* **Sección de Notas** (derecha 33%): Muestra notas del pedido o "Sin notas".

Cada sección utiliza contenedores con borde, padding y esquinas redondeadas para separación visual.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:232-401]()

---

## Acciones Condicionales

El componente implementa botones de acción conscientes del contexto que aparecen basados en el estado del pedido. Este patrón previene acciones inapropiadas (e.g., pagar pedidos ya completados) y guía a los administradores hacia operaciones relevantes.

### Condiciones de Botones de Acción

| Estado | Botón Pagar | Botón Factura | Botón Ver Detalles |
| --- | --- | --- | --- |
| `PENDING` | ✓ Visible | ✗ Oculto | ✓ Visible |
| `CONFIRMED` | ✗ Oculto | ✗ Oculto | ✓ Visible |
| `PREPARING` | ✗ Oculto | ✗ Oculto | ✓ Visible |
| `READY` | ✗ Oculto | ✗ Oculto | ✓ Visible |
| `ON_THE_WAY` | ✗ Oculto | ✗ Oculto | ✓ Visible |
| `COMPLETED` | ✗ Oculto | ✓ Visible | ✓ Visible |
| `CANCELLED` | ✗ Oculto | ✗ Oculto | ✓ Visible |
| `FAILED` | ✗ Oculto | ✗ Oculto | ✓ Visible |

La lógica de renderizado condicional se implementa en [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:143-156]():

```java
// Botón pagar solo para pedidos PENDING
if (orderDto.getStatus() == OrderStatus.PENDING) {
    Button payBtn = new Button("Pagar", new Icon(VaadinIcon.CREDIT_CARD));
    payBtn.addThemeVariants(ButtonVariant.LUMO_SMALL, ButtonVariant.LUMO_SUCCESS);
    payBtn.addClickListener(e -> openPaymentGateway(orderDto));
    statusLayout.add(payBtn);
}

// Botón factura solo para pedidos COMPLETED
if (orderDto.getStatus() == OrderStatus.COMPLETED) {
    Button invoiceBtn = new Button("Ticket/Factura", new Icon(VaadinIcon.FILE_TEXT));
    invoiceBtn.addThemeVariants(ButtonVariant.LUMO_SMALL, ButtonVariant.LUMO_SUCCESS);
    invoiceBtn.addClickListener(e -> InvoiceDialogComponent.showInvoice(orderDto));
    statusLayout.add(invoiceBtn);
}

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:118-161]()

---

## Integración de Procesamiento de Pagos

El método `openPaymentGateway()` instancia `PaymentGatewayComponent` con tres parámetros: el DTO del pedido, la instancia del servicio de pedidos y un callback para refrescar la lista de pedidos después de completar el pago.

```mermaid
flowchart LR
    PayBtn["Botón Pagar<br/>(pedidos PENDING)"]
    OpenMethod["openPaymentGateway(OrderDto)"]
    CreateGateway["new PaymentGatewayComponent(<br/>order, orderService, callback)"]
    Gateway["PaymentGatewayComponent<br/>Diálogo"]
    ProcessPayment["Usuario procesa pago"]
    Callback["Callback: this::loadOrders"]
    Refresh["loadOrders()<br/>Refrescar grilla"]
    
    PayBtn -->|"clic"| OpenMethod
    OpenMethod --> CreateGateway
    CreateGateway --> Gateway
    Gateway --> ProcessPayment
    ProcessPayment --> Callback
    Callback --> Refresh

```

El patrón de callback en [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:417-424]() usa la sintaxis de referencia a método `this::loadOrders` para asegurar que la grilla se refresque con el estado de pago actualizado después de que el diálogo de pasarela de pago se cierre.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:417-424]()

---

## Generación de Factura

Para pedidos completados, el componente proporciona generación de factura/ticket a través del método estático `InvoiceDialogComponent.showInvoice()`. Este punto de integración se define en [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:154]().

El botón de factura aparece en la columna Acciones con variante de tema `LUMO_SUCCESS` e icono `FILE_TEXT`, proporcionando acceso inmediato a documentación de pedido imprimible/descargable para transacciones completadas.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:151-156]()

---

## Integración de Capa de Servicio

El `OrderManagementComponent` depende exclusivamente de `OrderService` para todas las operaciones de datos. El servicio se inyecta vía constructor y se usa para cuatro operaciones principales:

```mermaid
graph TB
    Component["OrderManagementComponent"]
    Service["OrderService<br/>@Service @Transactional"]
    
    subgraph "Carga de Datos"
        GetAll["getAllOrdersAsDto()<br/>Retorna List&lt;OrderDto&gt;"]
        GetFiltered["getFilteredOrders(OrderFilterDto)<br/>Retorna List&lt;OrderDto&gt;"]
    end
    
    subgraph "Modificación de Datos"
        UpdateStatus["updateOrder(orderId, newStatus)<br/>Actualiza OrderStatus"]
    end
    
    subgraph "Componentes Referenciados"
        PaymentGateway["PaymentGatewayComponent<br/>(recibe OrderService)"]
    end
    
    Component -->|"loadOrders()"| GetAll
    Component -->|"filterOrders()"| GetFiltered
    Component -->|"Botón Actualizar"| UpdateStatus
    Component -->|"openPaymentGateway()"| PaymentGateway
    
    GetAll --> Service
    GetFiltered --> Service
    UpdateStatus --> Service
    PaymentGateway --> Service

```

### Gestión de Transacciones

Todos los métodos de servicio que cargan DTOs usan la anotación `@Transactional` para asegurar que las relaciones de carga perezosa (items, payment) se inicialicen dentro del límite de la transacción. El servicio dispara explícitamente la carga perezosa en [src/main/java/com/foodie/application/service/OrderService.java:495-502]():

```java
// Inicializar ansiosamente (eagerly) relaciones dentro de la transacción
orders.forEach(order -> {
    if (order.getItems() != null) {
        order.getItems().size();  // Forzar carga lazy
    }
    if (order.getPayment() != null) {
        order.getPayment().getId();  // Forzar carga lazy
    }
});

```

Este patrón previene `LazyInitializationException` cuando se accede a los DTOs en la capa de UI después de que la transacción cierra.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:39-44](), [src/main/java/com/foodie/application/service/OrderService.java:491-506](), [src/main/java/com/foodie/application/service/OrderService.java:515-559]()

---

## Ciclo de Vida del Componente

El componente sigue el ciclo de vida de componentes de Vaadin con inicialización en el constructor y actualizaciones reactivas a través de manejadores de eventos.

```mermaid
stateDiagram-v2
    [*] --> Construcción
    Construcción --> Inicialización: new OrderManagementComponent(orderService)
    Inicialización --> InicializarComponente: initializeComponent()
    InicializarComponente --> CrearTitulo: Crear título H2
    CrearTitulo --> CrearFiltros: Crear controles de filtro
    CrearFiltros --> CrearGrilla: Crear Grid&lt;OrderDto&gt;
    CrearGrilla --> CargarDatosIniciales: loadOrders()
    CargarDatosIniciales --> Listo: Componente listo
    
    Listo --> AccionFiltro: Usuario aplica filtros
    AccionFiltro --> FiltrarPedidos: filterOrders()
    FiltrarPedidos --> Listo: Grilla actualizada
    
    Listo --> AccionLimpiar: Usuario limpia filtros
    AccionLimpiar --> CargarDatosIniciales
    
    Listo --> ActualizacionEstado: Usuario actualiza estado
    ActualizacionEstado --> ActualizarServicio: orderService.updateOrder()
    ActualizarServicio --> CargarDatosIniciales
    
    Listo --> VerDetalles: Usuario hace clic "Ver Detalles"
    VerDetalles --> AbrirDialogo: openOrderDetailsDialog()
    AbrirDialogo --> Listo: Diálogo cerrado
    
    Listo --> AccionPagar: Usuario hace clic "Pagar"
    AccionPagar --> AbrirPago: openPaymentGateway()
    AbrirPago --> CargarDatosIniciales: Pago completado
    
    Listo --> AccionFactura: Usuario hace clic "Ticket/Factura"
    AccionFactura --> MostrarFactura: InvoiceDialogComponent.showInvoice()
    MostrarFactura --> Listo: Factura vista

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:43-52](), [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:54-165]()

---

## Patrón de Uso de DTO

El componente usa exclusivamente `OrderDto` en lugar de entidades de dominio para propósitos de visualización. Esta separación previene problemas accidentales de carga perezosa y proporciona una estructura de datos limpia para la capa de presentación.

### Estructura de OrderDto

`OrderDto` se construye a partir de entidades `Order` usando el método de fábrica estático `OrderDto.fromOrder()`, que incluye:

* Campos básicos del pedido (id, fecha, estado, notas, direcciónEntrega).
* Información del usuario (nombre de usuario).
* Lista de `ProductListDto` (ítems).
* `PaymentDto` (detalles de pago).

La transformación a DTO ocurre en la capa de servicio ([src/main/java/com/foodie/application/service/OrderService.java:503-505]()), asegurando que todos los datos necesarios se carguen dentro de la transacción antes de la conversión.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:40-41](), [src/main/java/com/foodie/application/service/OrderService.java:491-506]()