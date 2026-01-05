# Servicio de Productos (Product Service)

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/domain/Allergen.java](src/main/java/com/foodie/application/domain/Allergen.java)
* [src/main/java/com/foodie/application/domain/Product.java](src/main/java/com/foodie/application/domain/Product.java)
* [src/main/java/com/foodie/application/dto/ProductDto.java](src/main/java/com/foodie/application/dto/ProductDto.java)
* [src/main/java/com/foodie/application/service/MenuItemService.java](src/main/java/com/foodie/application/service/MenuItemService.java)
* [src/main/java/com/foodie/application/service/ProductService.java](src/main/java/com/foodie/application/service/ProductService.java)

</details>

## Propósito y Alcance

El Servicio de Productos (`ProductService`) gestiona el catálogo de productos para la aplicación Foodie. Proporciona la lógica de negocio para crear, actualizar, eliminar y recuperar productos, junto con la gestión de sus asociaciones con alérgenos e ingredientes. Este servicio maneja operaciones transaccionales, preocupaciones de carga diferida (lazy-loading) y conversiones DTO para la capa de presentación.

Para la vinculación entre menú y productos y la gestión de ítems destacados, ver [[Servicios de Menú|11_Menu_Service]]. Para operaciones específicas de alérgenos más allá de las asociaciones de productos, ver [[Servicios de Soporte|12_Supporting_Services]].

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:1-354]()

---

## Visión General del Servicio

`ProductService` es un servicio gestionado por Spring (`@Service`) que orquesta las operaciones del catálogo de productos. Sirve como la fachada entre la capa de UI y la capa de persistencia de datos, coordinando con múltiples repositorios y servicios para gestionar entidades de productos y sus relaciones.

### Responsabilidades Clave

| Responsabilidad | Descripción |
| --- | --- |
| **CRUD de Productos** | Crear, leer, actualizar y eliminar entidades de producto |
| **Gestión de Alérgenos** | Añadir y remover asociaciones de alérgenos para productos |
| **Gestión de Ingredientes** | Añadir y remover asociaciones de ingredientes para productos |
| **Manejo de Lazy Loading** | Inicializar ansiosamente (eagerly) colecciones lazy para prevenir `LazyInitializationException` |
| **Conversión DTO** | Transformar entidades de dominio a DTOs para consumo de la UI |
| **Gestión de Transacciones** | Asegurar consistencia de datos a través de operaciones `@Transactional` |

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:17-31]()

---

## Dependencias del Servicio

```mermaid
graph TB
    ProductService["ProductService"]
    
    subgraph "Capa de Repositorio"
        ProductRepo["ProductRepository"]
        AllergenRepo["AllergenRepository"]
        IngredientRepo["IngredientRepository"]
    end
    
    subgraph "Capa de Servicio"
        IngredientService["IngredientService"]
    end
    
    subgraph "Modelo de Dominio"
        Product["Entidad Product"]
        Allergen["Entidad Allergen"]
        Ingredient["Entidad Ingredient"]
    end
    
    ProductService -->|"inyectado"| ProductRepo
    ProductService -->|"inyectado"| AllergenRepo
    ProductService -->|"inyectado"| IngredientRepo
    ProductService -->|"inyectado"| IngredientService
    
    ProductRepo -->|"gestiona"| Product
    AllergenRepo -->|"gestiona"| Allergen
    IngredientRepo -->|"gestiona"| Ingredient
    
    Product -->|"@ManyToMany"| Allergen
    Product -->|"@ManyToMany"| Ingredient

```

**Dependencias Inyectadas:**

* `ProductRepository` - Repositorio primario para persistencia de productos.
* `AllergenRepository` - Repositorio para consultar entidades de alérgenos por nombre.
* `IngredientRepository` - Repositorio para consultar entidades de ingredientes por nombre.
* `IngredientService` - Servicio para buscar o crear entidades de ingredientes.

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:20-31](), [src/main/java/com/foodie/application/domain/Product.java:36-50]()

