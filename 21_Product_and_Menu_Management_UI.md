# UI de Gestión de Productos y Menús

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java](src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java)
* [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java](src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java)

</details>

## Propósito y Alcance

Este documento describe los componentes de interfaz de usuario administrativa para gestionar el catálogo de productos y configuraciones de menú en la aplicación Foodie. Cubre las clases `ProductManagementComponent` y `MenuManagementComponent`, las cuales proporcionan operaciones CRUD para productos, menús y sus asociaciones. Estos componentes están embebidos dentro del Panel de Administración como pestañas y permiten a los administradores configurar las ofertas del restaurante, gestionar información de alérgenos e ingredientes, y definir estructuras de menú con ítems destacados y descuentos.

Para información sobre la estructura general de la interfaz de administración y navegación, ver [Tablero de Administración](%235.2.1). Para interfaces de gestión de pedidos y usuarios, ver [UI de Gestión de Pedidos](%235.2.2). Para analíticas y operaciones de caja, ver [Analíticas y Operaciones de Caja](%235.2.4).

---

## Visión General de la Arquitectura de Componentes

La UI de gestión de productos y menús consta de dos componentes principales de Vaadin que se integran con las clases de la capa de servicio para proporcionar capacidades administrativas de gestión de catálogo.

```mermaid
graph TB
    subgraph "Estructura Pestaña Panel Admin"
        AdminPanel["AdminPanelView"]
        ProductTab["Pestaña Productos"]
        MenuTab["Pestaña Menús"]
    end
    
    subgraph "Componentes UI"
        ProductMgmt["ProductManagementComponent"]
        MenuMgmt["MenuManagementComponent"]
    end
    
    subgraph "Dependencias Capa Servicio"
        ProductService["ProductService"]
        AllergenService["AllergenService"]
        IngredientService["IngredientService"]
        MenuService["MenuService"]
        MenuItemService["MenuItemService"]
    end
    
    subgraph "Objetos Transferencia Datos"
        ProductDto["ProductDto"]
        MenuDto["MenuDto"]
        MenuItemDisplayDto["MenuItemDisplayDto"]
        AllergenDto["AllergenDto"]
    end
    
    AdminPanel --> ProductTab
    AdminPanel --> MenuTab
    ProductTab --> ProductMgmt
    MenuTab --> MenuMgmt
    
    ProductMgmt --> ProductService
    ProductMgmt --> AllergenService
    ProductMgmt --> IngredientService
    
    MenuMgmt --> MenuService
    MenuMgmt --> MenuItemService
    MenuMgmt --> ProductService
    
    ProductService -.retorna.-> ProductDto
    MenuService -.retorna.-> MenuDto
    MenuService -.retorna.-> MenuItemDisplayDto
    AllergenService -.retorna.-> AllergenDto

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:32-52](), [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:35-55]()

---

## ProductManagementComponent

La clase `ProductManagementComponent` proporciona una funcionalidad completa de gestión del catálogo de productos. Se instancia con tres dependencias de servicio y extiende `VerticalLayout` para proporcionar una interfaz de gestión a pantalla completa.

### Inicialización del Componente

| Elemento | Tipo | Propósito |
| --- | --- | --- |
| `productsGrid` | `Grid<ProductDto>` | Muestra todos los productos con columnas para ID, nombre, descripción, precio, ingredientes y acciones |
| `allProducts` | `List<ProductDto>` | Lista de productos en caché para filtrado del lado del cliente |
| Campo de búsqueda | `TextField` | Filtra productos por nombre en tiempo real |
| Botón añadir producto | `Button` | Abre diálogo para crear nuevos productos |
| Botón gestionar ingredientes | `Button` | Abre diálogo para ver/eliminar ingredientes |

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:32-134]()

### Configuración de la Grilla de Productos

La grilla muestra información del producto con las siguientes columnas:

```mermaid
graph LR
    Grid["productsGrid<br/>Grid&lt;ProductDto&gt;"]
    
    Grid --> ColID["Columna ID<br/>ProductDto::getId"]
    Grid --> ColName["Columna Nombre<br/>ProductDto::getName"]
    Grid --> ColDesc["Columna Descripción<br/>ProductDto::getDescription"]
    Grid --> ColPrice["Columna Precio<br/>ProductDto::getPrice"]
    Grid --> ColIngredients["Columna Ingredientes<br/>Columna Componente"]
    Grid --> ColActions["Columna Acciones<br/>Botones Editar + Eliminar"]
    
    ColIngredients --> IngDisplay["Muestra nombres de ingredientes unidos<br/>o 'Sin ingredientes'"]
    ColActions --> EditBtn["Botón Editar<br/>VaadinIcon.EDIT<br/>→ openEditProductDialog"]
    ColActions --> DelBtn["Botón Eliminar<br/>VaadinIcon.TRASH<br/>→ openDeleteProductDialog"]

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:88-131]()

