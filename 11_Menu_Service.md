# Servicios de Menú

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página wiki:

- [src/main/java/com/foodie/application/domain/Allergen.java](src/main/java/com/foodie/application/domain/Allergen.java)
- [src/main/java/com/foodie/application/domain/Product.java](src/main/java/com/foodie/application/domain/Product.java)
- [src/main/java/com/foodie/application/service/MenuItemService.java](src/main/java/com/foodie/application/service/MenuItemService.java)
- [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java](src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java)
- [src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java](src/main/java/com/foodie/application/ui/components/ProductManagementComponent.java)

</details>

## Propósito y Alcance

Este documento describe **MenuService** y **MenuItemService**, los dos servicios responsables de gestionar la organización de menús y las asociaciones menú-producto en la aplicación Foodie. Estos servicios permiten a los administradores crear menús con nombre (por ejemplo, "Desayuno", "Especial Almuerzo"), asociar productos a esos menús y configurar metadatos como destacado y porcentaje de descuento para ítems específicos del menú.

Para la gestión del catálogo de productos (operaciones CRUD sobre productos), consulta [[Servicio de Productos|9_Product_Service]]. Para la interfaz administrativa que consume estos servicios, consulta [[UI de Gestión de Productos y Menús|21_Product_and_Menu_Management_UI]].

## Visión General

El sistema de menús consta de dos tipos de entidades gestionadas por servicios separados pero estrechamente coordinados:

| Entidad    | Servicio          | Responsabilidad                                                             |
| ---------- | ----------------- | --------------------------------------------------------------------------- |
| `Menu`     | `MenuService`     | Gestiona contenedores de menús (crear, actualizar, eliminar, recuperar)     |
| `MenuItem` | `MenuItemService` | Gestiona asociaciones producto-a-menú con metadatos (destacado, descuentos) |

La separación permite una composición de menú flexible: un solo producto puede aparecer en múltiples menús con diferente estado de destacado y configuraciones de descuento por menú.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:1-414](), [src/main/java/com/foodie/application/service/MenuItemService.java:1-118]()

## Diagrama de Arquitectura

```mermaid
graph TB
    subgraph "Capa UI"
        MMC["MenuManagementComponent"]
    end

    subgraph "Capa de Servicio"
        MS["MenuService"]
        MIS["MenuItemService"]
        PS["ProductService"]
    end

    subgraph "Capa de Repositorio"
        MR["MenuRepository"]
        MIR["MenuItemRepository"]
        PR["ProductRepository"]
    end

    subgraph "Modelo de Dominio"
        Menu["Entidad Menu<br/>• id: Integer<br/>• name: String"]
        MenuItem["Entidad MenuItem<br/>• id: Integer<br/>• product: Product<br/>• menu: Menu<br/>• featured: Boolean<br/>• discountPercentage: Integer"]
        Product["Entidad Product"]
    end

    MMC -->|"addMenu()"| MS
    MMC -->|"updateMenuName()"| MS
    MMC -->|"deleteMenu()"| MS
    MMC -->|"getMenus()"| MS
    MMC -->|"getMenuItemsForDisplay()"| MS

    MMC -->|"addMenuItem()"| MIS
    MMC -->|"updateMenuItemByMenuAndProduct()"| MIS
    MMC -->|"deleteMenuItem()"| MIS

    MMC -->|"getAllProductsAsDto()"| PS

    MS --> MR
    MIS --> MIR
    MIS --> MR
    MIS --> PR
    PS --> PR

    MR -.gestiona.-> Menu
    MIR -.gestiona.-> MenuItem
    PR -.gestiona.-> Product

    MenuItem -->|"Muchos-a-Uno"| Menu
    MenuItem -->|"Muchos-a-Uno"| Product

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:37-47](), [src/main/java/com/foodie/application/service/MenuItemService.java:15-24]()

## MenuService

`MenuService` proporciona operaciones CRUD para entidades `Menu`, que sirven como contenedores organizacionales para agrupar productos.

### Operaciones Principales

Basado en patrones de uso en la capa UI, `MenuService` expone los siguientes métodos:

| Método                     | Parámetros                | Tipo de Retorno            | Descripción                                                         |
| -------------------------- | ------------------------- | -------------------------- | ------------------------------------------------------------------- |
| `addMenu()`                | `String name, List items` | `Menu`                     | Crea nuevo menú con el nombre dado                                  |
| `updateMenuName()`         | `Integer id, String name` | `void`                     | Actualiza el nombre del menú                                        |
| `deleteMenu()`             | `Integer id`              | `void`                     | Elimina menú y sus ítems de menú asociados                          |
| `getMenus()`               | ninguno                   | `List<MenuDto>`            | Recupera todos los menús como DTOs                                  |
| `getMenuItemsForDisplay()` | `Integer menuId`          | `List<MenuItemDisplayDto>` | Recupera ítems del menú con detalles de producto para visualización |

### Flujo de Creación de Menú

```mermaid
sequenceDiagram
    participant UI as MenuManagementComponent
    participant MS as MenuService
    participant MR as MenuRepository
    participant DB as BaseDeDatos

    UI->>UI: "Usuario hace clic 'Crear Nuevo Menú'"
    UI->>UI: "openAddMenuDialog()"
    UI->>UI: "Usuario ingresa nombre menú"
    UI->>MS: "addMenu(name, emptyList)"
    MS->>MR: "save(menu)"
    MR->>DB: "INSERT INTO menu"
    DB-->>MR: "menu con id"
    MR-->>MS: "entidad menu"
    MS-->>UI: "entidad menu"
    UI->>UI: "loadMenus()"
    UI->>MS: "getMenus()"
    MS-->>UI: "List<MenuDto>"
    UI->>UI: "Actualizar menusGrid"

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:127-163](), [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:396-401]()

