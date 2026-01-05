# Analíticas y Operaciones de Caja

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/ui/MainLayout.java](src/main/java/com/foodie/application/ui/MainLayout.java)
* [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java](src/main/java/com/foodie/application/ui/components/CashClosingComponent.java)
* [src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java](src/main/java/com/foodie/application/ui/components/OrderManagementComponent.java)
* [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java](src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java)

</details>

## Propósito y Alcance

Este documento describe los componentes de UI administrativos para analíticas de negocio y gestión de caja registradora en la aplicación Foodie. Cubre dos componentes principales: `SalesStatisticsComponent` para ver métricas de rendimiento de ventas y `CashClosingComponent` para gestionar operaciones diarias de caja. Estos componentes se renderizan como pestañas dentro de `AdminPanelView` y proporcionan características esenciales de inteligencia de negocio y control financiero.

Para información sobre la estructura general de la interfaz de administración, ver [Tablero de Administración](%235.2.1). Para funcionalidad de gestión de pedidos, ver [UI de Gestión de Pedidos](%235.2.2). Para gestión de productos y menús, ver [UI de Gestión de Productos y Menús](%235.2.3).

---

## Visión General de SalesStatisticsComponent

El `SalesStatisticsComponent` proporciona a los administradores vistas analíticas de los datos de ventas agregados por fecha o producto. Permite el seguimiento de tendencias de ingresos, volúmenes de pedidos y rendimiento de productos a través de rangos de fechas configurables.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:1-226]()

### Arquitectura del Componente

```mermaid
graph TB
    AdminPanel["AdminPanelView<br/>Pestaña: Estadísticas"]
    
    SalesStats["SalesStatisticsComponent"]
    
    Header["createHeader()<br/>H2: 'Estadísticas de Ventas'"]
    
    FilterSection["createFilterSection()"]
    DatePickers["DatePicker<br/>startDatePicker, endDatePicker"]
    SearchButton["Botón: 'Buscar'<br/>VaadinIcon.SEARCH"]
    Tabs["Tabs<br/>statisticsTabs"]
    TabDate["Pestaña: 'Por Fecha'"]
    TabProduct["Pestaña: 'Por Producto'"]
    
    ContentContainer["VerticalLayout<br/>contentContainer"]
    StatsGrid["Grid&lt;SalesStatisticsDto&gt;<br/>statisticsGrid"]
    NoDataMsg["Párrafo<br/>noDataMessage"]
    
    OrderService["OrderService"]
    
    AdminPanel --> SalesStats
    SalesStats --> Header
    SalesStats --> FilterSection
    SalesStats --> ContentContainer
    
    FilterSection --> DatePickers
    FilterSection --> SearchButton
    FilterSection --> Tabs
    
    Tabs --> TabDate
    Tabs --> TabProduct
    
    ContentContainer --> StatsGrid
    ContentContainer --> NoDataMsg
    
    SalesStats -->|"getSalesStatisticsByDate()"| OrderService
    SalesStats -->|"getSalesStatisticsByProduct()"| OrderService
    
    TabDate -->|"loadStatisticsByDate()"| StatsGrid
    TabProduct -->|"loadStatisticsByProduct()"| StatsGrid

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:29-59](), [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:84-143]()

### Estructura del Componente

El componente está organizado en tres secciones principales renderizadas verticalmente:

| Sección | Componentes | Descripción |
| --- | --- | --- |
| Cabecera | Título `H2` | Muestra "Estadísticas de Ventas" centrado |
| Sección Filtro | Date pickers, botón buscar, pestañas | Controles para selección de rango de fechas y modo de vista |
| Contenedor Contenido | Grilla o mensaje no-data | Muestra tabla de estadísticas o estado vacío |

La sección de filtro se inicializa con un rango de fechas por defecto de los últimos 30 días:

[src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:99-109]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:64-143]()

### Vista de Estadísticas Basadas en Fecha

Cuando se selecciona la pestaña "Por Fecha", las estadísticas se agregan por fecha con las siguientes métricas:

```mermaid
graph LR
    LoadByDate["loadStatisticsByDate()"]
    
    GetDates["startDatePicker.getValue()<br/>endDatePicker.getValue()"]
    
    ServiceCall["orderService.getSalesStatisticsByDate()"]
    
    CheckEmpty{{"statistics.isEmpty()"}}
    
    ShowEmpty["Mostrar noDataMessage"]
    
    BuildGrid["Construir Grid&lt;SalesStatisticsDto&gt;"]
    
    Columns["Columnas:<br/>• Fecha<br/>• Cantidad Vendida<br/>• Ingresos Totales<br/>• Número de Pedidos<br/>• Valor Promedio de Pedido"]
    
    LoadByDate --> GetDates
    GetDates --> ServiceCall
    ServiceCall --> CheckEmpty
    CheckEmpty -->|"Sí"| ShowEmpty
    CheckEmpty -->|"No"| BuildGrid
    BuildGrid --> Columns