---

## Estructura de la Entidad Product

La entidad `Product` representa un ítem del menú en el catálogo con la siguiente estructura:

```mermaid
classDiagram
    class Product {
        +Integer id
        +String name
        +Double price
        +String description
        +String imageUrl
        +Set~Allergen~ allergens
        +Set~Ingredient~ ingredients
    }
    
    class Allergen {
        +Integer id
        +String name
    }
    
    class Ingredient {
        +Integer id
        +String name
    }
    
    Product "*" -- "*" Allergen : product_allergen
    Product "*" -- "*" Ingredient : product_ingredient

```

**Anotaciones de la Entidad:**

* `@Entity` y `@Table(name = "product")` - Mapeo de entidad JPA.
* Relaciones `@ManyToMany` con `@JoinTable` para alérgenos e ingredientes.
* `@ToString(exclude = "allergens")` - Previene recursión infinita en toString().

**Fuentes:** [src/main/java/com/foodie/application/domain/Product.java:8-52](), [src/main/java/com/foodie/application/domain/Allergen.java:1-23]()

---

## Operaciones de Creación de Productos

### Creación Básica de Productos

El servicio proporciona múltiples métodos sobrecargados para crear productos con varios niveles de complejidad:

```mermaid
graph LR
    UI["Capa UI"]
    
    subgraph "Métodos de Creación ProductService"
        createProduct["createProduct<br/>(name, desc, price, imageUrl)"]
        createWithAllergens["createProductWithAllergenNames<br/>(+allergenNames)"]
        createWithBoth["createProductWithAllergenNamesAndIngredients<br/>(+allergenNames, +ingredientNames)"]
    end
    
    createProduct -->|"1. Construir entidad Product"| Save["productRepository.save()"]
    createWithAllergens -->|"1. Consultar alérgenos"| AllergenRepo["allergenRepository.findByNameIn()"]
    AllergenRepo -->|"2. Construir Product con alérgenos"| Save
    createWithBoth -->|"1. Consultar alérgenos"| AllergenRepo
    createWithBoth -->|"2. Buscar/crear ingredientes"| IngredientSvc["ingredientService.findOrCreateByNames()"]
    IngredientSvc -->|"3. Construir Product con ambos"| Save
    
    UI --> createProduct
    UI --> createWithAllergens
    UI --> createWithBoth

```

### Detalles de Métodos de Creación

| Método | Parámetros | Tipo de Retorno | Transacción |
| --- | --- | --- | --- |
| `createProduct` | name, description, price, imageUrl | `Product` | `@Transactional` |
| `createProductWithAllergenNames` | +allergenNames (Set<String>) | `Product` | `@Transactional` |
| `createProductWithAllergenNamesAndIngredients` | +allergenNames, +ingredientNames | `Product` | `@Transactional` |

**Detalles Clave de Implementación:**

* Todos los métodos de creación retornan la entidad `Product` persistida con el ID generado.
* Los nombres de alérgenos se resuelven a entidades `Allergen` vía `allergenRepository.findByNameIn()`.
* Los ingredientes se resuelven vía `ingredientService.findOrCreateByNames()`, lo cual crea ingredientes faltantes automáticamente.
* Todas las operaciones son transaccionales para asegurar atomicidad.

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:164-243]()

---

## Operaciones de Actualización de Productos

### Variantes de Métodos de Actualización

El servicio proporciona métodos de actualización granulares para modificar propiedades individuales o actualizaciones completas del producto:

```mermaid
graph TB
    subgraph "Actualizaciones Granulares"
        updateName["updateProductName<br/>(productId, newName)"]
        updatePrice["updateProductPrice<br/>(productId, newPrice)"]
        updateDesc["updateProductDescription<br/>(productId, newDescription)"]
    end
    
    subgraph "Actualizaciones Completas"
        update["updateProduct<br/>(productId, name, desc, price, imageUrl)"]
        updateAllergens["updateProductWithAllergenNames<br/>(+allergenNames)"]
        updateFull["updateProductWithAllergenNamesAndIngredients<br/>(+allergenNames, +ingredientNames)"]
    end
    
    updateName -->|"1. findById()"| Product["Entidad Product"]
    Product -->|"2. setName()"| Product
    
    updateAllergens -->|"1. findById()"| Product
    Product -->|"2. Limpiar existentes"| ClearAllergens["allergens.clear()"]
    ClearAllergens -->|"3. Establecer nuevos alérgenos"| Product
    Product -->|"4. save()"| Persist["productRepository.save()"]
    
    updateFull -->|"1. findById()"| Product
    Product -->|"2. Actualizar todos los campos"| Product
    Product -->|"3. Limpiar ingredientes"| ClearIngredients["ingredients.clear()"]
    ClearIngredients -->|"4. Buscar/crear ingredientes"| IngredientSvc["ingredientService.findOrCreateByNames()"]
    IngredientSvc -->|"5. Establecer nuevas colecciones"| Product
    Product -->|"6. save()"| Persist

```

### Resumen de Métodos de Actualización

| Método | Propósito | Transacción | Efectos Secundarios |
| --- | --- | --- | --- |
| `updateProductName` | Actualizar solo nombre | `@Transactional` | Auto-guardado por Dirty checking |
| `updateProductPrice` | Actualizar solo precio | `@Transactional` | Auto-guardado por Dirty checking |
| `updateProductDescription` | Actualizar solo descripción | `@Transactional` | Auto-guardado por Dirty checking |
| `updateProduct` | Actualizar campos básicos | `@Transactional` | Llamada explícita `save()` |
| `updateProductWithAllergenNames` | Actualizar todo + alérgenos | `@Transactional` | Limpia alérgenos existentes |
| `updateProductWithAllergenNamesAndIngredients` | Actualizar todo + alérgenos + ingredientes | `@Transactional` | Limpia ingredientes existentes |

**Patrón Importante:** Los métodos de actualización granular (nombre, precio, descripción) confían en el "dirty checking" de JPA y no llaman explícitamente a `save()`, mientras que los métodos de actualización completa llaman explícitamente a `productRepository.save()`.

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:99-349]()

---

## Gestión de Alérgenos e Ingredientes

### Operaciones de Gestión de Asociaciones

```mermaid
graph TB
    subgraph "Operaciones con Alérgenos"
        addAllergens["addProductAllergens<br/>(productId, allergenNames)"]
        removeAllergens["removeProductAllergens<br/>(productId, allergenNames)"]
    end
    
    subgraph "Operaciones con Ingredientes"
        addIngredients["addProductIngredients<br/>(productId, ingredientNames)"]
        removeIngredients["removeProductIngredients<br/>(productId, ingredientNames)"]
    end
    
    addAllergens -->|"1. findById(productId)"| FetchProduct["Entidad Product"]
    addAllergens -->|"2. allergenRepository.findByNameIn()"| FetchAllergens["Set<Allergen>"]
    FetchProduct -->|"3. getAllergens().addAll()"| UpdateCollection["Actualizar Colección"]
    FetchAllergens -->|"3. getAllergens().addAll()"| UpdateCollection
    
    removeAllergens -->|"1. findById(productId)"| FetchProduct2["Entidad Product"]
    removeAllergens -->|"2. allergenRepository.findByNameIn()"| FetchAllergens2["Set<Allergen>"]
    FetchProduct2 -->|"3. getAllergens().removeAll()"| RemoveCollection["Remover de Colección"]
    FetchAllergens2 -->|"3. getAllergens().removeAll()"| RemoveCollection
    
    addIngredients -->|"1. findById(productId)"| FetchProduct3["Entidad Product"]
    addIngredients -->|"2. ingredientRepository.findByNameIn()"| FetchIngredients["Set<Ingredient>"]
    FetchProduct3 -->|"3. getIngredients().addAll()"| UpdateIngCollection["Actualizar Colección"]
    FetchIngredients -->|"3. getIngredients().addAll()"| UpdateIngCollection
    
    removeIngredients -->|"Patrón similar"| RemoveIngCollection["Remover de Colección"]

```