## MenuItemService

`MenuItemService` gestiona la relación muchos-a-muchos entre las entidades `Menu` y `Product` a través de la entidad de unión `MenuItem`. Cada `MenuItem` asocia un producto con un menú y almacena metadatos adicionales.

### Estructura de Clase

```mermaid
classDiagram
    class MenuItemService {
        -MenuItemRepository menuItemRepository
        -MenuRepository menuRepository
        -ProductRepository productRepository
        +addMenuItem(productId, menuId, featured, discount) MenuItem
        +addMenuItem(productId, menu, featured, discount) MenuItem
        +getMenuItems(menuId) List~MenuItem~
        +deleteMenuItem(menuId, productId) void
        +updateMenuItem(menuItemId, featured, discount) void
        +updateMenuItemByMenuAndProduct(menuId, productId, featured, discount) void
    }

    class MenuItem {
        +Integer id
        +Product product
        +Menu menu
        +Boolean featured
        +Integer discountPercentage
    }

    MenuItemService --> MenuItem

```

**Fuentes:** [src/main/java/com/foodie/application/service/MenuItemService.java:14-117]()

### Detalles de Métodos

#### addMenuItem (ID de Menú)

Asocia un producto con un menú usando el ID del menú. Esta sobrecarga es usada por la capa UI.

```java
@Transactional
public MenuItem addMenuItem(Integer productId, Integer menuId, Boolean featured, Integer discountPercentage)

```

**Implementación:**

- Recupera la entidad `Menu` por ID desde `MenuRepository` [src/main/java/com/foodie/application/service/MenuItemService.java:37-38]()
- Delega a la sobrecarga basada en entidad [src/main/java/com/foodie/application/service/MenuItemService.java:39]()
- Lanza `EntityNotFoundException` si el menú no existe

**Fuentes:** [src/main/java/com/foodie/application/service/MenuItemService.java:35-40]()

#### addMenuItem (Entidad Menú)

Asocia un producto con un menú usando la entidad `Menu` directamente. Esta sobrecarga es usada por otros servicios.

```java
@Transactional
public MenuItem addMenuItem(Integer productId, Menu menu, Boolean featured, Integer discountPercentage)

```

**Implementación:**

- Recupera `Product` por ID desde `ProductRepository` [src/main/java/com/foodie/application/service/MenuItemService.java:54]()
- Construye `MenuItem` con patrón builder [src/main/java/com/foodie/application/service/MenuItemService.java:53-58]()
- Persiste vía `MenuItemRepository` [src/main/java/com/foodie/application/service/MenuItemService.java:59]()

**Fuentes:** [src/main/java/com/foodie/application/service/MenuItemService.java:51-60]()

#### getMenuItems

Recupera todas las entidades `MenuItem` para un menú dado.

```java
public List<MenuItem> getMenuItems(Integer menuId)

```

**Implementación:**

- Consulta `MenuItemRepository.findByMenuId(menuId)` [src/main/java/com/foodie/application/service/MenuItemService.java:63]()
- Retorna lista de entidades crudas (no DTOs)

**Fuentes:** [src/main/java/com/foodie/application/service/MenuItemService.java:62-64]()

#### deleteMenuItem

Remueve un producto de un menú eliminando el `MenuItem` correspondiente.