```

La grilla muestra cinco columnas mostrando el rendimiento de ventas diario:

[src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:163-171]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:146-177]()

### Vista de Estadísticas Basadas en Producto

Cuando se selecciona la pestaña "Por Producto", las estadísticas se agregan por producto:

```mermaid
graph LR
    LoadByProduct["loadStatisticsByProduct()"]
    
    GetDates["startDatePicker.getValue()<br/>endDatePicker.getValue()"]
    
    ServiceCall["orderService.getSalesStatisticsByProduct()"]
    
    CheckEmpty{{"statistics.isEmpty()"}}
    
    ShowEmpty["Mostrar noDataMessage"]
    
    BuildGrid["Construir Grid&lt;SalesStatisticsDto&gt;"]
    
    Columns["Columnas:<br/>• Nombre del Producto<br/>• Cantidad Vendida<br/>• Ingresos Totales<br/>• Número de Pedidos<br/>• Valor Promedio por Pedido"]
    
    LoadByProduct --> GetDates
    GetDates --> ServiceCall
    ServiceCall --> CheckEmpty
    CheckEmpty -->|"Sí"| ShowEmpty
    CheckEmpty -->|"No"| BuildGrid
    BuildGrid --> Columns

```

La vista de producto permite la identificación de ítems más vendidos e ingresos por producto:

[src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:197-206]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:182-212]()

### Estructura de SalesStatisticsDto

El componente muestra datos usando el `SalesStatisticsDto` que contiene los siguientes campos:

| Campo | Tipo | Usado En Vista Fecha | Usado En Vista Producto |
| --- | --- | --- | --- |
| `date` | `LocalDate` | ✓ | ✗ |
| `productName` | `String` | ✗ | ✓ |
| `quantitySold` | `Integer` | ✓ | ✓ |
| `totalRevenue` | `Double` | ✓ | ✓ |
| `numberOfOrders` | `Integer` | ✓ | ✓ |
| `averageOrderValue` | `Double` | ✓ | ✓ |

Los valores de ingresos se formatean con símbolos de moneda usando `String.format("%.2f €", value)`:

[src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:166-167](), [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:170-171]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:163-206]()

---

## Visión General de CashClosingComponent

El `CashClosingComponent` gestiona el ciclo de vida diario de la caja registradora: abriendo la caja con saldos iniciales, mostrando ventas en tiempo real por método de pago, cerrando la caja con montos reales contados y visualizando cierres históricos con análisis de varianza.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:1-594]()

### Arquitectura del Componente

```mermaid
graph TB
    AdminPanel["AdminPanelView<br/>Pestaña: Control de Caja"]
    
    CashClosing["CashClosingComponent"]
    
    Header["H2: 'Control de Caja'"]
    
    ActionsLayout["HorizontalLayout<br/>actionsLayout"]
    OpenBtn["Botón: 'Apertura de Caja'<br/>VaadinIcon.UNLOCK"]
    CloseBtn["Botón: 'Cierre de Caja'<br/>VaadinIcon.LOCK"]
    
    SalesLayout["VerticalLayout<br/>salesLayout"]
    SalesGrid["Grid&lt;PaymentMethodSale&gt;"]
    StatusSpan["Span: Indicador Estado"]
    
    HistorySection["Sección Cierres Históricos"]
    HistoryGrid["Grid&lt;CashClosingHistoryRow&gt;"]
    
    OpenDialog["openCashDialog()"]
    CloseDialog["closeCashDialog()"]
    SummaryDialog["showClosingSummary()"]
    
    CashService["CashClosingService"]
    
    AdminPanel --> CashClosing
    CashClosing --> Header
    CashClosing --> ActionsLayout
    CashClosing --> SalesLayout
    CashClosing --> HistorySection
    
    ActionsLayout --> OpenBtn
    ActionsLayout --> CloseBtn
    
    SalesLayout --> SalesGrid
    SalesLayout --> StatusSpan
    
    HistorySection --> HistoryGrid
    
    OpenBtn -->|"clic"| OpenDialog
    CloseBtn -->|"clic"| CloseDialog
    CloseDialog -->|"éxito"| SummaryDialog
    
    CashClosing -->|"getTodaysCashClosing()"| CashService
    CashClosing -->|"getTodaysSalesByPaymentMethod()"| CashService
    CashClosing -->|"getAllClosedCashClosings()"| CashService
    OpenDialog -->|"openCash()"| CashService
    CloseDialog -->|"closeCash()"| CashService

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:34-100]()