### Métodos de Asociación

| Método | Operación | Transacción | Notas |
| --- | --- | --- | --- |
| `addProductAllergens` | Añadir alérgenos al producto | `@Transactional` | Usa `addAll()` para preservar alérgenos existentes |
| `removeProductAllergens` | Remover alérgenos del producto | `@Transactional` | Usa `removeAll()` para remoción por lotes |
| `addProductIngredients` | Añadir ingredientes al producto | `@Transactional` | Usa `addAll()` para preservar ingredientes existentes |
| `removeProductIngredients` | Remover ingredientes del producto | `@Transactional` | Usa `removeAll()` para remoción por lotes |

**Patrón de Implementación:** Todos los métodos de asociación siguen un patrón consistente:

1. Recuperar la entidad producto vía `findById()`.
2. Consultar las entidades de asociación por nombre usando `findByNameIn()`.
3. Modificar la colección usando `addAll()` o `removeAll()`.
4. El dirty checking de JPA auto-persiste los cambios dentro de la transacción.

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:120-153]()

---

## Recuperación de Productos y Lazy Loading

### Problema de Lazy Loading y Solución

JPA usa carga diferida (lazy loading) para relaciones `@ManyToMany` por defecto. El servicio aborda la excepción `LazyInitializationException` inicializando ansiosamente las colecciones dentro de los límites transaccionales:

```mermaid
graph TB
    UI["Solicitud Capa UI"]
    
    subgraph "Sin Inicialización Ansiosa (Eager)"
        getAllBad["getAllProducts()"]
        FetchEntities["productRepository.findAll()"]
        ReturnLazy["Retornar Productos<br/>(alérgenos no cargados)"]
        UIAccess["UI accede a alérgenos"]
        Exception["LazyInitializationException<br/>Sesión cerrada!"]
        
        getAllBad --> FetchEntities
        FetchEntities --> ReturnLazy
        ReturnLazy --> UIAccess
        UIAccess --> Exception
    end
    
    subgraph "Con Inicialización Ansiosa (Correcto)"
        getAllGood["getAllProductsAsDto()<br/>@Transactional"]
        FetchAll["productRepository.findAll()"]
        ForceLoad["para cada producto:<br/>allergens.size()<br/>ingredients.size()"]
        ConvertDTO["ProductDto.fromProduct()"]
        ReturnDTO["Retornar List<ProductDto>"]
        
        getAllGood --> FetchAll
        FetchAll --> ForceLoad
        ForceLoad --> ConvertDTO
        ConvertDTO --> ReturnDTO
    end
    
    UI --> getAllBad
    UI --> getAllGood

```

### Métodos de Recuperación

| Método | Tipo de Retorno | Transacción | Inicialización Ansiosa (Eager) |
| --- | --- | --- | --- |
| `getAllProducts` | `List<Product>` | `@Transactional` | Alérgenos solamente |
| `getAllProductsAsDto` | `List<ProductDto>` | `@Transactional` | Alérgenos + Ingredientes |
| `getProductWithAllergens` | `Product` | `@Transactional` | Alérgenos solamente |

**Técnica de Inicialización Ansiosa:**

```java
// Forzar inicialización dentro de la transacción
if (product.getAllergens() != null) {
    product.getAllergens().size(); // Dispara carga lazy
}
if (product.getIngredients() != null) {
    product.getIngredients().size(); // Dispara carga lazy
}

```

