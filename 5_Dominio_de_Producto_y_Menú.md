# Dominio de Producto y Menú

 <details>
 <summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [src/main/java/com/foodie/application/domain/Allergen.java](src/main/java/com/foodie/application/domain/Allergen.java)
- [src/main/java/com/foodie/application/domain/Product.java](src/main/java/com/foodie/application/domain/Product.java)
- [src/main/java/com/foodie/application/dto/ProductDto.java](src/main/java/com/foodie/application/dto/ProductDto.java)
- [src/main/java/com/foodie/application/service/MenuItemService.java](src/main/java/com/foodie/application/service/MenuItemService.java)
- [src/main/java/com/foodie/application/service/ProductService.java](src/main/java/com/foodie/application/service/ProductService.java)

 </details>

## Propósito y Alcance

Este documento describe el modelo de dominio del catálogo de productos y la organización de menús en la aplicación Foodie. Cubre las entidades `Product`, `Allergen` e `Ingredient`, la estructura de relación entre `Menu` y `MenuItem`, y los patrones de transferencia de datos usados para la información de productos. Para instantáneas de productos relacionadas con pedidos, ver [[Dominio de Pedido|4_Dominio_de_Pedidos]]. Para el perfil de usuario y preferencias de alérgenos, ver [[Dominio de Usuario|6_Dominio_de_Usuario]]. Para operaciones de gestión de productos y menús, ver [[Dominio de Producto y Menú|5_Dominio_de_Producto_y_Menú]].

**Fuentes:** [src/main/java/com/foodie/application/domain/Product.java:1-54](), [src/main/java/com/foodie/application/domain/Allergen.java:1-23]()

---

## Estructura de la Entidad Producto

La entidad `Product` representa un elemento del menú en el catálogo y sirve como núcleo del dominio de producto. Está mapeada a la tabla `product` y utiliza anotaciones JPA para persistencia.

### Atributos principales

| Atributo      | Tipo              | Restricciones                | Descripción                                 |
| ------------- | ----------------- | ---------------------------- | ------------------------------------------- |
| `id`          | `Integer`         | Clave primaria, Autogenerada | Identificador único del producto            |
| `name`        | `String`          | No nulo                      | Nombre del producto mostrado a los clientes |
| `price`       | `Double`          | No nulo                      | Precio del producto en unidades monetarias  |
| `description` | `String`          | No nulo                      | Descripción detallada del producto          |
| `imageUrl`    | `String`          | Opcional                     | URL del recurso de imagen del producto      |
| `allergens`   | `Set<Allergen>`   | Muchos-a-muchos              | Alérgenos asociados                         |
| `ingredients` | `Set<Ingredient>` | Muchos-a-muchos              | Ingredientes del producto                   |

La entidad usa anotaciones de Lombok para reducir código repetitivo: `@Getter`, `@Setter`, `@Builder`, `@AllArgsConstructor`, `@NoArgsConstructor`. La anotación `@ToString` excluye la colección `allergens` para prevenir referencias circulares durante la depuración [src/main/java/com/foodie/application/domain/Product.java:19]().

**Fuentes:** [src/main/java/com/foodie/application/domain/Product.java:12-51]()

---

## Relaciones Producto-Alérgeno-Ingrediente

El dominio de producto implementa dos relaciones muchos-a-muchos mediante tablas de unión, permitiendo una composición flexible de productos y el seguimiento de alérgenos.

### Diagrama de Relaciones de Entidad

```mermaid
erDiagram
    Product ||--o{ product_allergen : "contiene"
    Allergen ||--o{ product_allergen : "identifica"
    Product ||--o{ product_ingredient : "hecho_con"
    Ingredient ||--o{ product_ingredient : "compone"

    Product {
        Integer id PK
        String name
        Double price
        String description
        String imageUrl
    }

    Allergen {
        Integer id PK
        String name UK
    }

    Ingredient {
        Integer id PK
        String name
    }

    product_allergen {
        Integer product_id FK
        Integer allergen_id FK
    }

    product_ingredient {
        Integer product_id FK
        Integer ingredient_id FK
    }
```

