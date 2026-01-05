# Capa de Acceso a Datos

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/dto/ProductDto.java](src/main/java/com/foodie/application/dto/ProductDto.java)
* [src/main/java/com/foodie/application/repository/IngredientRepository.java](src/main/java/com/foodie/application/repository/IngredientRepository.java)
* [src/main/java/com/foodie/application/service/IngredientService.java](src/main/java/com/foodie/application/service/IngredientService.java)
* [src/main/java/com/foodie/application/service/OrderService.java](src/main/java/com/foodie/application/service/OrderService.java)
* [src/main/java/com/foodie/application/service/ProductService.java](src/main/java/com/foodie/application/service/ProductService.java)

</details>

## Propósito y Alcance

Este documento describe la implementación de la capa de acceso a datos en la aplicación Foodie, la cual utiliza Spring Data JPA para abstraer las operaciones de base de datos. La capa de acceso a datos consiste en interfaces de repositorio que proporcionan operaciones CRUD y métodos de consulta personalizados para interactuar con la base de datos PostgreSQL.

Esta página cubre interfaces de repositorio, métodos de consulta, patrones de gestión de transacciones y estrategias de carga diferida (lazy loading). Para definiciones de entidades de dominio y relaciones, ver [[Modelo de Dominio|3_Modelo_de_Dominio]]. Para lógica de negocio que usa estos repositorios, ver [[Capa de Servicio|7_Capa_de_Servicio]].

---

## Arquitectura de Repositorios

La aplicación Foodie sigue el patrón Repository proporcionado por Spring Data JPA, donde las interfaces de repositorio extienden `JpaRepository` para heredar operaciones CRUD estándar y definir métodos de consulta personalizados a través de convenciones de nombrado de métodos y anotaciones.

### Mapeo Repositorio-Entidad