```java
@Transactional
public void deleteMenuItem(Integer menuId, Integer productId)

```

**Implementación:**

- Recupera todos los ítems de menú para el menú [src/main/java/com/foodie/application/service/MenuItemService.java:68]()
- Filtra por ID de producto [src/main/java/com/foodie/application/service/MenuItemService.java:70]()
- Elimina el ítem de menú coincidente si se encuentra [src/main/java/com/foodie/application/service/MenuItemService.java:72]()

**Fuentes:** [src/main/java/com/foodie/application/service/MenuItemService.java:66-73]()

#### updateMenuItem

Actualiza el estado de destacado y descuento de un ítem de menú usando su ID.

```java
@Transactional
public void updateMenuItem(Integer menuItemId, Boolean featured, Integer discountPercentage)

```

**Implementación:**

- Valida inicialización de repositorio [src/main/java/com/foodie/application/service/MenuItemService.java:84-86]()
- Recupera `MenuItem` por ID [src/main/java/com/foodie/application/service/MenuItemService.java:88-89]()
- Actualiza campos [src/main/java/com/foodie/application/service/MenuItemService.java:90-91]()
- Persiste cambios [src/main/java/com/foodie/application/service/MenuItemService.java:92]()

**Fuentes:** [src/main/java/com/foodie/application/service/MenuItemService.java:82-93]()

#### updateMenuItemByMenuAndProduct

Actualiza un ítem de menú especificando IDs de menú y producto en lugar del ID del ítem de menú.

```java
@Transactional
public void updateMenuItemByMenuAndProduct(Integer menuId, Integer productId, Boolean featured, Integer discountPercentage)

```

**Implementación:**

- Recupera todos los ítems de menú para el menú [src/main/java/com/foodie/application/service/MenuItemService.java:106]()
- Filtra para el producto específico [src/main/java/com/foodie/application/service/MenuItemService.java:108]()
- Actualiza los metadatos del ítem encontrado [src/main/java/com/foodie/application/service/MenuItemService.java:111-113]()

**Uso:** Este método es preferido por la capa UI cuando el ID del ítem de menú no está fácilmente disponible [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:372-377]().

**Fuentes:** [src/main/java/com/foodie/application/service/MenuItemService.java:104-115]()

## Asociación Menú-Producto

La entidad `MenuItem` implementa la relación muchos-a-muchos entre menús y productos con metadatos adicionales.

### Estructura de Entidad MenuItem

```mermaid
erDiagram
    Menu ||--o{ MenuItem : "contiene"
    Product ||--o{ MenuItem : "destacado en"

    Menu {
        Integer id PK
        String name
    }

    MenuItem {
        Integer id PK
        Integer product_id FK
        Integer menu_id FK
        Boolean featured
        Integer discountPercentage
    }

    Product {
        Integer id PK
        String name
        Double price
        String description
        String imageUrl
    }

```

**Características Clave:**

- **Muchos-a-Muchos con Atributos**: A diferencia de una tabla de unión simple, `MenuItem` almacena metadatos por asociación.
- **Flag Featured (Destacado)**: Marca productos para exhibición/promoción especial dentro de un menú específico.
- **Porcentaje de Descuento**: Aplica precios específicos por menú (0-100%, almacenado como entero).

**Fuentes:** [src/main/java/com/foodie/application/domain/Product.java:1-54]()

## Ítems Destacados y Descuentos

Los ítems del menú soportan dos formas de metadatos que afectan la visualización y el precio.

### Estado Destacado (Featured)

El flag booleano `featured` en `MenuItem` marca productos para promoción especial dentro de un menú. Esto permite:

- Resaltar productos específicos en la UI del menú.
- Diferenciar los más vendidos o especiales por menú.
- Estado destacado independiente a través de diferentes menús (el mismo producto puede ser destacado en un menú pero no en otro).

### Porcentaje de Descuento

El campo entero `discountPercentage` (0-100) aplica reducciones de precio específicas del menú:

- Almacenado como puntos porcentuales (e.g., 15 = 15% descuento).
- Aplicado en tiempo de visualización del menú, no persistido en el precio del producto.
- Permite precios promocionales por menú (e.g., menú "Especial Almuerzo" con 20% off).

### Flujo de Configuración