### Inicialización del Componente y Gestión de Estado

El componente mantiene el estado a través del campo `todaysCash` de tipo `CashClosingDto`:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:39-39]()

El método `refreshCashStatus()` actualiza el componente basado en el estado actual de la caja registradora:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:164-173]()

Este método se llama durante la inicialización y después de operaciones de apertura/cierre de caja.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:39-51](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:164-173]()

### Visualización de Ventas de Hoy

El método `updateSalesDisplay()` renderiza datos de ventas actuales en una grilla mostrando ventas por método de pago:

```mermaid
graph TB
    UpdateSales["updateSalesDisplay()"]
    
    ClearLayout["salesLayout.removeAll()"]
    
    GetSales["cashClosingService.getTodaysSalesByPaymentMethod()"]
    
    CheckEmpty{{"todaysSales.isEmpty()"}}
    
    ShowEmpty["Mostrar 'Sin ventas registradas'"]
    
    CreateGrid["Crear Grid&lt;PaymentMethodSale&gt;"]
    
    AddColumns["Añadir Columnas:<br/>• Método de Pago<br/>• Total Ventas"]
    
    CheckCashState{{"¿estado de todaysCash?"}}
    
    AddOpeningCol["Añadir Columna:<br/>Saldo Inicial"]
    
    AddClosedCols["Añadir Columnas:<br/>• Cantidad Real<br/>• Diferencia"]
    
    AddStatus["Añadir Indicador Estado:<br/>'CAJA ABIERTA' o 'CAJA CERRADA'"]
    
    UpdateSales --> ClearLayout
    ClearLayout --> GetSales
    GetSales --> CheckEmpty
    CheckEmpty -->|"Sí"| ShowEmpty
    CheckEmpty -->|"No"| CreateGrid
    CreateGrid --> AddColumns
    AddColumns --> CheckCashState
    CheckCashState -->|"Abierta"| AddOpeningCol
    CheckCashState -->|"Cerrada"| AddClosedCols
    AddOpeningCol --> AddStatus
    AddClosedCols --> AddStatus

```

La grilla muestra condicionalmente diferentes columnas basado en el estado de la caja registradora:

| Estado Caja | Columnas Mostradas |
| --- | --- |
| Sin registro caja | Método Pago, Total Ventas |
| Abierta (no cerrada) | Método Pago, Total Ventas, Saldo Inicial |
| Cerrada | Método Pago, Total Ventas, Cantidad Real, Diferencia |

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:193-234]()

La columna de diferencia usa codificación por color para resaltar varianzas:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:222-234]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:175-264]()

### Flujo de Trabajo de Apertura de Caja

El diálogo de apertura de caja permite a los administradores establecer saldos iniciales para cada método de pago:

```mermaid
sequenceDiagram
    participant User as Administrador
    participant Btn as Botón "Apertura de Caja"
    participant Dialog as openCashDialog()
    participant Fields as Mapa NumberField
    participant Service as CashClosingService
    participant Component as CashClosingComponent
    
    User->>Btn: Clic
    Btn->>Dialog: Abrir
    Dialog->>Fields: Crear NumberField para cada PaymentMethod
    Note over Fields: CARD, CASH, BIZUM, etc.
    Dialog->>User: Mostrar campos entrada
    User->>Fields: Introducir saldos iniciales
    User->>Dialog: Clic "Abrir Caja"
    Dialog->>Fields: Recolectar valores
    Fields->>Service: openCash(saldoInicial)
    Service-->>Dialog: Éxito
    Dialog->>User: Mostrar notificación éxito
    Dialog->>Component: refreshCashStatus()
    Component->>Component: Actualizar UI para mostrar estado "Abierto"

```

