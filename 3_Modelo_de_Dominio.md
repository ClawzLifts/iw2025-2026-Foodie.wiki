# Modelo de Dominio

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página wiki:

- [src/main/java/com/foodie/application/domain/Allergen.java](src/main/java/com/foodie/application/domain/Allergen.java)
- [src/main/java/com/foodie/application/domain/Order.java](src/main/java/com/foodie/application/domain/Order.java)
- [src/main/java/com/foodie/application/domain/OrderStatus.java](src/main/java/com/foodie/application/domain/OrderStatus.java)
- [src/main/java/com/foodie/application/domain/Product.java](src/main/java/com/foodie/application/domain/Product.java)
- [src/main/java/com/foodie/application/domain/ProductList.java](src/main/java/com/foodie/application/domain/ProductList.java)
- [src/main/java/com/foodie/application/domain/User.java](src/main/java/com/foodie/application/domain/User.java)
- [src/main/java/com/foodie/application/dto/OrderDto.java](src/main/java/com/foodie/application/dto/OrderDto.java)
- [src/main/java/com/foodie/application/service/MenuItemService.java](src/main/java/com/foodie/application/service/MenuItemService.java)

</details>

## Propósito y Alcance

Este documento ofrece una visión completa del modelo de dominio de la aplicación Foodie, incluyendo las entidades centrales, sus relaciones y los patrones de persistencia de datos. El modelo de dominio representa los conceptos de negocio fundamentales de un sistema de gestión de restaurantes: productos, pedidos, usuarios, menús, alérgenos e ingredientes.

Para información sobre cómo se persisten estas entidades en la base de datos, consulta [[Capa de Acceso a Datos|24_Data_Access_Layer]]. Para detalles sobre cómo los servicios interactúan con estas entidades, consulta [[Capa de Servicio|7_Capa_de_Servicio]]. Para áreas de dominio específicas, consulta [[Dominio de Pedido|4_Dominio_de_Pedidos]], [[Dominio de Producto y Menú|5_Dominio_de_Producto_y_Menú]] y [[Dominio de Usuario|6_Dominio_de_Usuario]].

---

## Visión de Relaciones entre Entidades

El modelo de dominio consta de ocho entidades primarias gestionadas por JPA y varios objetos de valor auxiliares. El siguiente diagrama mapea la estructura completa de entidades con sus nombres de clases y relaciones clave:

```mermaid
erDiagram
    User ||--o{ Order : "places"
    User }o--|| Role : "has"

    Order ||--|| Payment : "has"
    Order ||--|| OrderStatus : "status"
    Order }o--|| User : "placed_by"
    Order ||--o{ ProductList : "contains_json"

    Product ||--o{ MenuItem : "featured_in"
    Product }o--o{ Allergen : "product_allergen"
    Product }o--o{ Ingredient : "product_ingredient"

    Menu ||--o{ MenuItem : "contains"
    MenuItem }o--|| Product : "references"
    MenuItem }o--|| Menu : "belongs_to"

    User {
        Integer id PK
        String username UK
        String email UK
        String password
        String fullName
        Long phoneNumber
        String address
        String profilePictureUrl
        Set_String allergies
        Integer role_id FK
        List_Order orders
    }

    Order {
        Integer id PK
        Integer user_id FK
        Integer payment_id FK
        List_ProductList items "jsonb"
        LocalDate date
        OrderStatus status
        String notes
        String deliveryAddress
    }

    Product {
        Integer id PK
        String name
        Double price
        String description
        String imageUrl
        Set_Allergen allergens
        Set_Ingredient ingredients
    }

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

    Payment {
        Integer id PK
        PaymentMethod method
        Double amount
        PaymentStatus status
    }

    Allergen {
        Integer id PK
        String name UK
    }

    Ingredient {
        Integer id PK
        String name
    }

    ProductList {
        Integer productId
        String productName
        Double price
        Integer quantity
    }

    Role {
        Integer id PK
        String name
    }
```

**Fuentes:** [src/main/java/com/foodie/application/domain/Order.java:1-54](), [src/main/java/com/foodie/application/domain/Product.java:1-54](), [src/main/java/com/foodie/application/domain/User.java:1-57](), [src/main/java/com/foodie/application/domain/ProductList.java:1-31]()

---