Este patrón fuerza a Hibernate a cargar las colecciones antes de que la transacción cierre, previniendo excepciones cuando la UI accede a estas relaciones fuera del contexto transaccional.

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:42-96]()

---

## Patrón de Conversión DTO

### Estructura de ProductDto

`ProductDto` es un objeto de transferencia de datos serializable que expone datos del producto a la capa de presentación sin acoplarse a entidades JPA:

```mermaid
classDiagram
    class Product {
        +Integer id
        +String name
        +Double price
        +String description
        +String imageUrl
        +Set~Allergen~ allergens
        +Set~Ingredient~ ingredients
    }
    
    class ProductDto {
        +Integer id
        +String name
        +Double price
        +String description
        +String imageUrl
        +Set~String~ allergenNames
        +Set~String~ ingredients
        +fromProduct(Product) ProductDto$
    }
    
    class Allergen {
        +String name
    }
    
    class Ingredient {
        +String name
    }
    
    Product --> ProductDto : "ProductDto.fromProduct()"
    Product "*" -- "*" Allergen
    Product "*" -- "*" Ingredient
    ProductDto ..> Allergen : "extrae nombres"
    ProductDto ..> Ingredient : "extrae nombres"

```

### Implementación de la Conversión

El método estático `ProductDto.fromProduct()` realiza la transformación entidad-a-DTO:

```mermaid
graph LR
    Product["Entidad Product"]
    
    subgraph "Proceso de Conversión"
        ExtractBasic["Extraer campos básicos<br/>(id, name, price, etc.)"]
        StreamAllergens["allergens.stream()<br/>.map(Allergen::getName)"]
        StreamIngredients["ingredients.stream()<br/>.map(Ingredient::getName)"]
        BuildDto["ProductDto.builder()"]
    end
    
    Product --> ExtractBasic
    Product --> StreamAllergens
    Product --> StreamIngredients
    
    ExtractBasic --> BuildDto
    StreamAllergens --> BuildDto
    StreamIngredients --> BuildDto
    
    BuildDto --> DTOResult["ProductDto"]

```

**Beneficios del Patrón DTO:**

* Desacopla la UI del ciclo de vida de la entidad JPA.
* Previene excepciones de carga diferida en la capa de UI.
* Serializable para almacenamiento de sesión o serialización JSON.
* Simplifica la visualización de alérgenos/ingredientes (solo nombres).
* Reduce los datos transferidos al cliente (sin metadatos de entidad).

**Fuentes:** [src/main/java/com/foodie/application/dto/ProductDto.java:1-59]()

---

## Eliminación de Productos

El servicio proporciona un método de eliminación directo con validación de existencia:

```mermaid
graph TD
    removeProduct["removeProduct(productId)"]
    CheckExists["productRepository.existsById(productId)"]
    Decision{¿Existe?}
    ThrowException["lanzar EntityNotFoundException"]
    Delete["productRepository.deleteById(productId)"]
    
    removeProduct --> CheckExists
    CheckExists --> Decision
    Decision -->|No| ThrowException
    Decision -->|Sí| Delete

```

**Detalles de Implementación:**

* Método: `removeProduct(Integer productId)`
* Transacción: `@Transactional`
* Validación: Lanza `EntityNotFoundException` si el producto no existe.
* Cascada: JPA maneja la eliminación en cascada de las entradas de tablas de unión (product_allergen, product_ingredient).

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:33-39]()

---

## Gestión de Transacciones

Todas las operaciones mutables en `ProductService` están anotadas con `@Transactional` para asegurar propiedades ACID:

### Operaciones Transaccionales

| Tipo de Operación | Métodos | Alcance de Transacción |
| --- | --- | --- |
| **Crear** | `createProduct`, `createProductWithAllergenNames`, `createProductWithAllergenNamesAndIngredients` | Cada método es una transacción única |
| **Actualizar** | `updateProduct*`, `addProduct*`, `removeProduct*` | Cada método es una transacción única |
| **Eliminar** | `removeProduct` | Transacción única |
| **Leer** | `getAllProducts`, `getAllProductsAsDto`, `getProductWithAllergens` | Transacción de solo lectura |