**Fuentes:** [src/main/java/com/foodie/application/domain/Product.java:36-50](), [src/main/java/com/foodie/application/domain/Allergen.java:9-22]()

### Asociación de Alérgenos

El campo `allergens` se mapea como una relación muchos-a-muchos usando la tabla de unión `product_allergen`:

```java
@ManyToMany
@JoinTable(
    name = "product_allergen",
    joinColumns = @JoinColumn(name = "product_id"),
    inverseJoinColumns = @JoinColumn(name = "allergen_id")
)
private Set<Allergen> allergens;
```

La entidad `Allergen` tiene una restricción de unicidad en el campo `name` [src/main/java/com/foodie/application/domain/Allergen.java:20-21](), asegurando consistencia en la identificación de alérgenos en todo el sistema. Esto permite un filtrado preciso de alérgenos para clientes con restricciones dietéticas.

**Fuentes:** [src/main/java/com/foodie/application/domain/Product.java:36-42](), [src/main/java/com/foodie/application/domain/Allergen.java:15-22]()

### Asociación de Ingredientes

El campo `ingredients` sigue el mismo patrón con la tabla de unión `product_ingredient`:

```java
@ManyToMany
@JoinTable(
    name = "product_ingredient",
    joinColumns = @JoinColumn(name = "product_id"),
    inverseJoinColumns = @JoinColumn(name = "ingredient_id")
)
private Set<Ingredient> ingredients;
```

La estructura de la entidad `Ingredient` refleja la de `Allergen` pero sin una restricción de unicidad, permitiendo una gestión más flexible de ingredientes.

**Fuentes:** [src/main/java/com/foodie/application/domain/Product.java:44-50]()

---

## Estructura de Enlace Menu-MenuItem

Los productos se organizan en menús mediante una entidad de enlace `MenuItem`, que añade metadatos de visualización a la relación producto-menú.

### Modelo de Organización del Menú

```mermaid
graph TB
    subgraph "Dominio Menu"
        Menu["Menu<br/>• id: Integer<br/>• name: String"]
    end

    subgraph "Junción MenuItem"
        MenuItem["MenuItem<br/>• id: Integer<br/>• product_id: FK<br/>• menu_id: FK<br/>• featured: Boolean<br/>• discountPercentage: Integer"]
    end

    subgraph "Dominio Producto"
        Product["Product<br/>• id: Integer<br/>• name: String<br/>• price: Double<br/>• description: String<br/>• imageUrl: String"]
    end

    Menu -->|"contiene (1:N)"| MenuItem
    Product -->|"aparece_en_destacado (N:M)"| MenuItem

    subgraph "Metadatos MenuItem"
        FeaturedFlag["featured<br/>Resalta el producto<br/>en la visualización del menú"]
        DiscountPct["discountPercentage<br/>Descuento 0-100<br/>aplicado al precio"]
    end

    MenuItem -.metadata.-> FeaturedFlag
    MenuItem -.metadata.-> DiscountPct
```

**Fuentes:** [src/main/java/com/foodie/application/service/MenuItemService.java:1-117]()

### Entidad MenuItem

La entidad `MenuItem` actúa como una unión entre `Menu` y `Product`, pero a diferencia de una tabla de unión pura, incorpora lógica de negocio:

| Campo                | Tipo      | Propósito                                                                |
| -------------------- | --------- | ------------------------------------------------------------------------ |
| `id`                 | `Integer` | Clave primaria del elemento de menú                                      |
| `product`            | `Product` | Referencia foránea al producto                                           |
| `menu`               | `Menu`    | Referencia foránea al menú                                               |
| `featured`           | `Boolean` | Marca el producto como destacado para visualización promocional          |
| `discountPercentage` | `Integer` | Porcentaje de descuento (0-100) aplicado cuando se vende desde este menú |

Esta estructura permite que un mismo producto aparezca en múltiples menús con distinto estado de destacado y valores de descuento. Por ejemplo, un producto "Hamburguesa" podría estar destacado con un 10% de descuento en el "Menú de Almuerzo" pero aparecer sin promoción en el "Menú de Cena".

**Fuentes:** [src/main/java/com/foodie/application/service/MenuItemService.java:26-60]()

### Operaciones del Servicio MenuItem