## Entidades Principales del Dominio

### Patrón de snapshot en `Order` y `ProductList`

La entidad `Order` representa una transacción de cliente e implementa un patrón de snapshot para los datos de productos. En lugar de mantener referencias FK a productos, cada pedido almacena una instantánea JSON de los artículos comprados en el momento de la compra.

**Estructura de la entidad `Order`:**

```mermaid
classDiagram
    class Order {
        +Integer id
        +User user
        +List~ProductList~ items
        +Payment payment
        +LocalDate date
        +OrderStatus status
        +String notes
        +String deliveryAddress
    }

    class ProductList {
        +Integer productId
        +String productName
        +Double price
        +Integer quantity
    }

    class OrderStatus {
        <<enumeration>>
        PENDING
        CONFIRMED
        PREPARING
        READY
        ON_THE_WAY
        COMPLETED
        CANCELLED
        FAILED
    }

    class Payment {
        +Integer id
        +PaymentMethod method
        +Double amount
        +PaymentStatus status
    }

    Order "1" *-- "*" ProductList : contiene como JSON
    Order --> OrderStatus : tiene estado
    Order --> Payment : referencia
    Order --> User : realizado por
```

Detalles clave de implementación:

| Aspecto                    | Implementación                                                     | Ubicación                  |
| -------------------------- | ------------------------------------------------------------------ | -------------------------- |
| **Almacenamiento JSON**    | `@JdbcTypeCode(SqlTypes.JSON)` con `columnDefinition = "jsonb"`    | [Order.java:30-32]()       |
| **Patrón Snapshot**        | `ProductList` no es una entidad JPA; se almacena como objeto valor | [ProductList.java:1-31]()  |
| **Comportamiento Cascade** | `Payment` usa `CascadeType.ALL` para persistencia automática       | [Order.java:34-36]()       |
| **Ciclo de estados**       | Enum de 8 estados para seguir la progresión del pedido             | [OrderStatus.java:10-50]() |
| **Relación con User**      | `@ManyToOne(optional = false)` exige usuario en el pedido          | [Order.java:26-28]()       |

El patrón snapshot garantiza que los pedidos históricos se mantengan precisos aunque cambien los datos del producto (nombre, precio) en el catálogo. La clase `ProductList` [ProductList.java:22-29]() captura el estado del producto en el momento de la compra con los campos: `productId`, `productName`, `price` y `quantity`.

**Fuentes:** [src/main/java/com/foodie/application/domain/Order.java:1-54](), [src/main/java/com/foodie/application/domain/ProductList.java:1-31](), [src/main/java/com/foodie/application/domain/OrderStatus.java:1-51]()

---

### Entidades del catálogo de productos

El catálogo de productos está compuesto por las entidades `Product`, `Allergen` e `Ingredient` con relaciones muchos-a-muchos para rastrear la composición de productos e información de alérgenos.

**Relaciones de la entidad `Product`:**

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

    Product "*" --> "*" Allergen : product_allergen
    Product "*" --> "*" Ingredient : product_ingredient
