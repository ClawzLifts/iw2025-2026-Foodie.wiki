# Flujos de Trabajo Clave

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/service/CartService.java](src/main/java/com/foodie/application/service/CartService.java)
* [src/main/java/com/foodie/application/service/OrderService.java](src/main/java/com/foodie/application/service/OrderService.java)
* [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java](src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java)
* [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java](src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java)
* [src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java](src/main/java/com/foodie/application/ui/components/ShoppingCartComponent.java)
* [src/main/java/com/foodie/application/ui/views/CheckoutView.java](src/main/java/com/foodie/application/ui/views/CheckoutView.java)

</details>

## Propósito y Alcance

Este documento describe los flujos de trabajo de extremo a extremo para procesos de negocio críticos en la aplicación Foodie. Cubre tres categorías principales de flujos de trabajo:

1. **Flujo de Pedido del Cliente** - El viaje completo desde la navegación de productos a través del checkout hasta la colocación del pedido.
2. **Flujo de Cumplimiento de Pedido** - Progresión del estado del pedido, operaciones de cocina y seguimiento de entrega.
3. **Operaciones Administrativas** - Tareas de gestión diarias incluyendo actualizaciones de catálogo, análisis de ventas y conciliación de caja.

Para detalles de implementación de servicios individuales, ver [Capa de Servicio](%234). Para arquitectura de componentes UI, ver [Capa de Interfaz de Usuario](%235). Para detalles del modelo de dominio, ver [Modelo de Dominio](%233).

---

## Flujo de Pedido del Cliente

El flujo de pedido del cliente representa el flujo de trabajo principal de generación de ingresos en el sistema. Comienza cuando un cliente navega por el menú y termina con un pedido confirmado almacenado en la base de datos.

### Diagrama de Visión General del Flujo

```mermaid
flowchart TB
    Browse["MenuView\n(Navegar Productos)"]
    AddCart["CartService.addToCart()\nproductId, nombre, precio, cantidad"]
    Session["VaadinSession\nCART_SESSION_KEY"]
    ViewCart["ShoppingCartComponent\n(Revisar Carrito)"]
    Modify["Operaciones CartService\n- updateCartItemQuantity()\n- removeFromCart()"]
    Checkout["CheckoutView\n(Ingresar Detalles)"]
    Validate["Validación\n- deliveryTypeCombo\n- addressField\n- paymentMethodCombo"]
    CreateOrder["OrderService.addOrder()\nuserID, productos, paymentMethod,\ndeliveryAddress, notas"]
    SaveOrder["OrderRepository.save()"]
    CreatePayment["PaymentService.createPayment()\norder, paymentMethod"]
    ClearCart["CartService.clearCart()"]
    Navigate["Navegar a MyOrdersView"]
    
    Browse --> AddCart
    AddCart --> Session
    Session --> ViewCart
    ViewCart --> Modify
    Modify --> Session
    ViewCart --> Checkout
    Checkout --> Validate
    Validate -->|Válido| CreateOrder
    Validate -->|Inválido| Checkout
    CreateOrder --> SaveOrder
    SaveOrder --> CreatePayment
    CreatePayment --> ClearCart
    ClearCart --> Navigate

```

**Fuentes**: [src/main/java/com/foodie/application/ui/views/CheckoutView.java:1-458](), [src/main/java/com/foodie/application/service/CartService.java:1-181](), [src/main/java/com/foodie/application/service/OrderService.java:56-104]()

### Fases del Flujo de Trabajo