El `MenuItemService` provee operaciones para gestionar las asociaciones entre menú y producto:

```mermaid
graph LR
    subgraph "Métodos de MenuItemService"
        AddItem["addMenuItem()<br/>productId, menuId<br/>featured, discount"]
        GetItems["getMenuItems()<br/>menuId → List&lt;MenuItem&gt;"]
        DeleteItem["deleteMenuItem()<br/>menuId, productId"]
        UpdateItem["updateMenuItem()<br/>menuItemId, featured, discount"]
    end

    subgraph "Acceso a Datos"
        MenuItemRepo["MenuItemRepository"]
        MenuRepo["MenuRepository"]
        ProductRepo["ProductRepository"]
    end

    AddItem --> MenuRepo
    AddItem --> ProductRepo

    GetItems --> MenuItemRepo
    DeleteItem --> MenuItemRepo
    UpdateItem --> MenuItemRepo
```

**Fuentes:** [src/main/java/com/foodie/application/service/MenuItemService.java:14-117]()

#### Operaciones clave

**Agregar elementos al menú**: El método `addMenuItem()` crea una nueva asociación menú-producto [src/main/java/com/foodie/application/service/MenuItemService.java:36-60](). Acepta ya sea un `menuId` (para la capa UI) o una entidad `Menu` (para la capa de servicio), demostrando separación de responsabilidades.

**Actualizar MenuItems**: Existen dos métodos de actualización:
- `updateMenuItem(menuItemId, featured, discountPercentage)` - actualiza por ID de `MenuItem` [src/main/java/com/foodie/application/service/MenuItemService.java:82-93]()
- `updateMenuItemByMenuAndProduct(menuId, productId, featured, discountPercentage)` - actualiza por identificadores compuestos menú/producto [src/main/java/com/foodie/application/service/MenuItemService.java:104-115]()

**Eliminar elementos del menú**: El método `deleteMenuItem()` elimina la asociación menú-producto buscando el `MenuItem` que coincida tanto con el `menuId` como con el `productId` [src/main/java/com/foodie/application/service/MenuItemService.java:66-73]().

**Fuentes:** [src/main/java/com/foodie/application/service/MenuItemService.java:26-115]()

---

## Patrón DTO de `Product`

El sistema utiliza el patrón Data Transfer Object (DTO) para separar las entidades del dominio de las preocupaciones de la capa de presentación. `ProductDto` ofrece una representación serializable y optimizada para la vista de los datos de producto.

### Estructura del DTO y conversión

```mermaid
graph TB
    subgraph "Domain Layer"
        Product["Product Entity<br/>• id: Integer<br/>• name: String<br/>• price: Double<br/>• description: String<br/>• imageUrl: String<br/>• allergens: Set&lt;Allergen&gt;<br/>• ingredients: Set&lt;Ingredient&gt;"]

        Allergen["Allergen Entity<br/>• id: Integer<br/>• name: String"]

        Ingredient["Ingredient Entity<br/>• id: Integer<br/>• name: String"]

        Product --> Allergen
        Product --> Ingredient
    end

    subgraph "Conversion"
        FromProduct["ProductDto.fromProduct()<br/>Static factory method"]
    end

    subgraph "DTO Layer"
        ProductDto["ProductDto<br/>• id: Integer<br/>• name: String<br/>• price: Double<br/>• description: String<br/>• imageUrl: String<br/>• allergenNames: Set&lt;String&gt;<br/>• ingredients: Set&lt;String&gt;"]
    end

    Product --> FromProduct
    FromProduct --> ProductDto

    subgraph "Transformation"
        AllergenTransform["allergens → allergenNames<br/>Set&lt;Allergen&gt; → Set&lt;String&gt;<br/>Extract name property"]
        IngredientTransform["ingredients → ingredients<br/>Set&lt;Ingredient&gt; → Set&lt;String&gt;<br/>Extract name property"]
    end

    FromProduct -.applies.-> AllergenTransform
    FromProduct -.applies.-> IngredientTransform
````

**Fuentes:** [src/main/java/com/foodie/application/dto/ProductDto.java:1-59]()

### Campos de `ProductDto`

El DTO aplana las relaciones de la entidad convirtiendo colecciones de entidades en colecciones de cadenas:

| DTO Field       | Source                     | Transformation                                              |
| --------------- | -------------------------- | ----------------------------------------------------------- |
| `id`            | `product.getId()`          | Direct mapping                                              |
| `name`          | `product.getName()`        | Direct mapping                                              |
| `description`   | `product.getDescription()` | Direct mapping                                              |
| `price`         | `product.getPrice()`       | Direct mapping                                              |
| `imageUrl`      | `product.getImageUrl()`    | Direct mapping                                              |
| `allergenNames` | `product.getAllergens()`   | `Set<Allergen>` → `Set<String>` via `Allergen::getName`     |
| `ingredients`   | `product.getIngredients()` | `Set<Ingredient>` → `Set<String>` via `Ingredient::getName` |

El DTO implementa `Serializable` [src/main/java/com/foodie/application/dto/ProductDto.java:23]() para soportar almacenamiento en sesión de Vaadin y caching.

**Fuentes:** [src/main/java/com/foodie/application/dto/ProductDto.java:19-31]()

### Método fábrica estático

El método estático `fromProduct()` [src/main/java/com/foodie/application/dto/ProductDto.java:36-58]() realiza la conversión de entidad a DTO:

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
            .description(product.getDescription())
            .price(product.getPrice())
            .imageUrl(product.getImageUrl())
            .allergenNames(allergenNames)
            .ingredients(ingredientNames)
            .build();
}
```