```

**Configuración de tablas de unión:**

| Relación           | Tabla de unión       | Columna join | Columna inversa | Ubicación              |
| ------------------ | -------------------- | ------------ | --------------- | ---------------------- |
| Product-Allergen   | `product_allergen`   | `product_id` | `allergen_id`   | [Product.java:36-42]() |
| Product-Ingredient | `product_ingredient` | `product_id` | `ingredient_id` | [Product.java:44-50]() |

**Anotaciones en las entidades:**

La entidad `Product` [Product.java:12-52]() utiliza:

- `@Entity` y `@Table(name = "product")` para el mapeo JPA
- `@Builder` de Lombok para construcción fluida
- `@ToString(exclude = "allergens")` para evitar referencias circulares en logs
- `@Column(nullable = false)` en `name`, `price` y `description` para campos obligatorios
- `@ManyToMany` con `@JoinTable` para las relaciones complejas

La entidad `Allergen` [Allergen.java:15-22]() fuerza unicidad con `@Column(nullable = false, unique = true)` en el campo `name`, evitando entradas duplicadas.

**Fuentes:** [src/main/java/com/foodie/application/domain/Product.java:1-54](), [src/main/java/com/foodie/application/domain/Allergen.java:1-23]()

---

### Usuario y autenticación

La entidad `User` gestiona cuentas de clientes, autenticación y control de acceso basado en roles.

**Estructura de la entidad `User`:**

| Campo               | Tipo          | Restricciones     | Propósito                             |
| ------------------- | ------------- | ----------------- | ------------------------------------- |
| `id`                | `Integer`     | PK, autoincrement | Identificador único                   |
| `username`          | `String`      | Único             | Credencial de inicio                  |
| `email`             | `String`      | Único             | Contacto y autenticación              |
| `password`          | `String`      | -                 | Contraseña hasheada                   |
| `fullName`          | `String`      | -                 | Nombre para mostrar                   |
| `phoneNumber`       | `Long`        | -                 | Número de contacto                    |
| `address`           | `String`      | -                 | Dirección de entrega por defecto      |
| `profilePictureUrl` | `String`      | -                 | URL de avatar                         |
| `allergies`         | `Set<String>` | -                 | Preferencias de alérgenos del usuario |
| `role`              | `Role`        | FK, not null      | Control de acceso                     |
| `orders`            | `List<Order>` | -                 | Historial de pedidos                  |

Detalles clave de implementación:

1. **Control por roles:** Relación `@ManyToOne` con `Role` [User.java:49-51]() con `nullable = false` obliga a que cada usuario tenga un rol.
2. **Historial de pedidos:** `@OneToMany` con `@JsonIgnore` [User.java:53-55]() evita serialización circular al convertir usuarios a JSON.
3. **Seguimiento de alérgenos:** Se usa `Set<String>` para alergias del usuario [User.java:47]() en lugar de referencias a entidades, permitiendo notas flexibles definidas por el usuario.
4. **Mapeo de tabla:** `@Table(name = "users")` [User.java:30]() evita conflicto con la palabra reservada SQL "user".

**Fuentes:** [src/main/java/com/foodie/application/domain/User.java:1-57]()

---

### Estructura del menú

El sistema de menús usa un patrón de entidad de unión con `Menu` y `MenuItem` para crear agrupaciones flexibles de productos con metadatos adicionales.

**Vinculación Menú-Producto:**

```mermaid
classDiagram
    class Menu {
        +Integer id
        +String name
    }

    class MenuItem {
        +Integer id
        +Product product
        +Menu menu
        +Boolean featured
        +Integer discountPercentage
    }

    class Product {
        +Integer id
        +String name
        +Double price
        +String description
    }

    Menu "1" *-- "*" MenuItem : contiene
    MenuItem "*" --> "1" Product : referencia
    MenuItem "*" --> "1" Menu : pertenece_a