El diálogo crea un `NumberField` para cada valor del enum `PaymentMethod`:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:300-320]()

Los valores recolectados se pasan al servicio como un `Map<String, Double>`:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:327-336]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:284-351]()

### Flujo de Trabajo de Cierre de Caja

El flujo de cierre de caja involucra contar montos reales y calcular varianzas:

```mermaid
sequenceDiagram
    participant User as Administrador
    participant Btn as Botón "Cierre de Caja"
    participant Dialog as closeCashDialog()
    participant Service as CashClosingService
    participant Summary as showClosingSummary()
    participant Component as CashClosingComponent
    
    User->>Btn: Clic
    Btn->>Dialog: Abrir
    Dialog->>Service: getTodaysSalesByPaymentMethod()
    Service-->>Dialog: montosEsperados
    Dialog->>User: Mostrar montos esperados
    Note over Dialog: Pre-llenar campos con valores esperados
    Dialog->>User: Mostrar campos entrada para montos reales
    User->>Dialog: Introducir montos reales contados
    User->>Dialog: Opcionalmente añadir notas
    User->>Dialog: Clic "Cerrar Caja"
    Dialog->>Service: closeCash(montosReales, notas)
    Service-->>Dialog: CashClosingDto con diferencias
    Dialog->>Summary: showClosingSummary(resultado)
    Summary->>User: Mostrar reporte varianza
    Dialog->>Component: refreshCashStatus()
    Component->>Component: Actualizar UI para mostrar estado "Cerrado"

```

El diálogo de cierre muestra montos esperados antes de recolectar montos reales:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:366-378]()

Los montos reales se pre-llenan con valores esperados para conveniencia:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:398-398]()

El campo de notas permite añadir observaciones sobre discrepancias:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:410-418]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:353-453]()

### Diálogo Resumen de Cierre

Después de cerrar, un diálogo de resumen muestra los resultados de la conciliación:

| Columna | Descripción | Formato |
| --- | --- | --- |
| Método | Nombre método pago | Texto plano |
| Esperado | Monto esperado de ventas | formato `"%.2f €"` |
| Real | Monto real contado | formato `"%.2f €"` |
| Diferencia | Varianza (real - esperado) | Color: verde si positivo, rojo si negativo |

El resumen se construye desde el `CashClosingDto` devuelto por el servicio:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:494-501]()

Lógica de codificación de color para diferencias:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:482-490]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:455-518]()

### Grilla de Cierres Históricos

La sección de cierres históricos muestra cierres de caja pasados con indicadores de varianza codificados por color:

```mermaid
graph LR
    HistSection["Sección Cierres Históricos"]
    
    LoadHistory["loadHistoricalClosings()"]
    
    GetClosings["cashClosingService.getAllClosedCashClosings()"]
    
    CheckEmpty{{"closedClosings.isEmpty()"}}
    
    ShowEmpty["Mostrar 'No hay cierres de caja registrados'"]
    
    CreateGrid["Crear Grid&lt;CashClosingHistoryRow&gt;"]
    
    AddDateCol["Añadir Columna: Fecha"]
    
    AddMethodCols["Añadir Columnas:<br/>Una por PaymentMethod<br/>(CARD, CASH, BIZUM, etc.)"]
    
    ColorCode["Codificar color diferencias:<br/>• Verde si > 0.01<br/>• Rojo si < -0.01<br/>• Normal si dentro de tolerancia"]
    
    HistSection --> LoadHistory
    LoadHistory --> GetClosings
    GetClosings --> CheckEmpty
    CheckEmpty -->|"Sí"| ShowEmpty
    CheckEmpty -->|"No"| CreateGrid
    CreateGrid --> AddDateCol
    AddDateCol --> AddMethodCols
    AddMethodCols --> ColorCode

```

La grilla crea dinámicamente una columna por método de pago:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:123-143]()

