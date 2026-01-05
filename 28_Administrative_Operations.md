# Operaciones Administrativas

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/ui/MainLayout.java](src/main/java/com/foodie/application/ui/MainLayout.java)
* [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java](src/main/java/com/foodie/application/ui/components/CashClosingComponent.java)
* [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java](src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java)
* [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java](src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java)
* [src/main/java/com/foodie/application/ui/views/AdminPanelView.java](src/main/java/com/foodie/application/ui/views/AdminPanelView.java)

</details>

## Propósito y Alcance

Esta página documenta los flujos de trabajo administrativos diarios realizados por los administradores del restaurante en el sistema Foodie. Cubre las tareas operativas requeridas para gestionar el negocio, incluyendo el mantenimiento del catálogo, configuración del menú y conciliación financiera.

Para información sobre la estructura y componentes de la interfaz de usuario administrativa, ver [Interfaz de Administración](%235.2). Para flujos de trabajo de cumplimiento de pedidos, ver [Flujo de Cumplimiento de Pedido](%237.2). Para operaciones orientadas al cliente, ver [Flujo de Pedido del Cliente](%237.1).

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:1-225]()

---

## Visión General de Tareas Administrativas

El panel de administración de Foodie proporciona acceso a siete áreas de gestión distintas a través de una interfaz con pestañas implementada en `AdminPanelView`. Las operaciones administrativas caen en cuatro categorías principales:

| Categoría | Pestaña | Servicio Primario | Operaciones Clave |
| --- | --- | --- | --- |
| **Gestión de Catálogo** | Productos | `ProductService` | Crear, actualizar, eliminar productos; gestionar alérgenos e ingredientes |
| **Configuración de Menú** | Menús | `MenuService`, `MenuItemService` | Crear menús, vincular productos, establecer descuentos e ítems destacados |
| **Operaciones Financieras** | Control de Caja | `CashClosingService` | Abrir/cerrar caja registradora, conciliar pagos |
| **Inteligencia de Negocio** | Estadísticas | `OrderService` | Ver analíticas de ventas, reportes de ingresos |
| **Procesamiento de Pedidos** | Pedidos | `OrderService` | Actualizar estado de pedido, procesar pagos (ver [Flujo de Cumplimiento de Pedido](%237.2)) |
| **Administración de Usuarios** | Usuarios | `UserService` | Gestionar cuentas de usuario y roles |
| **Info del Negocio** | Establecimiento | `EstablishmentService` | Actualizar detalles del restaurante |

Los flujos de trabajo administrativos se inician a través de `AdminPanelView`, la cual instancia componentes de gestión bajo demanda basado en la selección de la pestaña [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:140-157]().

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:41-89]()

---

## Operaciones Diarias de Caja

### Flujo de Apertura de Caja

Cada día de negocio comienza con una operación de apertura de caja que establece el saldo inicial para cada método de pago. Este flujo de trabajo es gestionado por `CashClosingComponent` y ejecutado a través de `CashClosingService`.

```mermaid
flowchart TD
    Start([Admin Navega a<br/>Pestaña Control de Caja])
    
    Start --> CheckStatus{Verificación<br/>Estado Caja}
    
    CheckStatus -->|Sin Caja Abierta| ShowOpenBtn["Mostrar Botón 'Apertura de Caja'<br/>(CashClosingComponent:270-274)"]
    
    ShowOpenBtn --> ClickOpen[Admin Clickea Botón Abrir]
    
    ClickOpen --> OpenDialog["Mostrar Diálogo Apertura<br/>openCashDialog()"]
    
    OpenDialog --> EnterBalances["Admin Ingresa Saldos Iniciales:<br/>• CASH<br/>• CARD<br/>• ONLINE_PAYMENT"]
    
    EnterBalances --> Validate{Validar<br/>Entradas}
    
    Validate -->|Inválido| ShowError["Mostrar Notificación Error"]
    ShowError --> EnterBalances
    
    Validate -->|Válido| CallService["CashClosingService.openCash()<br/>Map<String, Double> openingBalance"]
    
    CallService --> CreateRecord["Crear Entidad CashClosing:<br/>• date = hoy<br/>• openingBalance = entradas<br/>• isClosed = false"]
    
    CreateRecord --> SaveDB["Persistir a Base de Datos<br/>CashClosingRepository.save()"]
    
    SaveDB --> ShowSuccess["Mostrar Notificación Éxito<br/>'Caja abierta exitosamente'"]
    
    ShowSuccess --> RefreshUI["Refrescar Visualización Estado Caja<br/>refreshCashStatus()"]
    
    RefreshUI --> DisplayOpen["Mostrar Estado Caja Abierta:<br/>• Mostrar ventas por método pago<br/>• Mostrar saldos iniciales<br/>• Mostrar botón 'Cierre de Caja'"]
    
    DisplayOpen --> End([Caja Abierta<br/>Lista para Ventas])
    
    CheckStatus -->|Caja Ya Abierta| DisplayOpen

```