```mermaid
graph TB
    subgraph "Interfaces de Repositorio"
        OrderRepo["OrderRepository<br/>extends JpaRepository"]
        ProductRepo["ProductRepository<br/>extends JpaRepository"]
        UserRepo["UserRepository<br/>extends JpaRepository"]
        MenuRepo["MenuRepository<br/>extends JpaRepository"]
        IngredientRepo["IngredientRepository<br/>extends JpaRepository"]
        AllergenRepo["AllergenRepository<br/>extends JpaRepository"]
        PaymentRepo["PaymentRepository<br/>extends JpaRepository"]
        CashClosingRepo["CashClosingRepository<br/>extends JpaRepository"]
        EstablishmentRepo["EstablishmentRepository<br/>extends JpaRepository"]
    end
    
    subgraph "Entidades de Dominio"
        Order["Entidad Order"]
        Product["Entidad Product"]
        User["Entidad User"]
        Menu["Entidad Menu"]
        MenuItem["Entidad MenuItem"]
        Ingredient["Entidad Ingredient"]
        Allergen["Entidad Allergen"]
        Payment["Entidad Payment"]
        CashClosing["Entidad CashClosing"]
        Establishment["Entidad Establishment"]
    end
    
    subgraph "Capa de Servicio"
        OrderService["OrderService"]
        ProductService["ProductService"]
        IngredientService["IngredientService"]
    end
    
    OrderRepo -.gestiona.-> Order
    ProductRepo -.gestiona.-> Product
    UserRepo -.gestiona.-> User
    MenuRepo -.gestiona.-> Menu
    MenuRepo -.gestiona.-> MenuItem
    IngredientRepo -.gestiona.-> Ingredient
    AllergenRepo -.gestiona.-> Allergen
    PaymentRepo -.gestiona.-> Payment
    CashClosingRepo -.gestiona.-> CashClosing
    EstablishmentRepo -.gestiona.-> Establishment
    
    OrderService --> OrderRepo
    OrderService --> UserRepo
    ProductService --> ProductRepo
    ProductService --> AllergenRepo
    ProductService --> IngredientRepo
    IngredientService --> IngredientRepo

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:11-12](), [src/main/java/com/foodie/application/service/OrderService.java:37-39](), [src/main/java/com/foodie/application/service/ProductService.java:20-22](), [src/main/java/com/foodie/application/repository/IngredientRepository.java:9]()

---

## Interfaces de Repositorio

### OrderRepository

El `OrderRepository` proporciona acceso a datos para la entidad `Order` con extensos métodos de consulta personalizados para filtrar pedidos por estado, rango de fecha y usuario.

#### Métodos Estándar Heredados de JpaRepository

Todos los repositorios heredan estos métodos de `JpaRepository<Entity, ID>`:

* `findAll()` - recupera todas las entidades.
* `findById(ID)` - recupera entidad por clave primaria.
* `save(Entity)` - persiste o actualiza entidad.
* `delete(Entity)` - elimina entidad.
* `existsById(ID)` - verifica existencia de entidad.
* `deleteById(ID)` - elimina entidad por ID.

#### Métodos de Consulta Personalizados

| Firma del Método | Tipo de Consulta | Propósito |
| --- | --- | --- |
| `findByUserId(Integer userId)` | Consulta Derivada | Recupera todos los pedidos para un usuario específico |
| `findByStatus(OrderStatus status)` | Consulta Derivada | Filtra pedidos por enum de estado |
| `findByDateRange(LocalDate start, LocalDate end)` | Consulta Personalizada | Filtra pedidos dentro de rango de fechas |
| `findByStatusAndDateRange(OrderStatus, LocalDate, LocalDate)` | Consulta Personalizada | Filtrado combinado de estado y fecha |

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:218-220](), [src/main/java/com/foodie/application/service/OrderService.java:266-276](), [src/main/java/com/foodie/application/service/OrderService.java:298-299](), [src/main/java/com/foodie/application/service/OrderService.java:328-351]()

### ProductRepository

El `ProductRepository` gestiona la entidad `Product` y sus relaciones con alérgenos e ingredientes.

#### Métodos Observados

* `findAll()` - recupera todos los productos con colecciones lazy.
* `findById(Integer)` - recupera producto por ID.
* `save(Product)` - persiste entidad producto.
* `deleteById(Integer)` - elimina producto.
* `existsById(Integer)` - verifica existencia de producto.

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:34-39](), [src/main/java/com/foodie/application/service/ProductService.java:42-51](), [src/main/java/com/foodie/application/service/ProductService.java:88-96]()

### IngredientRepository

El `IngredientRepository` proporciona métodos de consulta especializados para búsquedas de ingredientes por nombre.

```java
public interface IngredientRepository extends JpaRepository<Ingredient, Integer> {
    Optional<Ingredient> findByName(String name);
    Set<Ingredient> findByNameIn(Set<String> names);
}

```

#### Métodos de Consulta Personalizados

| Firma del Método | Tipo de Consulta | Propósito |
| --- | --- | --- |
| `findByName(String name)` | Consulta Derivada | Encuentra ingrediente por coincidencia exacta de nombre |
| `findByNameIn(Set<String> names)` | Consulta Derivada | Encuentra múltiples ingredientes por nombres |

**Fuentes:** [src/main/java/com/foodie/application/repository/IngredientRepository.java:9-12]()

### AllergenRepository

El `AllergenRepository` proporciona métodos de consulta similares basados en nombre para búsquedas de alérgenos.

#### Métodos de Consulta Personalizados Inferidos

| Firma del Método | Tipo de Consulta | Propósito |
| --- | --- | --- |
| `findByNameIn(Set<String> names)` | Consulta Derivada | Encuentra múltiples alérgenos por nombres |

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:141-143](), [src/main/java/com/foodie/application/service/ProductService.java:187-188](), [src/main/java/com/foodie/application/service/ProductService.java:206](), [src/main/java/com/foodie/application/service/ProductService.java:278]()

### UserRepository

Referenciado en `OrderService` para búsquedas de usuario durante creación y recuperación de pedidos.

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:37](), [src/main/java/com/foodie/application/service/OrderService.java:71]()

---

## Patrones de Métodos de Consulta

Spring Data JPA soporta múltiples enfoques para definir métodos de consulta. La aplicación Foodie usa tanto consultas derivadas como consultas personalizadas.

### Métodos de Consulta Derivados

Spring Data JPA genera automáticamente consultas a partir de nombres de métodos siguiendo convenciones de nombrado específicas.

```mermaid
graph LR
    subgraph "Estructura Nombre de Método"
        Prefix["findBy / getBy<br/>deleteBy / countBy"]
        Property["Propiedad Entidad<br/>e.g., Status, Name, UserId"]
        Operator["Operador<br/>e.g., And, Or, In, Between"]
        Property2["Propiedad Adicional<br/>(opcional)"]
    end
    
    Prefix --> Property
    Property --> Operator
    Operator --> Property2
    
    subgraph "Ejemplos del Código Base"
        Ex1["findByStatus<br/>(OrderStatus status)"]
        Ex2["findByUserId<br/>(Integer userId)"]
        Ex3["findByName<br/>(String name)"]
        Ex4["findByNameIn<br/>(Set&lt;String&gt; names)"]
    end