| Fase | Componente/Servicio | Operaciones Clave | Flujo de Datos |
| --- | --- | --- | --- |
| **Selección de Producto** | `MenuView` | Usuario navega productos filtrados por menú/alérgenos | Mostrar datos desde `ProductService` |
| **Añadir al Carrito** | `CartService.addToCart()` | Crea/actualiza `ProductList` en sesión | Atributo `VaadinSession` `CART_SESSION_KEY` |
| **Revisión de Carrito** | `ShoppingCartComponent` | Mostrar ítems del carrito, actualizar cantidades | Leer/escribir `VaadinSession` |
| **Inicio de Checkout** | `CheckoutView.beforeEnter()` | Valida que el carrito no esté vacío | Redirige a `MenuView` si está vacío |
| **Entrada de Detalles** | Formulario `CheckoutView` | Recolectar tipo entrega, dirección, notas, método pago | Estado local en componentes UI |
| **Validación** | `CheckoutView.completeOrder()` | Validar campos requeridos (tipo entrega, dirección si envío, método pago) | Validación del lado del cliente [src/main/java/com/foodie/application/ui/views/CheckoutView.java:364-383]() |
| **Creación de Pedido** | `OrderService.addOrder()` | Convertir carrito a entidad `Order`, establecer estado a `PENDING` | Transacción: guardar pedido, crear pago |
| **Limpieza de Carrito** | `CartService.clearCart()` | Eliminar todos los ítems de la sesión | Limpiar atributo `VaadinSession` |
| **Confirmación** | Navegar a `MyOrdersView` | Mostrar confirmación de pedido con ID de pedido | Mostrar notificación de éxito |

**Fuentes**: [src/main/java/com/foodie/application/ui/views/CheckoutView.java:311-456](), [src/main/java/com/foodie/application/service/CartService.java:32-48]()

### Gestión de Carrito Basada en Sesión

El flujo del carrito utiliza almacenamiento basado en sesión en lugar de persistencia en base de datos para rendimiento y simplicidad:

```mermaid
flowchart LR
    subgraph "Almacenamiento VaadinSession"
        SessionKey["Atributo:\nfoodie_shopping_cart"]
        CartList["List<ProductList>\n(sincronizada)"]
    end
    
    subgraph "Operaciones CartService"
        GetCart["getCart()"]
        AddItem["addToCart()"]
        UpdateQty["updateCartItemQuantity()"]
        Remove["removeFromCart()"]
        Clear["clearCart()"]
        GetTotal["getCartTotal()"]
        GetCount["getCartItemCount()"]
    end
    
    GetCart --> SessionKey
    SessionKey --> CartList
    AddItem --> CartList
    UpdateQty --> CartList
    Remove --> CartList
    Clear --> CartList
    GetTotal --> CartList
    GetCount --> CartList

```

**Detalles Clave de Implementación**:

* **Ubicación de Almacenamiento**: `VaadinSession.getAttribute(CART_SESSION_KEY)` [src/main/java/com/foodie/application/service/CartService.java:24-48]().
* **Sincronización**: La lista del carrito está envuelta con `Collections.synchronizedList()` [src/main/java/com/foodie/application/service/CartService.java:43]().
* **Manejo de Duplicados**: Añadir un producto existente incrementa la cantidad en lugar de crear una entrada duplicada [src/main/java/com/foodie/application/service/CartService.java:63-70]().
* **Actualizaciones de Cantidad**: Establecer la cantidad a cero elimina el ítem del carrito [src/main/java/com/foodie/application/service/CartService.java:114-116]().

**Fuentes**: [src/main/java/com/foodie/application/service/CartService.java:23-180]()

### Transacción de Colocación de Pedido

La creación de pedido es una operación transaccional de múltiples pasos:

```mermaid
sequenceDiagram
    participant CV as CheckoutView
    participant US as UserService
    participant OS as OrderService
    participant OR as OrderRepository
    participant PS as PaymentService
    participant CS as CartService
    
    CV->>US: getCurrentUser()
    US-->>CV: Entidad User
    CV->>OS: addOrder(userID, products, paymentMethod, address, notes)
    activate OS
    OS->>OR: findById(userID)
    OR-->>OS: Entidad User
    OS->>OS: Crear entidad Order<br/>Set estado=PENDING<br/>Convertir DTOs ProductList
    OS->>OR: save(order)
    OR-->>OS: Order guardado (con ID)
    OS->>PS: createPayment(order, paymentMethod)
    PS-->>OS: Entidad Payment
    OS->>OS: order.setPayment(payment)
    OS-->>CV: orderId
    deactivate OS
    CV->>CS: clearCart()
    CV->>CV: Navegar a MyOrdersView

```