```

Operaciones del `MenuItemService`:

La clase `MenuItemService` [MenuItemService.java:14-117]() proporciona operaciones para gestionar las relaciones menú-producto:

| Método                           | Parámetros                                        | Propósito                      | Ubicación                        |
| -------------------------------- | ------------------------------------------------- | ------------------------------ | -------------------------------- |
| `addMenuItem`                    | `productId, menuId, featured, discountPercentage` | Vincular producto a menú       | [MenuItemService.java:36-40]()   |
| `addMenuItem`                    | `productId, menu, featured, discountPercentage`   | Alternativa con entidad Menu   | [MenuItemService.java:52-60]()   |
| `getMenuItems`                   | `menuId`                                          | Recuperar ítems del menú       | [MenuItemService.java:62-64]()   |
| `deleteMenuItem`                 | `menuId, productId`                               | Eliminar producto del menú     | [MenuItemService.java:67-73]()   |
| `updateMenuItem`                 | `menuItemId, featured, discountPercentage`        | Actualizar metadatos           | [MenuItemService.java:83-93]()   |
| `updateMenuItemByMenuAndProduct` | `menuId, productId, featured, discountPercentage` | Actualizar por clave compuesta | [MenuItemService.java:105-115]() |

El `MenuItem` enriquece la relación menú-producto con:

- **Flag de destacado** (`Boolean featured`) — marca ítems para visualización especial
- **Porcentaje de descuento** (`Integer discountPercentage`) — aplica precios promocionales

**Fuentes:** [src/main/java/com/foodie/application/service/MenuItemService.java:1-118]()

---

## Mapeo JPA y patrones de persistencia

### Anotaciones en entidades

Todas las entidades de dominio usan anotaciones JPA estándar para el mapeo ORM:

```mermaid
graph TB
    subgraph "Anotaciones de Entidad JPA"
        Entity["@Entity<br/>Marca la clase como entidad JPA"]
        Table["@Table(name)<br/>Especifica el nombre de la tabla"]
        Id["@Id<br/>Campo clave primaria"]
        GeneratedValue["@GeneratedValue<br/>Estrategia de autoincremento"]
        Column["@Column<br/>Restricciones de columna"]
    end

    subgraph "Anotaciones de Relación"
        ManyToOne["@ManyToOne<br/>Muchos a uno"]
        OneToMany["@OneToMany<br/>Uno a muchos"]
        OneToOne["@OneToOne<br/>Uno a uno"]
        ManyToMany["@ManyToMany<br/>Muchos a muchos con tabla de unión"]
        JoinTable["@JoinTable<br/>Especifica detalles de la tabla de unión"]
        JoinColumn["@JoinColumn<br/>Columna FK"]
    end

    subgraph "Anotaciones de Lombok"
        Data["@Data<br/>Genera getters/setters/toString"]
        Builder["@Builder<br/>Habilita patrón builder"]
        NoArgsConstructor["@NoArgsConstructor<br/>Constructor por defecto"]
        AllArgsConstructor["@AllArgsConstructor<br/>Constructor con todos los args"]
        ToString["@ToString(exclude)<br/>toString personalizado"]
    end

    Entity --> Table
    Id --> GeneratedValue
    Entity --> Column

    Entity --> ManyToOne
    Entity --> OneToMany
    Entity --> OneToOne
    Entity --> ManyToMany
    ManyToMany --> JoinTable
    ManyToOne --> JoinColumn
    OneToOne --> JoinColumn

    Entity --> Data
    Entity --> Builder
    Entity --> NoArgsConstructor
    Entity --> AllArgsConstructor
    Data --> ToString
```

**Fuentes:** [src/main/java/com/foodie/application/domain/Product.java:1-54](), [src/main/java/com/foodie/application/domain/Order.java:1-54](), [src/main/java/com/foodie/application/domain/User.java:1-57]()

---

### Almacenamiento JSON con Hibernate

La entidad `Order` usa el tipo JSONB de PostgreSQL para almacenar la lista de productos, proporcionando flexibilidad y rendimiento de consulta:

**Implementación:**

```java
@JdbcTypeCode(SqlTypes.JSON)
@Column(columnDefinition = "jsonb")
private List<ProductList> items = new ArrayList<>();
```

**Beneficios:**

- **Precisión histórica:** Los detalles del producto quedan congelados en el momento de la compra
- **Flexibilidad del esquema:** La estructura del producto puede evolucionar sin migraciones
- **Rendimiento:** JSONB de PostgreSQL es indexable y consultable
- **Simplicidad:** Evita la necesidad de una tabla de unión `OrderItem`

La clase `ProductList` [ProductList.java:18-30]() es una clase Java plana (no entidad JPA), lo que la hace ligera para la serialización JSON.

**Fuentes:** [src/main/java/com/foodie/application/domain/Order.java:30-32](), [src/main/java/com/foodie/application/domain/ProductList.java:1-31]()

---

### Patrón de transformación a DTO

Las entidades de dominio se transforman a DTOs para la transferencia de datos entre servicio y UI, evitando acoplamientos fuertes entre capas:

**Transformación `OrderDto`:**

```mermaid
graph LR
    Order["Entidad Order<br/>(Capa de Dominio)"] -->|"OrderDto.fromOrder()"| OrderDto["OrderDto<br/>(Capa Servicio/UI)"]

    subgraph "Detalles de la transformación"
        ExtractUser["Extraer User.username"]
        ConvertItems["Convertir ProductList a ProductListDto"]
        ConvertPayment["Convertir Payment a PaymentDto"]
    end

    Order --> ExtractUser
    Order --> ConvertItems
    Order --> ConvertPayment

    ExtractUser --> OrderDto
    ConvertItems --> OrderDto
    ConvertPayment --> OrderDto