```

**Fuentes:** [src/main/java/com/foodie/application/repository/IngredientRepository.java:10-11]()

### Consultas JPQL Personalizadas

Para consultas más complejas que no pueden expresarse a través del nombrado de métodos, los repositorios usan consultas JPQL personalizadas (inferidas de patrones de uso).

#### Consultas Personalizadas OrderRepository

Los siguientes métodos de consulta personalizados se usan en `OrderService`:

| Método | Parámetros | Tipo Retorno | Implementación |
| --- | --- | --- | --- |
| `findByDateRange` | `LocalDate start, LocalDate end` | `List<Order>` | Filtra por `date >= start AND date <= end` |
| `findByStatusAndDateRange` | `OrderStatus status, LocalDate start, LocalDate end` | `List<Order>` | Combina filtrado de estado y fecha |

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:365-371](), [src/main/java/com/foodie/application/service/OrderService.java:415-421]()

---

## Gestión de Transacciones

La capa de servicio usa la anotación `@Transactional` de Spring para gestionar transacciones de base de datos, asegurando consistencia de datos y manejo adecuado de relaciones de carga perezosa.

### Límites de Transacción

```mermaid
graph TD
    subgraph "Alcance Transacción Capa Servicio"
        ServiceMethod["Método @Transactional<br/>e.g., OrderService.addOrder"]
        
        subgraph "Contexto Transacción"
            LoadEntity["1. Cargar Entidad<br/>orderRepository.findById()"]
            ModifyEntity["2. Modificar Entidad<br/>order.setStatus()"]
            LazyInit["3. Inicializar Colecciones Lazy<br/>order.getItems().size()"]
            SaveEntity["4. Guardar Cambios<br/>orderRepository.save()"]
        end
        
        Commit["Commit Transacción<br/>Todos los cambios persistidos"]
        Rollback["Rollback Transacción<br/>Excepción ocurrió"]
    end
    
    ServiceMethod --> LoadEntity
    LoadEntity --> ModifyEntity
    ModifyEntity --> LazyInit
    LazyInit --> SaveEntity
    SaveEntity --> Commit
    SaveEntity -.excepción.-> Rollback

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:67-89](), [src/main/java/com/foodie/application/service/OrderService.java:430-436]()

### Métodos de Servicio Transaccionales

Los siguientes patrones demuestran el uso de transacciones a través de los servicios:

#### Transacción de Creación de Pedido