**Entrada de Saldo Inicial**

El diálogo de apertura presenta campos de entrada para cada valor del enum `PaymentMethod` [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:298-320](). El administrador ingresa el conteo de efectivo físico y verifica los saldos de terminales de tarjeta. Estos valores se almacenan en un `Map<String, Double>` con clave por nombre de método de pago.

El método de servicio `CashClosingService.openCash(Map<String, Double> openingBalance)` crea una nueva entidad `CashClosing` con `isClosed = false` y la persiste. El sistema valida que no exista otro registro de caja abierta para la fecha actual.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:284-351](), [src/main/java/com/foodie/application/service/CashClosingService.java]()

---

### Flujo de Cierre de Caja y Conciliación

Al final de cada día de negocio, los administradores cierran la caja registradora comparando los totales de ventas esperados contra los montos reales contados. El sistema calcula varianzas y genera un reporte de conciliación.

```mermaid
flowchart TD
    Start([Admin Clickea<br/>Botón 'Cierre de Caja'])
    
    Start --> OpenDialog["openCashDialog()<br/>Mostrar Diálogo Cierre"]
    
    OpenDialog --> ShowExpected["Mostrar Montos Esperados:<br/>CashClosingService.getTodaysSalesByPaymentMethod()"]
    
    ShowExpected --> LoadFields["Pre-llenar Campos Monto Real<br/>con Valores Esperados"]
    
    LoadFields --> AdminCount[Admin Cuenta Efectivo Físico<br/>y Verifica Montos Tarjeta]
    
    AdminCount --> EnterReal["Ingresar Montos Reales:<br/>• CASH: billetes/monedas contados<br/>• CARD: total terminal<br/>• ONLINE_PAYMENT: verificado"]
    
    EnterReal --> EnterNotes["Opcionalmente Ingresar Notas<br/>TextArea para observaciones"]
    
    EnterNotes --> Submit[Admin Clickea<br/>'Cerrar Caja']
    
    Submit --> CallService["CashClosingService.closeCash()<br/>realAmounts, notes"]
    
    CallService --> FetchRecord["Obtener CashClosing de Hoy<br/>getTodaysCashClosing()"]
    
    FetchRecord --> FetchSales["Obtener Ventas Esperadas:<br/>OrderRepository filtrado por:<br/>• date = hoy<br/>• status = COMPLETED<br/>• groupBy(paymentMethod)"]
    
    FetchSales --> CalcDiff["Calcular Diferencias:<br/>diferencia[metodo] = real - esperado"]
    
    CalcDiff --> UpdateRecord["Actualizar CashClosing:<br/>• realAmount = entradas<br/>• expectedAmount = ventas<br/>• difference = calculado<br/>• isClosed = true<br/>• notes = entradas"]
    
    UpdateRecord --> PersistDB["Guardar a Base de Datos<br/>CashClosingRepository.save()"]
    
    PersistDB --> ShowSummary["Mostrar Diálogo Resumen Cierre<br/>showClosingSummary(CashClosingDto)"]
    
    ShowSummary --> RenderGrid["Renderizar Grilla Resumen:<br/>Método | Esperado | Real | Diferencia"]
    
    RenderGrid --> ColorCode["Codificar Color Diferencias:<br/>• Verde: varianza positiva<br/>• Rojo: varianza negativa<br/>• Negro: coincidencia exacta"]
    
    ColorCode --> DisplayNotes["Mostrar Notas<br/>si se proporcionaron"]
    
    DisplayNotes --> End([Caja Cerrada<br/>Conciliación Completa])

```

**Cálculo de Varianza**

El sistema calcula varianzas usando la fórmula: `diferencia = montoReal - montoEsperado` [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:494-501](). Las diferencias positivas indican excedentes de caja (verde), mientras que las diferencias negativas indican faltantes (rojo) [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:482-489]().

**Seguimiento Histórico**