Lógica de codificación de color con umbral de tolerancia:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:128-135]()

La clase auxiliar `CashClosingHistoryRow` agrega diferencias por fecha:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:569-592]()

Los datos se ordenan por fecha en orden descendente (más recientes primero):

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:158-158]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:102-162](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:569-592]()

### Estructura de CashClosingDto

El componente interactúa con el servicio usando `CashClosingDto` que contiene:

| Campo | Tipo | Propósito |
| --- | --- | --- |
| `date` | `LocalDate` | Fecha del cierre de caja |
| `openingBalance` | `Map<String, Double>` | Montos iniciales por método de pago |
| `expectedAmount` | `Map<String, Double>` | Ventas calculadas por método de pago |
| `realAmount` | `Map<String, Double>` | Montos reales contados por método de pago |
| `difference` | `Map<String, Double>` | Varianzas (real - esperado) por método de pago |
| `isClosed` | `Boolean` | Si la caja registradora está cerrada |
| `notes` | `String` | Observaciones opcionales sobre el cierre |

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:39-39](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:166-166]()

### Gestión de Estado de Botones de Acción

El componente muestra dinámicamente el botón "Apertura de Caja" o "Cierre de Caja" basado en el estado actual:

```mermaid
graph TB
    UpdateActions["updateActions()"]
    
    ClearLayout["actionsLayout.removeAll()"]
    
    CheckState{{"todaysCash == null ||<br/>todaysCash.getIsClosed()"}}
    
    ShowOpen["Mostrar Botón 'Apertura de Caja'<br/>• ButtonVariant.LUMO_SUCCESS<br/>• VaadinIcon.UNLOCK"]
    
    ShowClose["Mostrar Botón 'Cierre de Caja'<br/>• ButtonVariant.LUMO_ERROR<br/>• VaadinIcon.LOCK"]
    
    UpdateActions --> ClearLayout
    ClearLayout --> CheckState
    CheckState -->|"Sí"| ShowOpen
    CheckState -->|"No"| ShowClose

```

Estilizado de botones e iconos:

[src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:271-281]()

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:266-282]()

---

## Integración con Panel Admin

Ambos componentes son instanciados y añadidos a `AdminPanelView` como pestañas:

| Nombre Pestaña | Componente | Dependencias Servicio |
| --- | --- | --- |
| Estadísticas | `SalesStatisticsComponent` | `OrderService` |
| Control de Caja | `CashClosingComponent` | `CashClosingService` |

Los componentes reciben instancias de servicio a través de inyección por constructor cuando el panel admin los inicializa. El panel admin es responsable de mantener las referencias de servicio y pasarlas a los componentes.

**Fuentes:** Basado en patrones arquitectónicos de [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:39-40](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:41-42]()

---

## Servicios de Soporte

### Integración OrderService

El `SalesStatisticsComponent` depende de métodos de `OrderService`:

| Método | Tipo Retorno | Descripción |
| --- | --- | --- |
| `getSalesStatisticsByDate(LocalDate, LocalDate)` | `List<SalesStatisticsDto>` | Retorna estadísticas agregadas por fecha |
| `getSalesStatisticsByProduct(LocalDate, LocalDate)` | `List<SalesStatisticsDto>` | Retorna estadísticas agregadas por producto |

**Fuentes:** [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:152-152](), [src/main/java/com/foodie/application/ui/components/SalesStatisticsComponent.java:186-186]()

### Integración CashClosingService

El `CashClosingComponent` depende de métodos de `CashClosingService`:

| Método | Tipo Retorno | Descripción |
| --- | --- | --- |
| `getTodaysCashClosing()` | `CashClosingDto` | Retorna estado de caja del día actual |
| `getTodaysSalesByPaymentMethod()` | `Map<String, Double>` | Retorna totales de ventas por método de pago |
| `getAllClosedCashClosings()` | `List<CashClosingDto>` | Retorna registros históricos de caja cerrada |
| `openCash(Map<String, Double>)` | `void` | Abre caja registradora con saldos iniciales |
| `closeCash(Map<String, Double>, String)` | `CashClosingDto` | Cierra caja registradora con montos reales |

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:166-166](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:178-178](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:103-103](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:332-332](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:433-433]()