### Diálogo de Creación de Producto

El flujo de trabajo de creación de producto se implementa a través de `openAddProductDialog()`, que presenta un diálogo modal con las siguientes secciones:

#### Información Básica del Producto

| Campo | Tipo | Validación | Método de Servicio |
| --- | --- | --- | --- |
| `nameField` | `TextField` | Requerido | Pasado a `createProductWithAllergenNamesAndIngredients` |
| `descriptionField` | `TextField` | Opcional | Pasado a método de servicio |
| `priceField` | `NumberField` | Requerido, Min=0 | Pasado a método de servicio |
| `imageUrlField` | `TextField` | Opcional | Pasado a método de servicio |

#### Sección de Gestión de Alérgenos

La sección de alérgenos muestra casillas de verificación para todos los alérgenos existentes recuperados vía `allergenService.getAllAllergens()`. Los nombres de alérgenos seleccionados se recopilan en un `Set<String>` llamado `selectedAllergenNames`.

Se proporciona una característica de creación dinámica de alérgenos:

* Nuevo campo de texto de alérgeno con botón "Agregar".
* Al hacer clic: llama a `allergenService.createAllergen(newAllergenField.getValue())`.
* Añade nueva casilla de verificación a la lista y la auto-selecciona.
* Actualiza el set `selectedAllergenNames`.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:159-213]()

#### Sección de Gestión de Ingredientes

La sección de ingredientes proporciona dos mecanismos para añadir ingredientes:

1. **Selección ComboBox** (`ingredientSelect`):
* Poblado con ingredientes existentes desde `ingredientService.getAllIngredients()`.
* Al seleccionar: añade ingrediente al set `selectedIngredients`.
* Crea ítem de ingrediente removible en el layout `ingredientList`.
* Limpia selección después de añadir.


2. **Entrada Manual de Texto** (`newIngredientField`):
* Permite añadir nuevos nombres de ingredientes.
* Al hacer clic en "Agregar": añade al set `selectedIngredients`.
* Crea ítem de ingrediente removible en el layout `ingredientList`.



Cada ítem de ingrediente en la lista se muestra como un `HorizontalLayout` conteniendo:

* `Span` con nombre del ingrediente.
* Botón de cierre (`VaadinIcon.CLOSE`) para remover de la selección.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:214-314]()

#### Operación de Guardado

El botón de guardar dispara validación e integración con la capa de servicio:

```mermaid
sequenceDiagram
    participant UI as "ProductManagementComponent"
    participant Service as "ProductService"
    participant Dialog as "Dialog"
    participant Grid as "productsGrid"
    
    UI->>UI: Validar nameField y priceField
    alt Validación falla
        UI->>UI: Mostrar notificación error
    else Validación pasa
        UI->>Service: createProductWithAllergenNamesAndIngredients(<br/>name, description, price, imageUrl,<br/>selectedAllergenNames, selectedIngredients)
        Service-->>UI: Éxito
        UI->>UI: Mostrar notificación éxito
        UI->>Dialog: close()
        UI->>UI: loadProducts()
        UI->>Grid: setItems(allProducts)
    end

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:318-349]()

### Diálogo de Edición de Producto

El método `openEditProductDialog(ProductDto productDto)` proporciona funcionalidad similar al diálogo de creación pero pre-popula campos con datos del producto existente. Diferencias clave:

* Los campos se pre-populan desde las propiedades de `productDto`.
* Las casillas de alérgenos reflejan las asociaciones actuales de alérgenos del producto vía `productDto.getAllergenNames()`.
* La lista de ingredientes muestra ingredientes existentes desde `productDto.getIngredients()`.
* La operación de guardado llama a `productService.updateProductWithAllergenNamesAndIngredients()` con el ID del producto.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:351-591]()

### Eliminación de Producto

La eliminación de producto se maneja a través de un `ConfirmDialog`:

```mermaid
graph TB
    DeleteBtn["Clic Botón Eliminar"]
    ConfirmDlg["ConfirmDialog<br/>'Confirmar eliminación'"]
    ConfirmBtn["Botón Confirmar<br/>'Eliminar'"]
    CancelBtn["Botón Cancelar<br/>'Cancelar'"]
    Service["productService.removeProduct(id)"]
    Reload["loadProducts()"]
    Notify["Notificación Éxito"]
    
    DeleteBtn --> ConfirmDlg
    ConfirmDlg --> ConfirmBtn
    ConfirmDlg --> CancelBtn
    ConfirmBtn --> Service
    Service --> Notify
    Notify --> Reload
    CancelBtn --> Close["Cerrar diálogo"]

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:593-609]()