Las conciliaciones de caja cerrada se muestran en una grilla histórica, mostrando varianzas diarias a través de todos los métodos de pago [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:102-162](). Esto permite a los administradores identificar patrones en la precisión del manejo de efectivo a lo largo del tiempo.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:353-453](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:455-518]()

---

## Gestión de Catálogo de Productos

### Flujo de Creación de Productos

Los administradores crean nuevos productos a través del `ProductManagementComponent`, el cual proporciona un diálogo de múltiples pasos para ingresar detalles del producto, alérgenos e ingredientes.

```mermaid
flowchart TD
    Start([Admin Navega a<br/>Pestaña Productos])
    
    Start --> LoadGrid["ProductManagementComponent<br/>carga ProductService.getAllProductsAsDto()"]
    
    LoadGrid --> DisplayGrid["Mostrar Grilla Productos:<br/>ID, Nombre, Descripción,<br/>Precio, Ingredientes"]
    
    DisplayGrid --> ClickAdd[Admin Clickea<br/>'Crear Nuevo Producto']
    
    ClickAdd --> OpenDialog["openAddProductDialog()<br/>Ancho Diálogo: 600px"]
    
    OpenDialog --> EnterBasic["Ingresar Información Básica:<br/>• nameField (requerido)<br/>• descriptionField<br/>• priceField (requerido, min=0)<br/>• imageUrlField"]
    
    EnterBasic --> SelectAllergens["Seleccionar Alérgenos:<br/>AllergenService.getAllAllergens()<br/>Mostrar como Checkboxes"]
    
    SelectAllergens --> AddNewAllergen{¿Necesita Nuevo<br/>Alérgeno?}
    
    AddNewAllergen -->|Sí| CreateAllergen["Ingresar nombre alérgeno<br/>AllergenService.createAllergen()"]
    CreateAllergen --> SelectAllergens
    
    AddNewAllergen -->|No| SelectIngredients
    
    SelectIngredients["Seleccionar Ingredientes:<br/>• ComboBox con existentes<br/>IngredientService.getAllIngredients()"]
    
    SelectIngredients --> AddIngredient{¿Añadir a<br/>Producto?}
    
    AddIngredient -->|Sí| AppendList["Adjuntar a Set selectedIngredients<br/>Mostrar con botón remover"]
    AppendList --> SelectIngredients
    
    AddIngredient -->|No| NewIngredient{¿Crear<br/>Nuevo?}
    
    NewIngredient -->|Sí| EnterNew["Ingresar nuevo nombre ingrediente<br/>Añadir a selectedIngredients"]
    EnterNew --> SelectIngredients
    
    NewIngredient -->|No| Validate
    
    Validate{Validar<br/>Campos<br/>Requeridos}
    
    Validate -->|Inválido| ShowError["Mostrar Notificación Error<br/>'Por favor completa los<br/>campos obligatorios'"]
    ShowError --> EnterBasic
    
    Validate -->|Válido| CallService["ProductService.createProductWithAllergenNamesAndIngredients()<br/>nombre, descripción, precio,<br/>imageUrl, nombresAlérgenos, ingredientes"]
    
    CallService --> CreateProduct["Crear Entidad Producto<br/>Product.builder().name().price()..."]
    
    CreateProduct --> ProcessIngredients["IngredientService.findOrCreateByNames()<br/>Maneja nuevos ingredientes"]
    
    ProcessIngredients --> LinkAllergens["Vincular Alérgenos:<br/>ProductAllergenRepository.save()<br/>para cada alérgeno"]
    
    LinkAllergens --> LinkIngredients["Vincular Ingredientes:<br/>ProductIngredientRepository.save()<br/>para cada ingrediente"]
    
    LinkIngredients --> PersistProduct["ProductRepository.save()"]
    
    PersistProduct --> ShowSuccess["Mostrar Notificación Éxito<br/>'Producto creado exitosamente'"]
    
    ShowSuccess --> CloseDialog[Cerrar Diálogo]
    
    CloseDialog --> RefreshGrid["Recargar Productos:<br/>loadProducts()"]
    
    RefreshGrid --> End([Producto Creado<br/>Visible en Grilla])

```

**Gestión de Alérgenos e Ingredientes**

El diálogo de creación de producto integra la gestión de alérgenos e ingredientes en línea. Los administradores pueden seleccionar de opciones existentes o crear nuevas sin salir del diálogo [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:160-223]().