### Comportamiento de Transacción

* **Atomicidad:** Todos los cambios dentro de un método tienen éxito o se revierten juntos.
* **Dirty Checking (Verificación de cambios):** JPA detecta automáticamente cambios en entidades y los persiste al hacer commit de la transacción.
* **Manejo de Excepciones:** `EntityNotFoundException` se lanza para IDs inválidos, disparando rollback.
* **Lazy Loading:** Las colecciones deben ser accedidas dentro del límite transaccional para evitar excepciones.

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:33-349]()

---

## Integración con Otros Servicios

### Patrón de Colaboración de Servicios

```mermaid
graph TB
    subgraph "Componentes Capa UI"
        MenuView["MenuView"]
        ProductMgmt["ProductManagementComponent"]
        MenuMgmt["MenuManagementComponent"]
    end
    
    subgraph "Capa de Servicio"
        ProductService["ProductService"]
        MenuItemService["MenuItemService"]
        IngredientService["IngredientService"]
        AllergenService["AllergenService"]
    end
    
    subgraph "Capa de Repositorio"
        ProductRepo["ProductRepository"]
        AllergenRepo["AllergenRepository"]
        IngredientRepo["IngredientRepository"]
    end
    
    MenuView -->|"Navegar productos"| ProductService
    ProductMgmt -->|"Operaciones CRUD"| ProductService
    MenuMgmt -->|"Obtener productos para menú"| ProductService
    
    MenuItemService -->|"Recuperar producto<br/>para ítem de menú"| ProductRepo
    ProductService -->|"Buscar/crear ingredientes"| IngredientService
    ProductService -->|"Consultar alérgenos"| AllergenRepo
    ProductService -->|"Consultar ingredientes"| IngredientRepo
    
    ProductService --> ProductRepo

```

### Detalles de Colaboración

**ProductService → IngredientService:**

* `ProductService` delega la creación/búsqueda de ingredientes a `IngredientService.findOrCreateByNames()`.
* Esto asegura una gestión consistente de entidades de ingredientes a través del sistema.
* [src/main/java/com/foodie/application/service/ProductService.java:216-218]()

**ProductService → AllergenService:**

* ProductService consulta `AllergenRepository` directamente por rendimiento (no se necesita lógica de creación).
* Los alérgenos son gestionados separadamente por `AllergenService` (ver [Servicios de Soporte](%234.5)).

**MenuItemService → ProductRepository:**

* `MenuItemService` consulta directamente `ProductRepository` al crear ítems de menú.
* Esto evita dependencia circular entre ProductService y MenuItemService.
* [src/main/java/com/foodie/application/service/MenuItemService.java:52-54]()

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:23-31](), [src/main/java/com/foodie/application/service/MenuItemService.java:16-24]()

---

## Resumen

`ProductService` proporciona una gestión integral del catálogo de productos con las siguientes características clave:

* **Integridad transaccional** para todas las operaciones mutables.
* **Métodos de creación/actualización flexibles** soportando varias combinaciones de alérgenos e ingredientes.
* **Mitigación de lazy loading** a través de inicialización ansiosa dentro de límites transaccionales.
* **Conversión DTO** para una separación limpia entre dominio y capas de presentación.
* **Composición de servicios** con IngredientService para preocupaciones transversales.
* **Coordinación de repositorios** a través de repositorios de Producto, Alérgeno e Ingrediente.

El servicio sigue las mejores prácticas de Spring con inyección por constructor, transacciones declarativas y clara separación de preocupaciones.

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:1-354](), [src/main/java/com/foodie/application/domain/Product.java:1-54](), [src/main/java/com/foodie/application/dto/ProductDto.java:1-59]()