### Diálogo de Gestión de Ingredientes

El botón "Gestionar Ingredientes" abre un diálogo separado (`openManageIngredientsDialog()`) que muestra todos los ingredientes en una grilla con funcionalidad de eliminación. Esto proporciona una vista centralizada de todos los ingredientes en el sistema, independiente de las asociaciones de productos.

El diálogo incluye:

* `Grid<Ingredient>` mostrando columnas ID y nombre.
* Columna de acción eliminar con icono de basura.
* Diálogo de confirmación antes de la eliminación.
* Llama a `ingredientService.deleteIngredient(id)`.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:630-711]()

### Búsqueda y Filtro

El filtrado del lado del cliente se implementa vía el método `filterProducts(String searchTerm)`:

```java
// Filtra productos por nombre (case-insensitive)
List<ProductDto> filteredProducts = allProducts.stream()
    .filter(product -> product.getName().toLowerCase().contains(searchTerm.toLowerCase()))
    .toList();
productsGrid.setItems(filteredProducts);

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:619-628]()

---

## MenuManagementComponent

El `MenuManagementComponent` gestiona entidades de menú y sus ítems de menú asociados (relaciones producto-menú). Proporciona una interfaz de gestión de dos niveles: menús en el nivel superior e ítems de menú dentro de cada menú.

### Estructura del Componente

| Elemento | Tipo | Propósito |
| --- | --- | --- |
| `menusGrid` | `Grid<MenuDto>` | Muestra todos los menús con columnas ID, nombre y acción |
| `allMenus` | `List<MenuDto>` | Lista de menús en caché para filtrado |
| Campo de búsqueda | `TextField` | Filtra menús por nombre |
| Botón añadir menú | `Button` | Abre diálogo para crear menús |

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:35-125]()

### Grilla de Menú y Acciones

La grilla de menú proporciona tres botones de acción por fila:

```mermaid
graph TB
    MenuRow["Fila de Menú en menusGrid"]
    
    MenuRow --> ItemsBtn["Botón Ver Ítems<br/>VaadinIcon.LIST<br/>→ openMenuItemsDialog"]
    MenuRow --> EditBtn["Botón Editar<br/>VaadinIcon.EDIT<br/>→ openEditMenuDialog"]
    MenuRow --> DeleteBtn["Botón Eliminar<br/>VaadinIcon.TRASH<br/>→ openDeleteMenuDialog"]
    
    ItemsBtn --> ItemsDlg["Diálogo Ítems Menú<br/>Grilla Anidada"]
    EditBtn --> EditDlg["Diálogo Editar Menú<br/>TextField para nombre"]
    DeleteBtn --> ConfirmDlg["ConfirmDialog"]

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:99-121]()

### Operaciones CRUD de Menú

#### Crear Menú

El método `openAddMenuDialog()` proporciona una interfaz simple para la creación de menús:

* `TextField` único para nombre de menú (requerido).
* Llama a `menuService.addMenu(name, new ArrayList<>())` al guardar.
* Lista de ítems de menú vacía se pasa inicialmente.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:127-163]()

#### Actualizar Menú

El método `openEditMenuDialog(MenuDto menu)` permite renombrar menús:

* `TextField` pre-populado con nombre de menú actual.
* Llama a `menuService.updateMenuName(menu.getId(), newName)` al guardar.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:165-202]()

#### Eliminar Menú

La eliminación de menú sigue el mismo patrón de diálogo de confirmación:

* `ConfirmDialog` con nombre del menú en texto de confirmación.
* Llama a `menuService.deleteMenu(menu.getId())` al confirmar.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:204-220]()

### Diálogo de Gestión de Ítems de Menú

La funcionalidad más compleja en `MenuManagementComponent` es el diálogo de ítems de menú, abierto vía `openMenuItemsDialog(MenuDto menu)`. Este diálogo proporciona una interfaz de gestión anidada para los productos dentro de un menú específico.