Los nuevos alérgenos se crean vía `AllergenService.createAllergen(name)` [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:192-207](), y los nuevos ingredientes son manejados por `IngredientService.findOrCreateByNames()` el cual crea automáticamente ingredientes faltantes [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:273-313]().

**Interfaz de Selección de Ingredientes**

La selección de ingredientes usa un `ComboBox` poblado con ingredientes existentes más entrada de texto manual [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:230-269](). Los ingredientes seleccionados se muestran como chips removibles, permitiendo a los administradores ajustar fácilmente la lista de ingredientes antes de guardar.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:136-349](), [src/main/java/com/foodie/application/service/ProductService.java]()

---

### Operaciones de Actualización y Eliminación de Productos

| Operación | Método Diálogo | Método Servicio | Características Clave |
| --- | --- | --- | --- |
| **Editar Producto** | `openEditProductDialog()` | `ProductService.updateProductWithAllergenNamesAndIngredients()` | Pre-carga todos los campos incluyendo alérgenos e ingredientes existentes |
| **Eliminar Producto** | `openDeleteProductDialog()` | `ProductService.removeProduct()` | Diálogo de confirmación con visualización de nombre del producto |
| **Gestionar Ingredientes** | `openManageIngredientsDialog()` | `IngredientService.deleteIngredient()` | Vista basada en grilla con acciones de eliminación |

El flujo de edición refleja la creación pero precarga datos existentes [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:351-591](). El método de servicio maneja las actualizaciones transaccionalmente, removiendo antiguas asociaciones y creando nuevas basadas en los conjuntos enviados de nombres de alérgenos y nombres de ingredientes.

La eliminación de producto usa un `ConfirmDialog` para prevenir remoción accidental [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:593-609](). El servicio realiza la eliminación en cascada para remover registros asociados de `ProductAllergen` y `ProductIngredient`.

**Diálogo de Gestión de Ingredientes**

Una interfaz de gestión separada permite a los administradores ver todos los ingredientes registrados en una grilla y eliminar los no usados [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:630-711](). Esto es accesible vía el botón "Gestionar Ingredientes" en la pantalla principal de gestión de productos.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:351-711]()

---

## Flujo de Configuración de Menú

### Gestión de Menú e Ítems de Menú

Los menús en Foodie son colecciones de productos con metadatos opcionales (estado destacado, descuentos). El flujo de configuración involucra dos niveles: gestión de menú y gestión de ítems de menú.