**Límite de Transacción**: La anotación `@Transactional` en `OrderService.addOrder()` asegura que la creación del pedido y la inicialización del pago sean atómicas [src/main/java/com/foodie/application/service/OrderService.java:67-89]().

**Patrón de Instantánea (Snapshot) de ProductList**: Los ítems del carrito se convierten a objetos de dominio `ProductList` (no referencias de entidad) para crear una instantánea histórica. Esto asegura que el pedido refleje los precios y nombres de productos al momento de la compra, incluso si el catálogo de productos cambia más tarde [src/main/java/com/foodie/application/service/OrderService.java:72-79]().

**Fuentes**: [src/main/java/com/foodie/application/service/OrderService.java:67-104](), [src/main/java/com/foodie/application/ui/views/CheckoutView.java:408-453]()

---

## Flujo de Cumplimiento de Pedido

El cumplimiento del pedido rastrea un pedido a través de su ciclo de vida desde la colocación hasta la finalización. El flujo de trabajo es gestionado por administradores a través del `OrderManagementComponent`.

### Máquina de Estados del Pedido

```mermaid
stateDiagram-v2
    [*] --> PENDING: OrderService.addOrder()
    
    PENDING --> CONFIRMED: Admin confirma pago
    PENDING --> CANCELLED: Cliente/Admin cancela
    PENDING --> FAILED: Fallo de pago
    
    CONFIRMED --> PREPARING: Cocina inicia preparación
    CONFIRMED --> CANCELLED: Admin cancela
    
    PREPARING --> READY: Comida lista para retiro/entrega
    PREPARING --> CANCELLED: Admin cancela
    
    READY --> ON_THE_WAY: Repartidor asignado
    READY --> COMPLETED: Cliente recoge (en tienda)
    
    ON_THE_WAY --> COMPLETED: Entrega completa
    ON_THE_WAY --> CANCELLED: Fallo de entrega
    
    COMPLETED --> [*]
    CANCELLED --> [*]
    FAILED --> [*]

```

**Enum de Estado**: Definido en enumeración `OrderStatus` con 8 estados: `PENDING`, `CONFIRMED`, `PREPARING`, `READY`, `ON_THE_WAY`, `COMPLETED`, `CANCELLED`, `FAILED`.

**Fuentes**: [src/main/java/com/foodie/application/service/OrderService.java:430-436]()

### Flujo de Gestión de Pedidos Admin

```mermaid
flowchart TB
    subgraph "UI OrderManagementComponent"
        Grid["Grid<OrderDto>\nMuestra todos los pedidos"]
        Filters["Filtros Rango Fecha y Estado\nfromDatePicker, toDatePicker, statusFilter"]
        StatusSelect["Select<OrderStatus>\nSelector de estado por pedido"]
        UpdateBtn["Botón Actualizar"]
        ViewBtn["Botón Ver Detalles"]
        PayBtn["Botón Pagar\n(solo PENDING)"]
        InvoiceBtn["Botón Ticket/Factura\n(solo COMPLETED)"]
    end
    
    subgraph "Operaciones OrderService"
        GetAll["getAllOrdersAsDto()"]
        Filter["getFilteredOrders(OrderFilterDto)"]
        UpdateStatus["updateOrder(orderId, newStatus)"]
    end
    
    subgraph "Componentes Adicionales"
        Details["openOrderDetailsDialog()\nMostrar ítems, pago, dirección, notas"]
        Payment["PaymentGatewayComponent"]
        Invoice["InvoiceDialogComponent"]
    end
    
    Grid --> Filters
    Filters --> Filter
    Filter --> Grid
    
    Grid --> StatusSelect
    StatusSelect --> UpdateBtn
    UpdateBtn --> UpdateStatus
    UpdateStatus --> GetAll
    GetAll --> Grid
    
    Grid --> ViewBtn
    ViewBtn --> Details
    
    Grid --> PayBtn
    PayBtn --> Payment
    
    Grid --> InvoiceBtn
    InvoiceBtn --> Invoice

```