```java
@Transactional
public Integer addOrder(Integer userID, List<ProductListDto> products, 
                       String paymentMethod, String deliveryAddress, String notes) {
    // 1. Cargar entidad usuario
    Order newOrder = new Order();
    newOrder.setUser(userRepository.findById(userID).orElseThrow());
    
    // 2. Construir y establecer ítems del pedido
    List<ProductList> productList = products.stream()...;
    newOrder.setItems(productList);
    
    // 3. Persistir pedido
    newOrder = orderRepository.save(newOrder);
    
    // 4. Crear pago asociado (también transaccional)
    newOrder.setPayment(paymentService.createPayment(newOrder, paymentMethod));
    
    return newOrder.getId();
}

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:67-89]()

#### Transacción de Actualización de Producto

```java
@Transactional
public void updateProductWithAllergenNamesAndIngredients(Integer productId, String name, 
                                                        String description, Double price, 
                                                        String imageUrl, Set<String> allergenNames, 
                                                        Set<String> ingredientNames) {
    // 1. Cargar producto
    Product product = productRepository.findById(productId)
        .orElseThrow(...);
    
    // 2. Actualizar propiedades
    product.setName(name);
    product.setDescription(description);
    
    // 3. Resolver entidades alérgeno
    Set<Allergen> allergens = allergenRepository.findByNameIn(allergenNames);
    product.setAllergens(allergens);
    
    // 4. Limpiar y actualizar colección ingredientes
    product.getIngredients().clear();
    Set<Ingredient> ingredients = ingredientService.findOrCreateByNames(ingredientNames);
    product.setIngredients(ingredients);
    
    // 5. Persistir cambios
    productRepository.save(product);
}

```

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:293-320]()

#### Transacción Buscar-o-Crear Ingrediente

```java
@Transactional
public Set<Ingredient> findOrCreateByNames(Set<String> names) {
    if (names == null || names.isEmpty()) {
        return Set.of();
    }
    return names.stream()
        .map(name -> ingredientRepository.findByName(name)
            .orElseGet(() -> ingredientRepository.save(
                Ingredient.builder().name(name).build())))
        .collect(Collectors.toSet());
}

```

**Fuentes:** [src/main/java/com/foodie/application/service/IngredientService.java:34-43]()

### Patrones de Transacción

| Patrón | Uso | Ejemplo |
| --- | --- | --- |
| Transacción Lectura-Escritura | Por defecto para métodos `@Transactional` | Creación pedido, actualizaciones producto |
| Transacciones Anidadas | Servicio llamando a otro servicio transaccional | `OrderService.addOrder` llama a `PaymentService.createPayment` |
| Optimización Solo-Lectura | No usada explícitamente en el código base | Podría optimizar métodos de solo consulta |

---

## Estrategias de Carga Diferida (Lazy Loading)

Las entidades JPA usan carga diferida para relaciones de colección (`@OneToMany`, `@ManyToMany`) para evitar cargar grafos de objetos completos innecesariamente. Sin embargo, acceder a colecciones lazy fuera de un contexto de transacción causa `LazyInitializationException`.

### Problema de Lazy Loading y Soluciones

```mermaid
graph TB
    subgraph "Problema: LazyInitializationException"
        Query["Consulta Repositorio<br/>findById() retorna Product"]
        CloseSession["Transacción Termina<br/>Sesión Hibernate Cierra"]
        AccessLazy["Capa Vista Accede<br/>product.getAllergens()"]
        Exception["LazyInitializationException<br/>Sin sesión disponible"]
    end
    
    Query --> CloseSession
    CloseSession --> AccessLazy
    AccessLazy --> Exception
    
    subgraph "Solución 1: Forzar Inicialización en Transacción"
        QuerySol1["Método @Transactional"]
        LoadEntity["Cargar Entidad"]
        ForceInit["Forzar Carga Colección Lazy<br/>entity.getCollection().size()"]
        ReturnEntity["Retornar Entidad Inicializada"]
    end
    
    QuerySol1 --> LoadEntity
    LoadEntity --> ForceInit
    ForceInit --> ReturnEntity
    
    subgraph "Solución 2: Conversión DTO en Transacción"
        QuerySol2["Método @Transactional"]
        LoadEntity2["Cargar Entidades"]
        ForceInit2["Inicializar Colecciones"]
        ConvertDTO["Convertir a DTOs<br/>ProductDto.fromProduct()"]
        ReturnDTO["Retornar DTOs"]
    end
    
    QuerySol2 --> LoadEntity2
    LoadEntity2 --> ForceInit2
    ForceInit2 --> ConvertDTO
    ConvertDTO --> ReturnDTO