```mermaid
flowchart TD
    Start([Admin Navega a<br/>Pestaña Menús])
    
    Start --> LoadMenus["MenuManagementComponent<br/>MenuService.getMenus()"]
    
    LoadMenus --> DisplayGrid["Mostrar Grilla Menús:<br/>ID, Nombre, Acciones"]
    
    DisplayGrid --> ChooseAction{Acción<br/>Admin}
    
    ChooseAction -->|Crear Menú| CreateMenu
    ChooseAction -->|Editar Menú| EditMenu
    ChooseAction -->|Eliminar Menú| DeleteMenu
    ChooseAction -->|Gestionar Ítems| ManageItems
    
    CreateMenu["Clic 'Crear Nuevo Menú'<br/>openAddMenuDialog()"]
    CreateMenu --> EnterMenuName["Ingresar Nombre Menú<br/>TextField (requerido)"]
    EnterMenuName --> ValidateMenu{¿Válido?}
    ValidateMenu -->|No| ShowMenuError["Mostrar Notificación Error"]
    ShowMenuError --> EnterMenuName
    ValidateMenu -->|Sí| SaveMenu["MenuService.addMenu()<br/>nombre, lista ítems vacía"]
    SaveMenu --> RefreshMenus["Recargar Grilla Menú<br/>loadMenus()"]
    
    EditMenu["Clic Botón Editar<br/>openEditMenuDialog()"]
    EditMenu --> UpdateName["Modificar Nombre Menú"]
    UpdateName --> SaveUpdate["MenuService.updateMenuName()<br/>menuId, nuevoNombre"]
    SaveUpdate --> RefreshMenus
    
    DeleteMenu["Clic Botón Eliminar<br/>openDeleteMenuDialog()"]
    DeleteMenu --> ConfirmDelete{Confirmar<br/>Eliminación}
    ConfirmDelete -->|No| DisplayGrid
    ConfirmDelete -->|Sí| RemoveMenu["MenuService.deleteMenu()<br/>menuId"]
    RemoveMenu --> RefreshMenus
    
    RefreshMenus --> DisplayGrid
    
    ManageItems["Clic 'Ver Ítems'<br/>openMenuItemsDialog()"]
    
    ManageItems --> LoadItems["MenuService.getMenuItemsForDisplay()<br/>menuId"]
    
    LoadItems --> DisplayItems["Mostrar Grilla Ítems Menú:<br/>Nombre Producto, Precio,<br/>Destacado, Descuento %"]
    
    DisplayItems --> ItemAction{Acción<br/>Ítem}
    
    ItemAction -->|Añadir| AddItem
    ItemAction -->|Editar| EditItem
    ItemAction -->|Eliminar| DeleteItem
    
    AddItem["Clic 'Agregar Ítem'<br/>openAddMenuItemDialog()"]
    AddItem --> SelectProduct["Seleccionar de ComboBox:<br/>ProductService.getAllProductsAsDto()"]
    SelectProduct --> SetMetadata["Establecer Metadatos Ítem:<br/>• featuredCheckbox<br/>• discountField (0-100)"]
    SetMetadata --> SaveItem["MenuItemService.addMenuItem()<br/>productId, menuId,<br/>destacado, descuento"]
    SaveItem --> RefreshItems["Recargar Grilla Ítems<br/>loadMenuItemsInDialog()"]
    
    EditItem["Clic Botón Editar<br/>openEditMenuItemDialog()"]
    EditItem --> ModifyMetadata["Modificar Destacado/Descuento<br/>Producto es solo lectura"]
    ModifyMetadata --> UpdateItem["MenuItemService.updateMenuItemByMenuAndProduct()<br/>menuId, productId,<br/>destacado, descuento"]
    UpdateItem --> RefreshItems
    
    DeleteItem["Clic Botón Eliminar<br/>Confirmación en línea"]
    DeleteItem --> RemoveItem["MenuItemService.deleteMenuItem()<br/>menuId, productId"]
    RemoveItem --> RefreshItems
    
    RefreshItems --> DisplayItems
    
    DisplayItems --> CloseItemDialog[Cerrar Diálogo Ítems]
    CloseItemDialog --> DisplayGrid
    
    DisplayGrid --> End([Configuración Menú<br/>Completa])

```

**Creación de Menú**

La creación de menú es mínima—solo se requiere un nombre [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:127-163](). El menú se crea vacío y los productos se añaden posteriormente a través de la interfaz de ítems de menú.

**Configuración de Ítem de Menú**

Los ítems de menú vinculan productos a menús con dos propiedades opcionales:

* `featured`: Flag booleano marcando productos para exhibición especial.
* `discountPercentage`: Entero 0-100 indicando porcentaje de descuento.

Estas propiedades se gestionan a través de diálogos dedicados [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:293-343]() que precargan campos para edición [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:345-394]().

**Integración de Capa de Servicio**

El flujo de trabajo integra tres servicios:

* `MenuService`: Gestiona entidades `Menu` y recupera DTOs de visualización.
* `MenuItemService`: Gestiona registros de unión `MenuItem`.
* `ProductService`: Proporciona catálogo de productos para selección.

El `MenuItemService` maneja la relación muchos-a-muchos entre menús y productos, almacenando atributos adicionales (`featured`, `discountPercentage`) en la entidad de unión.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:1-413](), [src/main/java/com/foodie/application/service/MenuService.java](), [src/main/java/com/foodie/application/service/MenuItemService.java]()

---

## Sesión Administrativa y Control de Acceso

### Acceso al Panel Admin

Las operaciones administrativas requieren autenticación con un rol de admin. El `MainLayout` verifica el rol del usuario y muestra condicionalmente el enlace al panel de administración en el menú de usuario [src/main/java/com/foodie/application/ui/MainLayout.java:96-101]().

```mermaid
flowchart LR
    User["Autenticación Usuario<br/>UserService.getCurrentUser()"]
    
    User --> CheckRole{Verificación Rol:<br/>role.getName()<br/>== 'admin'?}
    
    CheckRole -->|No| RegularMenu["Menú Usuario Estándar:<br/>• Perfil<br/>• Mis Pedidos<br/>• Cerrar Sesión"]
    
    CheckRole -->|Sí| AdminMenu["Menú Usuario Admin:<br/>• Perfil<br/>• Mis Pedidos<br/>• Panel Admin<br/>• Cerrar Sesión"]
    
    AdminMenu --> Navigate["Navegar a '/admin'<br/>@Route('admin')"]
    
    Navigate --> LoadPanel["AdminPanelView<br/>Inyección Constructor:<br/>9 Dependencias Servicio"]
    
    LoadPanel --> InitTabs["Inicializar Navegación Pestañas:<br/>7 Pestañas con Iconos"]
    
    InitTabs --> DefaultTab["Mostrar Pestaña Predeterminada:<br/>showMenusTab()"]
    
    DefaultTab --> ContentContainer["contentContainer<br/>VerticalLayout"]
    
    RegularMenu --> NoAccess[Sin Acceso Admin]

```