```mermaid
sequenceDiagram
    participant UI as MenuManagementComponent
    participant MIS as MenuItemService
    participant MIR as MenuItemRepository

    UI->>UI: "Usuario abre 'Editar Ítem'"
    UI->>UI: "openEditMenuItemDialog()"
    Note over UI: "Usuario modifica:<br/>• Checkbox Destacado<br/>• Campo Descuento"
    UI->>MIS: "updateMenuItemByMenuAndProduct(menuId, productId, featured, discount)"
    MIS->>MIR: "findByMenuId(menuId)"
    MIR-->>MIS: "List<MenuItem>"
    MIS->>MIS: "Filtrar por productId"
    MIS->>MIS: "Establecer featured y discountPercentage"
    MIS->>MIR: "save(menuItem)"
    MIR-->>MIS: "MenuItem Actualizado"
    MIS-->>UI: "void"
    UI->>UI: "loadMenuItemsInDialog()"
    UI->>UI: "Mostrar notificación éxito"

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:345-394](), [src/main/java/com/foodie/application/service/MenuItemService.java:104-115]()

## Integración con Capa UI

Los servicios de menú son consumidos por `MenuManagementComponent`, el cual proporciona la interfaz administrativa para configuración de menús.

### Dependencias del Componente

```mermaid
graph LR
    MMC["MenuManagementComponent"]
    MS["MenuService"]
    MIS["MenuItemService"]
    PS["ProductService"]

    MMC -->|"CRUD de Menú"| MS
    MMC -->|"Operaciones MenuItem"| MIS
    MMC -->|"Lista de productos"| PS

    style MMC fill:#f9f9f9
    style MS fill:#e1f5ff
    style MIS fill:#e1f5ff
    style PS fill:#e1f5ff

```

**Inyección por Constructor:**

```java
public MenuManagementComponent(MenuService menuService, MenuItemService menuItemService, ProductService productService)

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:44-47]()

### Flujos de Trabajo UI Clave

#### Gestión de Menú

1. **Listar Menús**: `loadMenus()` llama a `MenuService.getMenus()` para poblar la grilla [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:396-401]().
2. **Crear Menú**: El diálogo captura el nombre, llama a `MenuService.addMenu()` [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:127-163]().
3. **Editar Menú**: El diálogo actualiza el nombre vía `MenuService.updateMenuName()` [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:165-202]().
4. **Eliminar Menú**: Diálogo de confirmación dispara `MenuService.deleteMenu()` [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:204-220]().

#### Gestión de Ítems de Menú

1. **Ver Ítems**: Botón "Ver Ítems" abre diálogo mostrando productos específicos del menú [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:222-286]().
2. **Añadir Ítem**: Selector de productos con campos destacado/descuento, llama a `MenuItemService.addMenuItem()` [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:293-343]().
3. **Editar Ítem**: Modificar destacado/descuento, llama a `MenuItemService.updateMenuItemByMenuAndProduct()` [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:345-394]().
4. **Eliminar Ítem**: Remover producto del menú vía `MenuItemService.deleteMenuItem()` [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:262-267]().

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:1-414]()

## Objetos de Transferencia de Datos (DTOs)

### MenuDto

Representa un menú para visualización en la grilla UI:

- `Integer id`
- `String name`

**Uso:** Retornado por `MenuService.getMenus()` para visualización en grilla [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:397]().

### MenuItemDisplayDto

Combina datos de `MenuItem` con detalles asociados de `Product` para visualización de ítems de menú:

- `Integer productId`
- `String productName`
- `Double originalPrice`
- `Boolean featured`
- `Integer discountPercentage`

**Uso:** Retornado por `MenuService.getMenuItemsForDisplay()` para poblar grillas de ítems de menú [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:288-290]().

**Fuentes:** [src/main/java/com/foodie/application/ui/components/MenuManagementComponent.java:240-271]()

## Límites de Transacción

Todas las operaciones de mutación en ambos servicios están anotadas con `@Transactional`:

| Servicio          | Métodos Transaccionales                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------- |
| `MenuItemService` | `addMenuItem()`, `deleteMenuItem()`, `updateMenuItem()`, `updateMenuItemByMenuAndProduct()` |
| `MenuService`     | Todos los métodos de mutación (inferido de patrones estándar Spring Data)                   |

Esto asegura:

- Asociaciones de ítems de menú atómicas (producto y menú deben existir ambos).
- Rollback en violaciones de restricción (e.g., ítem de menú duplicado).
- Consistencia al realizar eliminaciones en cascada (la eliminación de menú remueve todos los ítems de menú asociados).

**Fuentes:** [src/main/java/com/foodie/application/service/MenuItemService.java:35](), [src/main/java/com/foodie/application/service/MenuItemService.java:66](), [src/main/java/com/foodie/application/service/MenuItemService.java:82](), [src/main/java/com/foodie/application/service/MenuItemService.java:104]()