Este método realiza una extracción null-safe de los nombres de alérgenos e ingredientes, devolviendo conjuntos vacíos para colecciones nulas.

**Fuentes:** [src/main/java/com/foodie/application/dto/ProductDto.java:36-58]()

---

## Consideraciones sobre Lazy Loading en `ProductService`

El dominio de producto utiliza lazy loading de JPA para relaciones muchos-a-muchos, lo que requiere una gestión cuidadosa de las transacciones para evitar `LazyInitializationException`.

### Patrón de carga anticipada (Eager Loading)

```mermaid
graph TB
    subgraph "UI Layer Request"
        UICall["UI Component<br/>requests product data"]
    end

    subgraph "Service Layer @Transactional"
        ServiceMethod["ProductService Method<br/>@Transactional boundary"]
        LoadProduct["Load Product entity<br/>productRepository.findAll()"]
        ForceInit["Force initialization<br/>product.getAllergens().size()<br/>product.getIngredients().size()"]
        ConvertDTO["Convert to DTO<br/>ProductDto.fromProduct()"]
    end

    subgraph "Repository Layer"
        Repository["ProductRepository<br/>Spring Data JPA"]
    end

    subgraph "Database"
        DB["PostgreSQL<br/>product, product_allergen,<br/>product_ingredient tables"]
    end

    UICall --> ServiceMethod
    ServiceMethod --> LoadProduct
    LoadProduct --> Repository
    Repository --> DB
    LoadProduct --> ForceInit
    ForceInit --> ConvertDTO
    ServiceMethod --> UICall

    Note1["Nota: Colecciones cargadas<br/>DENTRO de la transacción<br/>antes de que la sesión cierre"]
```

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:59-77]()

### Estrategias de inicialización

El `ProductService` emplea múltiples estrategias para asegurar que las colecciones lazy sean inicializadas:

#### Estrategia 1: Invocación manual de `.size()`

El método `getAllProducts()` fuerza la inicialización llamando a `.size()` sobre cada colección [src/main/java/com/foodie/application/service/ProductService.java:42-50]():

```java
@Transactional
public List<Product> getAllProducts(Integer menuId) {
    List<Product> products = productRepository.findAll();
    for (Product product : products) {
        if (product.getAllergens() != null) {
            product.getAllergens().size(); // Force initialization
        }
    }
    return products;
}
```

Este patrón accede a la colección para activar el mecanismo de carga perezosa (lazy) de Hibernate mientras aún se mantiene la transacción.

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:41-51]()

#### Estrategia 2: Cargar y convertir a DTO

El método `getAllProductsAsDto()` [src/main/java/com/foodie/application/service/ProductService.java:59-77]() realiza la inicialización antes de la conversión:

```java
@Transactional
public List<ProductDto> getAllProductsAsDto() {
    List<Product> products = productRepository.findAll();

    // Eagerly initialize all lazy collections within the transaction
    for (Product product : products) {
        if (product.getAllergens() != null) {
            product.getAllergens().size();
        }
        if (product.getIngredients() != null) {
            product.getIngredients().size();
        }
    }

    // Convert to DTOs within the transaction
    return products.stream()
            .map(ProductDto::fromProduct)
            .collect(Collectors.toList());
}
```

Esto asegura que la conversión a DTO tenga acceso a todos los datos de las relaciones.

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:59-77]()

#### Estrategia 3: Entidad individual con alérgenos

El método `getProductWithAllergens()` [src/main/java/com/foodie/application/service/ProductService.java:87-96]() carga un solo producto con los alérgenos inicializados de forma eager:

```java
@Transactional
public Product getProductWithAllergens(Integer productId) {
    Product product = productRepository.findById(productId)
            .orElseThrow(() -> new EntityNotFoundException("Product not found with id: " + productId));
    if (product.getAllergens() != null) {
        product.getAllergens().size();
    }
    return product;
}
```

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:87-96]()

---

## Operaciones de Gestión de Producto

El `ProductService` ofrece operaciones CRUD completas para la gestión del catálogo de productos, organizadas en métodos de creación, actualización y gestión de asociaciones.

### Métodos de Creación de Producto

```mermaid
graph TB
    subgraph "Product Creation API"
        Create1["createProduct()<br/>name, description, price, imageUrl"]
        Create2["createProductWithAllergenNames()<br/>+ allergenNames: Set&lt;String&gt;"]
        Create3["createProductWithAllergens()<br/>+ allergens: Set&lt;Allergen&gt;"]
        Create4["createProductWithAllergenNamesAndIngredients()<br/>+ allergenNames + ingredientNames"]
    end

    subgraph "Repository Operations"
        AllergenRepo["AllergenRepository<br/>findByNameIn()"]
        IngredientSvc["IngredientService<br/>findOrCreateByNames()"]
        ProductRepo["ProductRepository<br/>save()"]
    end

    subgraph "Database Persistence"
        ProductTable["product table"]
        JoinTables["product_allergen<br/>product_ingredient<br/>join tables"]
    end

    Create1 --> ProductRepo
    Create2 --> AllergenRepo
    Create2 --> ProductRepo
    Create3 --> ProductRepo
    Create4 --> AllergenRepo
    Create4 --> IngredientSvc
    Create4 --> ProductRepo

    ProductRepo --> ProductTable
    AllergenRepo -.populates.-> JoinTables
    IngredientSvc -.populates.-> JoinTables
```

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:164-243]()

El servicio proporciona cuatro métodos de creación con complejidad creciente:

1. **Creación básica** [src/main/java/com/foodie/application/service/ProductService.java:165-172](): Crea un producto con los atributos principales únicamente
2. **Con nombres de alérgenos** [src/main/java/com/foodie/application/service/ProductService.java:185-189](): Acepta nombres de alérgenos como `String` y los resuelve a entidades
3. **Con entidades Allergen** [src/main/java/com/foodie/application/service/ProductService.java:234-243](): Acepta entidades `Allergen` previamente cargadas
4. **Con alérgenos e ingredientes** [src/main/java/com/foodie/application/service/ProductService.java:202-221](): Creación completa que incluye alérgenos e ingredientes

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:164-243]()

### Métodos de Actualización de Producto

El servicio proporciona métodos de actualización granulares para atributos individuales y métodos para actualizaciones completas del producto:

| Método                                           | Propósito                           | Límite de transacción |
| ------------------------------------------------ | ----------------------------------- | --------------------- |
| `updateProductPrice()`                           | Actualizar solo el precio           | `@Transactional`      |
| `updateProductDescription()`                     | Actualizar solo la descripción      | `@Transactional`      |
| `updateProductName()`                            | Actualizar solo el nombre           | `@Transactional`      |
| `updateProduct()`                                | Actualizar atributos principales    | `@Transactional`      |
| `updateProductWithAllergenNames()`               | Actualizar con alérgenos por nombre | `@Transactional`      |
| `updateProductWithAllergens()`                   | Actualizar con entidades Allergen   | `@Transactional`      |
| `updateProductWithAllergenNamesAndIngredients()` | Actualización completa              | `@Transactional`      |