**Fuentes**: [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:1-425]()

### Filtrado y Recuperación de Pedidos

Los administradores pueden filtrar pedidos usando múltiples criterios a través de `OrderFilterDto`:

| Tipo de Filtro | Implementación | Método de Repositorio |
| --- | --- | --- |
| **Sin Filtro** | `filter == null` o todos campos nulos | `OrderRepository.findAll()` |
| **Por Estado** | `filterDto.status != null` | `OrderRepository.findByStatus(status)` |
| **Por Rango Fecha** | `filterDto.startDate != null && endDate != null` | `OrderRepository.findByDateRange(start, end)` |
| **Por Estado + Rango Fecha** | Ambos estado y fechas provistos | `OrderRepository.findByStatusAndDateRange(status, start, end)` |

**Lógica de Filtrado**: [src/main/java/com/foodie/application/service/OrderService.java:239-277]()

**Filtrado DTO En-Memoria**: El método `getFilteredOrders()` realiza filtrado en memoria después de cargar ansiosamente las relaciones [src/main/java/com/foodie/application/service/OrderService.java:515-559]().

**Fuentes**: [src/main/java/com/foodie/application/service/OrderService.java:239-277](), [src/main/java/com/foodie/application/service/OrderService.java:515-559]()

### Diálogo de Detalles del Pedido

El diálogo de detalles del pedido proporciona información completa sobre un solo pedido:

**Componentes del Diálogo**:

* **Cabecera**: "Detalles del Pedido #[orderId]" [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:234]().
* **Barra Info Pedido**: Nombre de usuario, fecha, chip de estado [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:244-260]().
* **Grilla Ítems**: Nombre producto, cantidad, precio unitario, subtotal [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:267-293]().
* **Sección Inferior** (layout de 3 columnas):
* **Info Pago**: Método, estado, monto total [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:308-332]().
* **Dirección Entrega**: Ubicación de entrega del cliente [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:340-361]().
* **Notas**: Instrucciones especiales o información de alérgenos [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:369-390]().



**Codificación de Color Chip Estado**: [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:189-210]()