```

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:59-77](), [src/main/java/com/foodie/application/service/OrderService.java:491-506]()

### Patrón de Inicialización Forzada

El patrón más común en el código base es inicializar explícitamente las colecciones lazy dentro de un método transaccional antes de retornar entidades o convertir a DTOs.

#### Ejemplo: Producto con Alérgenos

```java
@Transactional
public Product getProductWithAllergens(Integer productId) {
    Product product = productRepository.findById(productId)
        .orElseThrow(...);
    
    // Forzar carga de alérgenos dentro de la transacción
    if (product.getAllergens() != null) {
        product.getAllergens().size();  // Dispara carga lazy
    }
    return product;
}

```

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:87-96]()

#### Ejemplo: Todos los Productos como DTOs

```java
@Transactional
public List<ProductDto> getAllProductsAsDto() {
    List<Product> products = productRepository.findAll();
    
    // Inicializar ansiosamente todas las colecciones lazy dentro de la transacción
    for (Product product : products) {
        if (product.getAllergens() != null) {
            product.getAllergens().size(); // Forzar inicialización
        }
        if (product.getIngredients() != null) {
            product.getIngredients().size(); // Forzar inicialización
        }
    }
    
    // Convertir a DTOs dentro de la transacción
    return products.stream()
        .map(ProductDto::fromProduct)
        .collect(Collectors.toList());
}

```

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:59-77]()

#### Ejemplo: Pedidos con Ítems y Pago

```java
@Transactional
public List<OrderDto> getAllOrdersAsDto() {
    List<Order> orders = orderRepository.findAll();
    
    // Inicializar ansiosamente relaciones dentro de la transacción
    orders.forEach(order -> {
        if (order.getItems() != null) {
            order.getItems().size();  // Inicializar lista de ítems
        }
        if (order.getPayment() != null) {
            order.getPayment().getId();  // Inicializar entidad pago
        }
    });
    
    return orders.stream()
        .map(OrderDto::fromOrder)
        .collect(Collectors.toList());
}

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:491-506]()

### Estrategia de Conversión DTO

Los DTOs sirven como objetos de transferencia de datos que contienen solo los datos necesitados por la capa de presentación, evitando problemas de carga diferida por completo.

#### Conversión ProductDto

El método estático `ProductDto.fromProduct` extrae datos de asociaciones de entidad dentro de una transacción:

```java
public static ProductDto fromProduct(Product product) {
    // Extraer nombres alérgenos de colección lazy
    Set<String> allergenNames = product.getAllergens() != null ?
        product.getAllergens().stream()
            .map(Allergen::getName)
            .collect(Collectors.toSet()) :
        Collections.emptySet();
    
    // Extraer nombres ingredientes de colección lazy
    Set<String> ingredientNames = product.getIngredients() != null ?
        product.getIngredients().stream()
            .map(Ingredient::getName)
            .collect(Collectors.toSet()) :
        Collections.emptySet();
    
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

**Fuentes:** [src/main/java/com/foodie/application/dto/ProductDto.java:36-58]()

---

## Flujo de Ejecución de Consulta

El siguiente diagrama ilustra cómo fluye una consulta desde la capa de servicio a través del repositorio hasta la base de datos y de regreso.

```mermaid
sequenceDiagram
    participant Service as "OrderService"
    participant Repo as "OrderRepository"
    participant JPA as "Spring Data JPA"
    participant Hibernate as "Hibernate ORM"
    participant DB as "PostgreSQL"
    
    Service->>Repo: findByStatusAndDateRange(status, start, end)
    Repo->>JPA: Procesar nombre método o @Query
    JPA->>Hibernate: Generar consulta SQL
    Hibernate->>DB: SELECT * FROM orders WHERE status=? AND date BETWEEN ? AND ?
    DB-->>Hibernate: ResultSet
    Hibernate-->>JPA: List<Order> entities
    JPA-->>Repo: List<Order>
    Repo-->>Service: List<Order>
    
    Note over Service: Forzar inicialización colección lazy
    Service->>Service: order.getItems().size()
    Service->>Hibernate: Acceder colección lazy
    Hibernate->>DB: SELECT * FROM order_items WHERE order_id IN (...)
    DB-->>Hibernate: ResultSet
    Hibernate-->>Service: Colecciones inicializadas
    
    Note over Service: Convertir a DTOs
    Service->>Service: OrderDto.fromOrder(order)
    Service-->>Service: List<OrderDto>

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:415-421](), [src/main/java/com/foodie/application/service/OrderService.java:515-527]()