```

La clase `OrderDto` [OrderDto.java:24-52]() proporciona el método estático `fromOrder()` que:

1. Extrae el `username` desde la entidad `User` [OrderDto.java:41]()
2. Convierte cada `ProductList` a `ProductListDto` mediante operaciones de streams [OrderDto.java:44-46]()
3. Convierte `Payment` a `PaymentDto` con seguridad ante null [OrderDto.java:47]()
4. Usa `@Builder` de Lombok para una construcción limpia [OrderDto.java:39-50]()

El patrón DTO evita:

- Excepciones por lazy loading en la capa UI
- Problemas de serialización circular
- Exposición de relaciones internas de entidades
- Modificaciones accidentales de entidades desde código de UI

**Fuentes:** [src/main/java/com/foodie/application/dto/OrderDto.java:1-53]()

---

## Principios de diseño

### Patrones de diseño en entidades

El modelo de dominio sigue varios patrones JPA y de diseño orientado al dominio:

| Patrón                      | Implementación                             | Beneficios                                      | Ejemplo                        |
| --------------------------- | ------------------------------------------ | ----------------------------------------------- | ------------------------------ |
| **Patrón Snapshot**         | Almacenar copia JSON de datos relacionados | Precisión histórica, evita problemas de cascada | [Order.items como JSONB]()     |
| **Entidad de unión**        | `MenuItem` enlaza `Menu` y `Product`       | Añade metadatos a las relaciones                | [flag featured, descuento]()   |
| **Objeto valor**            | `ProductList` no es entidad                | Ligero, embebible en JSON                       | [ProductList en Order]()       |
| **Gestión de cascade**      | Cascade explícito en `Payment`             | Control del comportamiento de persistencia      | [CascadeType.ALL en Payment]() |
| **Lazy Loading**            | Por defecto en colecciones                 | Optimización de rendimiento                     | [Set\<Allergen\> allergens]()  |
| **Seguridad bidireccional** | `@JsonIgnore` en relaciones inversas       | Evita ciclos de serialización                   | [User.orders excluido]()       |

### Integración con Lombok

Todas las entidades usan extensivamente anotaciones de Lombok para reducir boilerplate:

- **`@Data`**: Genera getters, setters, toString, equals, hashCode
- **`@Builder`**: Habilita patrón builder para construcción fluida
- **`@NoArgsConstructor`**: Requerido por JPA para instanciación de entidades
- **`@AllArgsConstructor`**: Usado junto a `@Builder` para la construcción
- **`@ToString(exclude)`**: Evita referencias circulares en logs

Esto reduce el código de entidades en aproximadamente un 60% manteniendo seguridad de tipos y soporte IDE.

**Fuentes:** [src/main/java/com/foodie/application/domain/Product.java:1-54](), [src/main/java/com/foodie/application/domain/Order.java:1-54](), [src/main/java/com/foodie/application/domain/User.java:1-57]()

---

## Resumen de cardinalidad de relaciones

La siguiente tabla resume todas las relaciones entre entidades en el modelo de dominio:

| Entidad origen | Relación    | Entidad destino | Cardinalidad | Lado dueño | Estrategia de unión        |
| -------------- | ----------- | --------------- | ------------ | ---------- | -------------------------- |
| Order          | user        | User            | Many-to-One  | Order      | Foreign key                |
| Order          | payment     | Payment         | One-to-One   | Order      | Foreign key con cascade    |
| Order          | items       | ProductList     | One-to-Many  | Order      | Array JSON (no JPA)        |
| User           | role        | Role            | Many-to-One  | User       | Foreign key                |
| User           | orders      | Order           | One-to-Many  | User       | Inverso de Order.user      |
| Product        | allergens   | Allergen        | Many-to-Many | Product    | Tabla `product_allergen`   |
| Product        | ingredients | Ingredient      | Many-to-Many | Product    | Tabla `product_ingredient` |
| MenuItem       | product     | Product         | Many-to-One  | MenuItem   | Foreign key                |
| MenuItem       | menu        | Menu            | Many-to-One  | MenuItem   | Foreign key                |
| Menu           | menuItems   | MenuItem        | One-to-Many  | Menu       | Inverso de MenuItem.menu   |

**Fuentes:** [src/main/java/com/foodie/application/domain/Order.java:1-54](), [src/main/java/com/foodie/application/domain/Product.java:1-54](), [src/main/java/com/foodie/application/domain/User.java:1-57]()