```mermaid
graph TB
    MenuRow["Fila Menú: Clic 'Ver Ítems'"]
    Dialog["Diálogo: 'Ítems del Menú: {name}'<br/>800px x 600px"]
    AddItemBtn["Botón Añadir Ítem<br/>VaadinIcon.PLUS"]
    ItemsGrid["Grid&lt;MenuItemDisplayDto&gt;"]
    
    MenuRow --> Dialog
    Dialog --> AddItemBtn
    Dialog --> ItemsGrid
    
    ItemsGrid --> ColProduct["Columna Producto<br/>getProductName()"]
    ItemsGrid --> ColPrice["Columna Precio<br/>getOriginalPrice()"]
    ItemsGrid --> ColFeatured["Columna Destacado<br/>getFeatured()"]
    ItemsGrid --> ColDiscount["Columna Descuento %<br/>getDiscountPercentage()"]
    ItemsGrid --> ColActions["Columna Acciones<br/>Editar + Eliminar"]
    
    AddItemBtn --> AddItemDlg["openAddMenuItemDialog"]
    ColActions --> EditItemDlg["openEditMenuItemDialog"]
    ColActions --> DeleteItem["deleteMenuItem()"]

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:222-286]()

### Añadir Ítems de Menú

El método `openAddMenuItemDialog(MenuDto menu, Grid<MenuItemDisplayDto> parentGrid)` proporciona un diálogo para vincular productos a menús con metadatos adicionales:

| Campo | Tipo | Propósito |
| --- | --- | --- |
| `productSelect` | `Select<ProductDto>` | Desplegable de todos los productos desde `productService.getAllProductsAsDto()` |
| `featuredCheckbox` | `Checkbox` | Marca producto como destacado en el menú |
| `discountField` | `NumberField` | Porcentaje de descuento (0-100) |

Al guardar:

1. Valida selección de producto.
2. Llama a `menuItemService.addMenuItem(productId, menuId, featured, discount)`.
3. Recarga ítems en grilla padre vía `loadMenuItemsInDialog(parentGrid, menu)`.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:293-343]()

### Editar Ítems de Menú

El método `openEditMenuItemDialog()` permite modificación del estado destacado y porcentaje de descuento:

* Nombre del producto y precio original se muestran como campos de solo lectura.
* Casilla destacado pre-populada con valor actual.
* Campo de descuento pre-populado con porcentaje actual.
* Llama a `menuItemService.updateMenuItemByMenuAndProduct(menuId, productId, featured, discount)`.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:345-394]()

### Carga de Datos de Ítems de Menú

El método `loadMenuItemsInDialog(Grid<MenuItemDisplayDto> grid, MenuDto menu)` recupera datos optimizados para visualización:

```mermaid
sequenceDiagram
    participant UI as "MenuManagementComponent"
    participant Service as "MenuService"
    participant Grid as "itemsGrid"
    
    UI->>Service: getMenuItemsForDisplay(menu.getId())
    Service-->>UI: List&lt;MenuItemDisplayDto&gt;
    UI->>Grid: setItems(items)
    
    Note over Service: MenuItemDisplayDto contiene:<br/>- productId<br/>- productName<br/>- originalPrice<br/>- featured<br/>- discountPercentage

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:288-291]()

---

## Patrón de Interacción Basado en Diálogos

Ambos componentes de gestión siguen un patrón de interacción basado en diálogos consistente para operaciones CRUD:

| Elemento del Patrón | Detalles de Implementación |
| --- | --- |
| Creación de diálogo | `Dialog dialog = new Dialog()` con `setHeaderTitle()` y ancho/alto |
| Layout de contenido | `VerticalLayout` para campos de formulario con `setSpacing(true)` |
| Botones de pie | `HorizontalLayout` añadido a `dialog.getFooter()` |
| Botón Guardar | Variante de tema primaria, valida entradas, llama a método de servicio |
| Botón Cancelar | Cierra diálogo sin acción |
| Notificaciones | Notificaciones éxito/error en `Notification.Position.TOP_CENTER` |
| Refresco de grilla | `loadProducts()` o `loadMenus()` llamado después de operaciones exitosas |

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:136-349](), [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:127-202]()

---

## Integración de la Capa de Servicio

Los componentes delegan toda la lógica de negocio y persistencia de datos a clases de la capa de servicio:

```mermaid
graph TB
    subgraph "Métodos ProductManagementComponent"
        PMC_Create["openAddProductDialog<br/>openEditProductDialog"]
        PMC_Delete["openDeleteProductDialog"]
        PMC_Load["loadProducts"]
        PMC_Ingredients["openManageIngredientsDialog"]
    end
    
    subgraph "Métodos MenuManagementComponent"
        MMC_Menu["openAddMenuDialog<br/>openEditMenuDialog<br/>openDeleteMenuDialog"]
        MMC_Items["openAddMenuItemDialog<br/>openEditMenuItemDialog"]
        MMC_Load["loadMenus<br/>loadMenuItemsInDialog"]
    end
    
    subgraph "Métodos de Servicio"
        PS_Create["ProductService::createProductWithAllergenNamesAndIngredients"]
        PS_Update["ProductService::updateProductWithAllergenNamesAndIngredients"]
        PS_Delete["ProductService::removeProduct"]
        PS_GetAll["ProductService::getAllProductsAsDto"]
        
        AS_GetAll["AllergenService::getAllAllergens"]
        AS_Create["AllergenService::createAllergen"]
        
        IS_GetAll["IngredientService::getAllIngredients"]
        IS_Delete["IngredientService::deleteIngredient"]
        
        MS_Add["MenuService::addMenu"]
        MS_Update["MenuService::updateMenuName"]
        MS_Delete["MenuService::deleteMenu"]
        MS_GetMenus["MenuService::getMenus"]
        MS_GetItems["MenuService::getMenuItemsForDisplay"]
        
        MIS_Add["MenuItemService::addMenuItem"]
        MIS_Update["MenuItemService::updateMenuItemByMenuAndProduct"]
        MIS_Delete["MenuItemService::deleteMenuItem"]
    end
    
    PMC_Create --> PS_Create
    PMC_Create --> PS_Update
    PMC_Create --> AS_GetAll
    PMC_Create --> AS_Create
    PMC_Create --> IS_GetAll
    
    PMC_Delete --> PS_Delete
    PMC_Load --> PS_GetAll
    PMC_Ingredients --> IS_GetAll
    PMC_Ingredients --> IS_Delete
    
    MMC_Menu --> MS_Add
    MMC_Menu --> MS_Update
    MMC_Menu --> MS_Delete
    
    MMC_Items --> MIS_Add
    MMC_Items --> MIS_Update
    MMC_Items --> MIS_Delete
    MMC_Items --> PS_GetAll
    
    MMC_Load --> MS_GetMenus
    MMC_Load --> MS_GetItems

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:34-44](), [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:37-47]()

---

## Flujo de Datos y Gestión de Estado

Ambos componentes mantienen datos en caché local para filtrado del lado del cliente y visualización de grilla:

### Flujo de Datos de ProductManagementComponent

```mermaid
flowchart TD
    Init["Inicialización Componente"]
    Load["loadProducts()"]
    Service["productService.getAllProductsAsDto()"]
    Cache["allProducts: List&lt;ProductDto&gt;"]
    Grid["productsGrid.setItems()"]
    
    Search["Cambio valor searchField"]
    Filter["filterProducts(searchTerm)"]
    FilteredList["Lista Filtrada&lt;ProductDto&gt;"]
    
    CRUD["Operación CRUD<br/>(Crear/Actualizar/Eliminar)"]
    ServiceCall["Llamada método servicio"]
    Notification["Mostrar notificación"]
    Reload["loadProducts()"]
    
    Init --> Load
    Load --> Service
    Service --> Cache
    Cache --> Grid
    
    Search --> Filter
    Filter --> Cache
    Cache --> FilteredList
    FilteredList --> Grid
    
    CRUD --> ServiceCall
    ServiceCall --> Notification
    Notification --> Reload
    Reload --> Service

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:611-628]()

### Flujo de Datos de MenuManagementComponent

El componente de menú sigue un patrón similar pero con un flujo de datos anidado adicional para ítems de menú:

* Nivel superior: `allMenus` lista en caché para grilla de menú.
* Nivel anidado: Ítems de menú cargados dinámicamente por menú en diálogo.
* Cada operación de ítem de menú recarga solo los ítems del menú afectado vía `loadMenuItemsInDialog()`.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:288-291](), [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:396-401]()

---

## Resumen del Ciclo de Vida del Componente

| Etapa Ciclo Vida | ProductManagementComponent | MenuManagementComponent |
| --- | --- | --- |
| Constructor | Acepta 3 dependencias de servicio | Acepta 3 dependencias de servicio |
| Inicialización | Llama `initializeComponent()` | Llama `initializeComponent()` |
| Configuración Layout | `VerticalLayout` con título, búsqueda, grilla | `VerticalLayout` con título, búsqueda, grilla |
| Carga datos inicial | `loadProducts()` → `getAllProductsAsDto()` | `loadMenus()` → `getMenus()` |
| Interacción Usuario | Operaciones CRUD basadas en diálogo | CRUD basado en diálogo + diálogo ítems anidado |
| Refresco Datos | Recarga lista producto completa tras cambios | Recarga menús o ítems de menú selectivamente |

**Fuentes:** [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java:41-52](), [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:44-55]()