---

## Convenciones de Nombrado de Métodos de Repositorio

Spring Data JPA deriva consultas de nombres de métodos de repositorio siguiendo palabras clave y patrones específicos.

### Palabras Clave Soportadas

| Palabra Clave | Ejemplo Método | Condición Consulta Generada |
| --- | --- | --- |
| `findBy` | `findByStatus(OrderStatus)` | `WHERE status = ?` |
| `findBy...And...` | `findByStatusAndDate(OrderStatus, LocalDate)` | `WHERE status = ? AND date = ?` |
| `findBy...In` | `findByNameIn(Set<String>)` | `WHERE name IN (?)` |
| `existsBy` | `existsByUsername(String)` | `SELECT COUNT(*) WHERE username = ?` |
| `deleteBy` | `deleteByStatus(OrderStatus)` | `DELETE WHERE status = ?` |

### Patrones de Consulta Personalizados Usados

```mermaid
graph TB
    subgraph "Consultas Derivadas Simples"
        Q1["findByStatus<br/>Igualdad propiedad única"]
        Q2["findByUserId<br/>Búsqueda clave foránea"]
        Q3["findByName<br/>Coincidencia exacta cadena"]
    end
    
    subgraph "Consultas Colección"
        Q4["findByNameIn<br/>Cláusula IN para múltiples valores"]
    end
    
    subgraph "Consultas Rango (JPQL Personalizado)"
        Q5["findByDateRange<br/>Cláusula BETWEEN"]
    end
    
    subgraph "Consultas Compuestas (JPQL Personalizado)"
        Q6["findByStatusAndDateRange<br/>Múltiples condiciones"]
    end
    
    Simple["Acceso Propiedad Simple"]
    Collection["Parámetro Colección"]
    Range["Lógica Rango Fecha"]
    Compound["Criterios Múltiples"]
    
    Simple --> Q1
    Simple --> Q2
    Simple --> Q3
    Collection --> Q4
    Range --> Q5
    Compound --> Q6

```

**Fuentes:** [src/main/java/com/foodie/application/repository/IngredientRepository.java:10-11](), [src/main/java/com/foodie/application/service/OrderService.java:266-276]()

---

## Gestión de Estado de Entidad

Spring Data JPA gestiona estados del ciclo de vida de la entidad. Entender estos estados es crucial para el uso adecuado del repositorio.

### Estados del Ciclo de Vida de Entidad

| Estado | Descripción | Operación Ejemplo |
| --- | --- | --- |
| **Transitorio (Transient)** | No asociado con contexto de persistencia | `new Order()` |
| **Persistente (Persistent)** | Gestionado por contexto de persistencia, cambios rastreados | Después de `repository.save()` |
| **Separado (Detached)** | Fue persistente pero sesión cerrada | Después de que termina transacción |
| **Removido (Removed)** | Programado para eliminación | Después de `repository.delete()` |

### Operaciones de Guardado

El método `save()` se comporta diferente basado en el estado de la entidad:

#### Nueva Entidad (Transitoria → Persistente)