Todos los métodos de actualización siguen el patrón: obtener la entidad, modificar atributos y guardar los cambios dentro de la transacción [src/main/java/com/foodie/application/service/ProductService.java:99-349]().

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:99-349]()

### Gestión de asociaciones de Alérgenos e Ingredientes

El servicio proporciona operaciones de añadir/eliminar para gestionar las asociaciones de productos:

```mermaid
graph LR
    subgraph "Association Management Methods"
        AddAllergen["addProductAllergens()<br/>productId, allergenNames"]
        RemoveAllergen["removeProductAllergens()<br/>productId, allergenNames"]
        AddIngredient["addProductIngredients()<br/>productId, ingredientNames"]
        RemoveIngredient["removeProductIngredients()<br/>productId, ingredientNames"]
    end

    subgraph "Repository Layer"
        AllergenRepo["AllergenRepository<br/>findByNameIn()"]
        IngredientRepo["IngredientRepository<br/>findByNameIn()"]
        ProductRepo["ProductRepository<br/>findById()"]
    end

    subgraph "Collection Modification"
        CollectionOps["Set operations<br/>product.getAllergens().addAll()<br/>product.getAllergens().removeAll()<br/>product.getIngredients().addAll()<br/>product.getIngredients().removeAll()"]
    end

    AddAllergen --> ProductRepo
    AddAllergen --> AllergenRepo
    AddAllergen --> CollectionOps

    RemoveAllergen --> ProductRepo
    RemoveAllergen --> AllergenRepo
    RemoveAllergen --> CollectionOps

    AddIngredient --> ProductRepo
    AddIngredient --> IngredientRepo
    AddIngredient --> CollectionOps

    RemoveIngredient --> ProductRepo
    RemoveIngredient --> IngredientRepo
    RemoveIngredient --> CollectionOps
```

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:120-153]()

Estos métodos operan sobre las colecciones del producto mediante:

1. Cargar la entidad `Product` [src/main/java/com/foodie/application/service/ProductService.java:121-122]()
2. Resolver nombres (strings) a entidades mediante consultas al repositorio [src/main/java/com/foodie/application/service/ProductService.java:123]()
3. Modificar la colección usando `addAll()` o `removeAll()` [src/main/java/com/foodie/application/service/ProductService.java:125]()
4. Confiar en el dirty checking de JPA para persistir los cambios al commitear la transacción

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:120-153]()

---

## Resumen

El dominio de Producto y Menú implementa una estructura de catálogo flexible que separa las definiciones de producto de la organización de menús. Decisiones arquitectónicas clave incluyen:

- **Separación de entidades**: `Product`, `Allergen` e `Ingredient` son entidades independientes con relaciones muchos-a-muchos, permitiendo la reutilización y composición flexible.
- **Patrón de unión `MenuItem`**: La entidad `MenuItem` agrega metadatos de presentación (destacado, descuento) a las asociaciones menú-producto sin modificar los datos principales del producto.
- **Transformación DTO**: `ProductDto` proporciona una representación serializable y optimizada para la UI que aplana las relaciones a colecciones de cadenas.
- **Gestión de Lazy Loading**: Los métodos de servicio inicializan explícitamente las colecciones lazy dentro de los límites de la transacción para evitar problemas por cierre de sesión.
- **Operaciones granulares**: Operaciones atómicas (campo único) y completas (entidad completa) permiten distintos casos de uso en la capa de UI.

Este diseño satisface los requisitos de la aplicación para el seguimiento de alérgenos, configuración flexible de menús y gestión eficiente del catálogo de productos tanto en interfaces de usuario como administrativas.

**Fuentes:** [src/main/java/com/foodie/application/domain/Product.java:1-54](), [src/main/java/com/foodie/application/dto/ProductDto.java:1-59](), [src/main/java/com/foodie/application/service/ProductService.java:1-354](), [src/main/java/com/foodie/application/service/MenuItemService.java:1-117]()