**Inyección de Dependencias de Servicio**

El constructor `AdminPanelView` recibe nueve dependencias de servicio vía inyección de dependencias de Spring [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:57-69]():

| Servicio | Propósito |
| --- | --- |
| `MenuService` | Operaciones CRUD de menú |
| `MenuItemService` | Vinculación menú-producto |
| `ProductService` | Gestión de catálogo de productos |
| `OrderService` | Datos de pedidos y estadísticas |
| `AllergenService` | Gestión de datos de alérgenos |
| `IngredientService` | Gestión de datos de ingredientes |
| `UserService` | Gestión de cuentas de usuario |
| `CashClosingService` | Operaciones de caja registradora |
| `EstablishmentService` | Información del negocio |

Cada pestaña instancia perezosamente su componente de gestión correspondiente con los servicios requeridos [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:166-224]().

**Fuentes:** [src/main/java/com/foodie/application/ui/MainLayout.java:76-127](), [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:41-89]()

---

## Resumen del Flujo de Trabajo Administrativo Diario

Un día típico de operaciones administrativas sigue este patrón:

```mermaid
flowchart TD
    Start([Inicio Día de Negocio])
    
    Start --> Login["Login Admin<br/>Navegar a Panel Admin"]
    
    Login --> OpenCash["1. Abrir Caja Registradora<br/>CashClosingComponent<br/>Ingresar saldos iniciales"]
    
    OpenCash --> CheckInventory["2. Revisar Catálogo Productos<br/>ProductManagementComponent<br/>Añadir/Actualizar productos según necesidad"]
    
    CheckInventory --> UpdateMenus["3. Configurar Menús Diarios<br/>MenuManagementComponent<br/>Establecer ítems destacados, descuentos"]
    
    UpdateMenus --> ProcessOrders["4. Procesar Pedidos Entrantes<br/>OrderManagementComponent<br/>Actualizar estados de pedido<br/>(ver Flujo de Cumplimiento de Pedido)"]
    
    ProcessOrders --> MonitorSales["5. Monitorear Ventas<br/>SalesStatisticsComponent<br/>Seguimiento de ingresos en tiempo real"]
    
    MonitorSales --> HandleIssues["6. Manejar Excepciones<br/>• Consultas clientes<br/>• Cancelaciones pedidos<br/>• Problemas pago"]
    
    HandleIssues --> EndOfDay{¿Fin del Día<br/>de Negocio?}
    
    EndOfDay -->|No| ProcessOrders
    
    EndOfDay -->|Sí| CloseCash["7. Cerrar Caja Registradora<br/>CashClosingComponent<br/>Contar efectivo, conciliar"]
    
    CloseCash --> ReviewReport["8. Revisar Reporte Cierre<br/>Verificar varianzas<br/>Documentar discrepancias"]
    
    ReviewReport --> End([Fin Día de Negocio])

```

**Operaciones Continuas**

A lo largo del día, los administradores también pueden:

* Responder a actualizaciones de perfil de clientes y problemas de cuenta vía `UserManagementComponent`.
* Actualizar información del establecimiento (horarios, detalles de contacto) vía `EstablishmentManagementComponent`.
* Generar reportes de ventas ad-hoc vía `SalesStatisticsComponent`.

**Puntos de Integración**

Las operaciones administrativas se integran con otros flujos de trabajo:

* **Cumplimiento de Pedido**: Los administradores actualizan estados de pedido desde PENDING hasta COMPLETED (ver [Flujo de Cumplimiento de Pedido](%237.2)).
* **Servicio al Cliente**: Manejar cancelaciones de pedido y reembolsos a través de la gestión de pedidos.
* **Inventario**: La disponibilidad de productos afecta la navegación del menú del cliente (ver [Flujo de Pedido del Cliente](%237.1)).

**Fuentes:** [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:1-225](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:1-595](), [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:1-713](), [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:1-413]()