```java
@Transactional
public Integer addOrder(...) {
    Order newOrder = new Order();  // Estado transitorio
    newOrder.setUser(...);
    newOrder.setItems(...);
    
    newOrder = orderRepository.save(newOrder);  // Ahora persistente, ID generado
    return newOrder.getId();  // ID está disponible
}

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:70-88]()

#### Actualización Entidad Existente (Estado Persistente)

```java
@Transactional
public void updateOrder(Integer orderID, OrderStatus newStatus) {
    Order order = orderRepository.findById(orderID)
        .orElseThrow(...);  // Entidad cargada es persistente
    
    order.setStatus(newStatus);  // Cambio es rastreado
    orderRepository.save(order);  // Explícitamente vaciar cambios (flush)
}

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:430-436]()

**Nota:** En muchos casos, llamar explícitamente a `save()` en una entidad persistente es innecesario porque Spring vacía automáticamente los cambios rastreados al commit de la transacción. Sin embargo, llamar a `save()` asegura sincronización inmediata y es una práctica defensiva.

---

## Consideraciones de Rendimiento

### Patrones de Optimización de Consulta

El código base demuestra varios patrones para optimizar el acceso a datos:

#### 1. Filtrado a Nivel de Base de Datos

El filtrado se realiza a nivel de base de datos en lugar de en memoria para minimizar transferencia de datos:

```java
public List<Order> filterOrders(OrderFilterDto filter) {
    // Filtrado nivel base de datos usando métodos repositorio
    if (hasStatus && hasDateRange) {
        return orderRepository.findByStatusAndDateRange(
            orderStatus, filter.getStartDate(), filter.getEndDate());
    } else if (hasStatus) {
        return orderRepository.findByStatus(orderStatus);
    }
    // ... otras condiciones
}

```

**Fuentes:** [src/main/java/com/foodie/application/service/OrderService.java:239-277]()

#### 2. Inicialización por Lotes

Al cargar múltiples entidades, las colecciones lazy se inicializan en un bucle para disparar consultas por lote:

```java
@Transactional
public List<ProductDto> getAllProductsAsDto() {
    List<Product> products = productRepository.findAll();
    
    // Inicializar todas colecciones lazy antes de convertir
    for (Product product : products) {
        if (product.getAllergens() != null) {
            product.getAllergens().size();
        }
        if (product.getIngredients() != null) {
            product.getIngredients().size();
        }
    }
    
    return products.stream()
        .map(ProductDto::fromProduct)
        .collect(Collectors.toList());
}

```

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:59-77]()

#### 3. Carga Selectiva

Solo cargar entidades relacionadas cuando se necesiten:

```java
// Carga producto sin relaciones
Product product = productRepository.findById(productId).orElseThrow();

// Carga producto con alérgenos explícitamente inicializados
@Transactional
public Product getProductWithAllergens(Integer productId) {
    Product product = productRepository.findById(productId).orElseThrow();
    if (product.getAllergens() != null) {
        product.getAllergens().size();
    }
    return product;
}

```

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:87-96]()

---

## Resumen

La capa de acceso a datos en la aplicación Foodie proporciona una abstracción limpia sobre operaciones de base de datos a través de repositorios Spring Data JPA. Características clave incluyen:

* **Patrón Repositorio**: Cada entidad de dominio tiene una interfaz de repositorio correspondiente extendiendo `JpaRepository`.
* **Consultas Derivadas**: Consultas simples generadas automáticamente de nombres de métodos (`findByStatus`, `findByNameIn`).
* **Consultas Personalizadas**: Consultas complejas usan JPQL personalizado o implementaciones de método (`findByDateRange`, `findByStatusAndDateRange`).
* **Gestión de Transacciones**: Anotaciones `@Transactional` aseguran consistencia de datos y carga lazy adecuada.
* **Estrategia de Carga Lazy**: Colecciones inicializadas explícitamente dentro de transacciones antes de conversión DTO.
* **Conversión DTO**: Servicios convierten entidades a DTOs dentro de límites de transacción para evitar excepciones de carga lazy.
* **Optimización de Rendimiento**: Filtrado ocurre a nivel base de datos; inicialización por lote reduce sobrecarga de consulta.

Esta arquitectura proporciona acceso a datos seguro en tipos con mínimo código repetitivo mientras mantiene clara separación entre acceso a datos y capas de lógica de negocio.