* `PENDING`: Naranja (#FFA500).
* `CONFIRMED`: Verde (%234CAF50).
* `PREPARING`: Azul (#2196F3).
* `READY`: Naranja (#FF9800).
* `COMPLETED`: Verde (%234CAF50).
* `CANCELLED`: Rojo (#F44336).

**Fuentes**: [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:232-401]()

### Procesamiento de Pago para Pedidos Pendientes

Los pedidos con estado `PENDING` muestran un botón "Pagar" que abre el `PaymentGatewayComponent`:

```mermaid
sequenceDiagram
    participant OM as OrderManagementComponent
    participant PG as PaymentGatewayComponent
    participant OS as OrderService
    participant DB as BaseDeDatos
    
    OM->>PG: openPaymentGateway(orderDto)
    PG->>PG: Mostrar diálogo de pago
    PG->>PG: Usuario selecciona método pago
    PG->>OS: Procesar lógica pago
    OS->>DB: Actualizar estado pago
    OS->>DB: Actualizar estado pedido
    PG->>OM: Callback pago completo
    OM->>OM: loadOrders() (refrescar grilla)

```

**Implementación**: [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:417-424]()

La pasarela de pago también es accesible desde el flujo de checkout para procesamiento de pago inmediato.

**Fuentes**: [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:143-156](), [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java:417-424]()

---

## Operaciones Administrativas

Los flujos de trabajo administrativos apoyan las operaciones diarias del restaurante incluyendo gestión de catálogo, análisis de ventas y conciliación financiera.

### Flujo de Gestión de Productos y Menús

```mermaid
flowchart TB
    subgraph "Gestión de Productos"
        CreateProduct["Crear Producto\n- nombre, precio, descripción\n- alérgenos, ingredientes\n- subida imagen"]
        EditProduct["Editar Producto\nActualizar cualquier campo"]
        DeleteProduct["Eliminar Producto\nCascada a MenuItems"]
    end
    
    subgraph "Gestión de Menús"
        CreateMenu["Crear Menú\nSolo nombre"]
        EditMenu["Editar Menú\nActualizar nombre"]
        DeleteMenu["Eliminar Menú\nCascada eliminar MenuItems"]
        ManageItems["Gestionar Ítems Menú\n- Añadir productos a menú\n- Establecer flag destacado\n- Establecer porcentaje descuento"]
    end
    
    subgraph "Servicios"
        PS["ProductService"]
        AS["AllergenService"]
        IS["IngredientService"]
        MS["MenuService"]
        MIS["MenuItemService"]
    end
    
    CreateProduct --> PS
    EditProduct --> PS
    DeleteProduct --> PS
    PS --> AS
    PS --> IS
    
    CreateMenu --> MS
    EditMenu --> MS
    DeleteMenu --> MS
    ManageItems --> MIS
    MIS --> PS
    MIS --> MS

```

**Gestión de Productos** incluye:

* **Asociación de Alérgenos**: Relación muchos-a-muchos a través de tabla de unión `ProductAllergen`.
* **Asociación de Ingredientes**: Relación muchos-a-muchos a través de tabla de unión `ProductIngredient`.
* **Subida de Imagen**: Imágenes de producto almacenadas con campo `imageUrl`.

**Gestión de Menús** incluye:

* **Vinculación Menú-Producto**: A través de entidad `MenuItem` que añade metadatos (estado destacado, porcentaje descuento).
* **Productos Destacados**: Flag booleano para resaltar productos en el menú.
* **Configuración de Descuento**: Descuento porcentual entero por ítem de menú.

**Fuentes**: Ver [Servicio de Productos](%234.2), [Servicios de Menú](%234.4).

### Flujo de Estadísticas de Ventas

El `SalesStatisticsComponent` proporciona inteligencia de negocio a través de dos vistas de agregación:

#### Estadísticas por Fecha

```mermaid
flowchart LR
    subgraph "Entrada Usuario"
        StartDate["startDatePicker"]
        EndDate["endDatePicker"]
        SearchBtn["Botón Buscar"]
        DateTab["Pestaña Por Fecha"]
    end
    
    subgraph "Procesamiento OrderService"
        GetOrders["getOrdersByStatusAndDateRange()\nSOLO pedidos COMPLETED"]
        GroupByDate["Agrupar por LocalDate"]
        Calculate["Calcular agregados:\n- cantidadVendida\n- ingresosTotales\n- numeroDePedidos\n- valorPromedioPedido"]
    end
    
    subgraph "Visualización"
        Grid["Grid<SalesStatisticsDto>\nOrdenado por fecha (desc)"]
    end
    
    StartDate --> SearchBtn
    EndDate --> SearchBtn
    DateTab --> SearchBtn
    SearchBtn --> GetOrders
    GetOrders --> GroupByDate
    GroupByDate --> Calculate
    Calculate --> Grid

```

**Lógica de Agregación**: [src/main/java/com/foodie/application/service/OrderService.java:569-613]()

**Métricas Clave**:

* **Cantidad Vendida**: Suma de todas las cantidades de ítems a través de pedidos para cada fecha.
* **Ingresos Totales**: Suma de (precio ítem × cantidad) para todos los ítems.
* **Número de Pedidos**: Conteo de pedidos completados por fecha.
* **Valor Promedio de Pedido**: Ingresos totales ÷ número de pedidos.

**Rango de Fechas por Defecto**: Últimos 30 días [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:100-101]().

**Fuentes**: [src/main/java/com/foodie/application/service/OrderService.java:569-613](), [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:148-177]()

#### Estadísticas por Producto

```mermaid
flowchart LR
    subgraph "Entrada Usuario"
        StartDate["startDatePicker"]
        EndDate["endDatePicker"]
        SearchBtn["Botón Buscar"]
        ProductTab["Pestaña Por Producto"]
    end
    
    subgraph "Procesamiento OrderService"
        GetOrders["getOrdersByStatusAndDateRange()\nSOLO pedidos COMPLETED"]
        GroupByProduct["Agrupar por productId_productName"]
        Calculate["Calcular agregados:\n- cantidadVendida\n- ingresosTotales\n- numeroDePedidos (aparece en)\n- valorPromedioPedido"]
    end
    
    subgraph "Visualización"
        Grid["Grid<SalesStatisticsDto>\nOrdenado por ingresos (desc)"]
    end
    
    StartDate --> SearchBtn
    EndDate --> SearchBtn
    ProductTab --> SearchBtn
    SearchBtn --> GetOrders
    GetOrders --> GroupByProduct
    GroupByProduct --> Calculate
    Calculate --> Grid

```

**Lógica de Agregación**: [src/main/java/com/foodie/application/service/OrderService.java:623-666]()

**Clave de Producto**: Clave compuesta `productId + "_" + productName` asegura identificación única de producto incluso si los nombres están duplicados [src/main/java/com/foodie/application/service/OrderService.java:636]().

**Ordenamiento**: Los productos se ordenan por ingresos totales descendentes para resaltar los más vendidos [src/main/java/com/foodie/application/service/OrderService.java:664]().

**Fuentes**: [src/main/java/com/foodie/application/service/OrderService.java:623-666](), [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:182-212]()

### Flujo de Datos de Estadísticas de Ventas

| Componente | Entrada | Procesamiento | Salida |
| --- | --- | --- | --- |
| `SalesStatisticsComponent` | Rango de fechas de pickers | Selección de pestaña dispara método de carga apropiado | Grilla renderizada con moneda formateada |
| `OrderService.getSalesStatisticsByDate()` | `startDate`, `endDate` | Filtra pedidos COMPLETED, agrupa por fecha, agrega métricas | `List<SalesStatisticsDto>` ordenado por fecha desc |
| `OrderService.getSalesStatisticsByProduct()` | `startDate`, `endDate` | Filtra pedidos COMPLETED, agrupa por producto, agrega métricas | `List<SalesStatisticsDto>` ordenado por ingresos desc |
| Visualización Grilla | lista `SalesStatisticsDto` | Formatea moneda con `$%.2f`, alinea columnas | Grilla interactiva ordenable |

**Gestión de Transacciones**: Ambos métodos de estadísticas usan `@Transactional` para asegurar acceso consistente a datos e inicializar ansiosamente los ítems de pedido [src/main/java/com/foodie/application/service/OrderService.java:569](), [src/main/java/com/foodie/application/service/OrderService.java:623]().

**Manejo de Estado Vacío**: Cuando no existen datos para el rango de fechas, muestra mensaje "No hay datos de ventas disponibles para el rango de fechas seleccionado." [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:156-158](), [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:190-192]().

**Fuentes**: [src/main/java/com/foodie/application/service/OrderService.java:569-666](), [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:29-225]()

### Operaciones de Cierre de Caja

El cierre de caja es un flujo de trabajo de conciliación de fin de día gestionado a través del `CashClosingComponent` (referenciado pero no provisto en archivos). Este flujo de trabajo:

1. **Abre Caja Registradora**: Registra saldo de apertura por método de pago.
2. **Rastrea Ventas Diarias**: Actualizaciones en tiempo real desde la finalización de pedidos.
3. **Cierra Caja Registradora**: Ingresa montos reales contados, calcula diferencias.
4. **Vista Histórica**: Navega cierres pasados con indicadores de varianza codificados por color.

El flujo de trabajo se integra con el flujo de cumplimiento de pedidos rastreando métodos de pago en pedidos completados.

**Servicio Relacionado**: `CashClosingService` proporciona operaciones:

* `openCash()`: Inicializa sesión diaria de efectivo.
* `closeCash()`: Finaliza y registra diferencias.
* `getTodaysCashClosing()`: Recupera sesión actual.

**Fuentes**: Ver [Servicios de Soporte](%234.5) para detalles de `CashClosingService`.