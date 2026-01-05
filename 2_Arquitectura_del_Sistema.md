# Arquitectura del Sistema

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página wiki:

- [README.md](README.md)
- [src/main/java/com/foodie/application/service/OrderService.java](src/main/java/com/foodie/application/service/OrderService.java)
- [src/main/java/com/foodie/application/ui/views/AdminPanelView.java](src/main/java/com/foodie/application/ui/views/AdminPanelView.java)

</details>

## Propósito y Alcance

Este documento describe la arquitectura general del sistema de la aplicación Foodie, incluyendo su diseño en capas, el stack tecnológico, la integración de frameworks y los patrones de interacción entre componentes. Proporciona una visión técnica de cómo los componentes arquitectónicos principales se integran para formar un sistema de gestión de restaurantes cohesionado.

Para información detallada sobre entidades de dominio y sus relaciones, consulta [[Modelo de Dominio|3_Modelo_de_Dominio]]. Para la implementación de la lógica de negocio a nivel de servicios, consulta [[Capa de Servicio|7_Capa_de_Servicio]]. Para componentes y vistas de la interfaz de usuario, consulta [[Capa de Interfaz de Usuario|13_User_Interface_Layer]].

---

## Stack Tecnológico

La aplicación Foodie está construida sobre una arquitectura full-stack moderna basada en Java, diseñada para renderizado del lado servidor y desarrollo ágil.

### Tecnologías Principales

| Componente                 | Tecnología       | Versión       | Propósito                                                      |
| -------------------------- | ---------------- | ------------- | -------------------------------------------------------------- |
| Entorno de ejecución       | Java             | 17/21         | Entorno de ejecución de la aplicación                          |
| Framework de Aplicación    | Spring Framework | 6.x           | Inyección de dependencias, gestión transaccional, seguridad    |
| Framework de Presentación  | Vaadin           | 24+           | Framework UI server-side con renderizado automático al cliente |
| ORM                        | Hibernate        | 6.x (vía JPA) | Mapeo objeto-relacional                                        |
| Base de datos              | PostgreSQL       | Última        | Almacenamiento relacional de datos                             |
| Herramienta de compilación | Maven            | Última        | Gestión de dependencias y automatización de builds             |

### Bibliotecas de Soporte

| Biblioteca          | Propósito                                             |
| ------------------- | ----------------------------------------------------- |
| Spring Boot         | Auto-configuración y servidor embebido                |
| Spring Security     | Autenticación y autorización                          |
| Spring Data JPA     | Abstracción de repositorios y generación de consultas |
| Hibernate Validator | Validación de beans (JSR-380)                         |
| Lombok              | Reducción de código repetitivo                        |
| Jackson             | Serialización/deserialización JSON                    |

```mermaid
graph TB
    subgraph "Entorno de ejecución"
        Java["Java 17/21<br/>JVM Runtime"]
    end

    subgraph "Capa de Aplicación"
        SpringBoot["Spring Boot<br/>Auto-configuración"]
        SpringCore["Spring Framework 6<br/>Contenedor Core"]
        SpringSecurity["Spring Security<br/>Autenticación"]
        SpringData["Spring Data JPA<br/>Capa de Repositorios"]
    end

    subgraph "Capa de Presentación"
        Vaadin["Vaadin 24+<br/>Framework UI"]
        VaadinSession["VaadinSession<br/>Gestión de Sesión"]
    end

    subgraph "Capa de Persistencia"
        Hibernate["Hibernate ORM<br/>Proveedor JPA"]
        PostgreSQL["PostgreSQL<br/>Base de Datos"]
    end

    subgraph "Herramientas de Desarrollo"
        Maven["Maven<br/>Herramienta de Build"]
        Lombok["Lombok<br/>Generación de Código"]
    end

    Java --> SpringBoot
    Java --> Vaadin
    SpringBoot --> SpringCore
    SpringCore --> SpringSecurity
    SpringCore --> SpringData
    SpringData --> Hibernate
    Hibernate --> PostgreSQL
    Vaadin --> SpringCore
    Vaadin --> VaadinSession
    Maven -.gestiona.-> SpringBoot
    Maven -.gestiona.-> Vaadin
    Lombok -.mejora.-> Java
```

**Figura 1: Integración del Stack Tecnológico**

Fuentes: [README.md:39-41]()

---

## Capas Arquitectónicas

La aplicación Foodie sigue un patrón clásico de arquitectura por capas con cinco capas diferenciadas, cada una con responsabilidades bien definidas.

```mermaid
graph TB
    subgraph "Capa 1: Presentación"
        Views["Vistas Vaadin<br/>MainView, CheckoutView, AdminPanelView<br/>MenuView, MyOrdersView, ProfileView"]
        Components["Componentes Reutilizables<br/>ShoppingCartComponent<br/>PaymentGatewayComponent<br/>InvoiceDialogComponent"]
        Layout["MainLayout<br/>Navegación y Cabecera"]
    end

    subgraph "Capa 2: Servicio"
        OrderService["OrderService"]
        ProductService["ProductService"]
        CartService["CartService"]
        MenuService["MenuService"]
        UserService["UserService"]
        MenuItemService["MenuItemService"]
        PaymentService["PaymentService"]
        AllergenService["AllergenService"]
        IngredientService["IngredientService"]
        CashClosingService["CashClosingService"]
        EstablishmentService["EstablishmentService"]
    end

    subgraph "Capa 3: Repositorio"
        OrderRepository["OrderRepository"]
        ProductRepository["ProductRepository"]
        UserRepository["UserRepository"]
        MenuRepository["MenuRepository"]
        AllergenRepository["AllergenRepository"]
        IngredientRepository["IngredientRepository"]
    end

    subgraph "Capa 4: Modelo de Dominio"
        Order["Order"]
        Product["Product"]
        User["User"]
        Menu["Menu"]
        MenuItem["MenuItem"]
        Payment["Payment"]
        Allergen["Allergen"]
        Ingredient["Ingredient"]
    end

    subgraph "Capa 5: Persistencia"
        PostgreSQL[("Base de Datos PostgreSQL")]
    end

    Views --> OrderService
    Views --> ProductService
    Views --> CartService
    Views --> UserService
    Components --> OrderService
    Components --> CartService

    OrderService --> OrderRepository
    ProductService --> ProductRepository
    MenuService --> MenuRepository
    UserService --> UserRepository

    OrderRepository --> Order
    ProductRepository --> Product
    UserRepository --> User
    MenuRepository --> Menu
    MenuRepository --> MenuItem

    Order --> PostgreSQL
    Product --> PostgreSQL
    User --> PostgreSQL
```

**Figura 2: Visión General de la Arquitectura por Capas**

### Capa 1: Presentación (Vaadin)

La capa de presentación está implementada con Vaadin 24+, proporcionando renderizado de componentes en el servidor con sincronización automática al cliente. Las vistas son clases Java anotadas con `@Route` que extienden componentes de layout de Vaadin.

**Componentes Clave:**

- **Vistas públicas**: `MainView`, `MenuView`, `CheckoutView`, `MyOrdersView`, `ProfileView`
- **Vistas admin**: `AdminPanelView` con componentes de gestión embebidos
- **Componentes compartidos**: `MainLayout`, `ShoppingCartComponent`, `PaymentGatewayComponent`, `InvoiceDialogComponent`
- **Almacenamiento de sesión**: `VaadinSession` para el estado del carrito

La navegación es declarativa usando anotaciones `@Route(value = "path", layout = MainLayout.class)`. Todas las vistas se registran automáticamente en el router de Vaadin al arrancar.

### Capa 2: Capa de Servicios (Spring)

La capa de servicios implementa la lógica de negocio y orquesta operaciones sobre múltiples repositorios. Todas las clases de servicio están anotadas con `@Service` y gestionadas por el contenedor de inyección de dependencias de Spring.

**Servicios Principales:**

- `OrderService`: Gestión del ciclo de vida de pedidos, actualizaciones de estado, filtrado, analítica de ventas [src/main/java/com/foodie/application/service/OrderService.java:34-35]()
- `ProductService`: Gestión del catálogo de productos, asociaciones de alérgenos/ingredientes
- `CartService`: Operaciones del carrito de compra basado en sesión
- `MenuService`: Configuración de menús y agrupación de productos
- `UserService`: Autenticación de usuarios y gestión de perfil

**Servicios de Soporte:**

- `MenuItemService`: Gestión de la relación menú-producto
- `PaymentService`: Procesamiento de pagos y seguimiento de estados
- `AllergenService`: Gestión de datos de alérgenos
- `IngredientService`: Gestión de datos de ingredientes
- `CashClosingService`: Conciliación diaria de caja
- `EstablishmentService`: Gestión de información del establecimiento

Los métodos anotados con `@Transactional` garantizan operaciones atómicas y límites transaccionales apropiados. Por ejemplo, `OrderService.addOrder()` [src/main/java/com/foodie/application/service/OrderService.java:67-89]() crea un pedido, lo guarda, crea un pago y los asocia dentro de una única transacción.

### Capa 3: Capa de Repositorios (Spring Data JPA)

La capa de repositorios proporciona abstracción de acceso a datos mediante interfaces de Spring Data JPA. Todos los repositorios extienden `JpaRepository<Entity, ID>` y obtienen operaciones CRUD automáticas además de métodos de consulta personalizados.

**Patrón Repositorio:**

```java
public interface OrderRepository extends JpaRepository<Order, Integer> {
    List<Order> findByUserId(Integer userId);
    List<Order> findByStatus(OrderStatus status);
    List<Order> findByDateRange(LocalDate start, LocalDate end);
    List<Order> findByStatusAndDateRange(OrderStatus status, LocalDate start, LocalDate end);
}
```

Spring Data JPA genera implementaciones de consultas en tiempo de ejecución basadas en convenciones de nombre de método o anotaciones `@Query` explícitas. Esto elimina el código repetitivo de acceso a datos.

### Capa 4: Modelo de Dominio

El modelo de dominio consta de entidades JPA anotadas con `@Entity`, `@Table` y anotaciones de relación (`@ManyToOne`, `@OneToMany`, etc.). Las entidades usan anotaciones de Lombok (`@Getter`, `@Setter`, `@Builder`) para reducir el boilerplate.

**Entidades Principales:**

- `Order`: Agregado transaccional que contiene ítems del pedido, referencia de pago, estado, detalles de entrega
- `Product`: Ítem del catálogo con precio, descripción, asociaciones a alérgenos/ingredientes
- `User`: Cuenta de usuario con credenciales de autenticación e información de perfil
- `Menu`: Contenedor para agrupar productos
- `MenuItem`: Entidad de unión que enlaza productos con menús y contiene metadatos (destacado/descuento)
- `Payment`: Detalles de la transacción de pago (método, importe, estado)

**Tipos Embebidos:**

- `ProductList`: Snapshot denormalizado de ítems del pedido almacenado como JSONB en `Order.items`

Consulta [[Modelo de Dominio|3_Modelo_de_Dominio]] para especificaciones detalladas de entidades.

### Capa 5: Persistencia

PostgreSQL actúa como el sistema de gestión de bases de datos relacional. Hibernate genera DDL a partir de las anotaciones JPA de las entidades y gestiona la evolución del esquema. La base de datos almacena todo el estado persistente de la aplicación salvo los carritos de compra en sesión.

**Gestión de Conexiones:**

- Spring Boot auto-configura el `DataSource` a partir de `application.properties`
- HikariCP proporciona pooling de conexiones para rendimiento
- Hibernate gestiona instancias de `EntityManager` con alcance transaccional

Fuentes: [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:1-225](), [src/main/java/com/foodie/application/service/OrderService.java:1-667]()

---

## Patrones de Interacción entre Componentes

### Patrón de Inyección de Dependencias

Todos los componentes son gestionados por el contenedor IoC de Spring. Las dependencias se inyectan mediante inyección por constructor, la práctica recomendada para dependencias obligatorias.

```mermaid
graph LR
    AdminPanelView["AdminPanelView<br/>@Route"]

    MenuService["MenuService<br/>@Service"]
    MenuItemService["MenuItemService<br/>@Service"]
    ProductService["ProductService<br/>@Service"]
    OrderService["OrderService<br/>@Service"]
    AllergenService["AllergenService<br/>@Service"]
    IngredientService["IngredientService<br/>@Service"]
    UserService["UserService<br/>@Service"]
    CashClosingService["CashClosingService<br/>@Service"]
    EstablishmentService["EstablishmentService<br/>@Service"]

    AdminPanelView -->|inyección por constructor| MenuService
    AdminPanelView -->|inyección por constructor| MenuItemService
    AdminPanelView -->|inyección por constructor| ProductService
    AdminPanelView -->|inyección por constructor| OrderService
    AdminPanelView -->|inyección por constructor| AllergenService
    AdminPanelView -->|inyección por constructor| IngredientService
    AdminPanelView -->|inyección por constructor| UserService
    AdminPanelView -->|inyección por constructor| CashClosingService
    AdminPanelView -->|inyección por constructor| EstablishmentService
```

**Figura 3: Inyección de Dependencias en AdminPanelView**

Ejemplo desde `AdminPanelView` [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:57-69]():

```java
public AdminPanelView(MenuService menuService, MenuItemService menuItemService,
                     ProductService productService, OrderService orderService,
                     AllergenService allergenService, IngredientService ingredientService,
                     UserService userService, CashClosingService cashClosingService,
                     EstablishmentService establishmentService) {
    this.menuService = menuService;
    this.menuItemService = menuItemService;
    this.productService = productService;
    this.orderService = orderService;
    this.allergenService = allergenService;
    this.ingredientService = ingredientService;
    this.userService = userService;
    this.cashClosingService = cashClosingService;
    this.establishmentService = establishmentService;
}
```

Spring resuelve e inyecta automáticamente las dependencias cuando crea la instancia de `AdminPanelView`.

### Patrón Facade en Servicios

Los servicios actúan como fachadas, ocultando la complejidad de los repositorios y ofreciendo operaciones de negocio de grano grueso a la capa de presentación. Este patrón es evidente en `OrderService`, que orquesta múltiples repositorios y servicios relacionados.

```mermaid
graph TB
    CheckoutView["CheckoutView<br/>Capa de Presentación"]

    OrderService["OrderService<br/>Fachada de Servicio"]

    UserRepository["UserRepository"]
    OrderRepository["OrderRepository"]
    PaymentService["PaymentService"]

    CheckoutView -->|"addOrder(userId, products, paymentMethod)"| OrderService

    OrderService -->|"1. findById(userId)"| UserRepository
    OrderService -->|"2. save(newOrder)"| OrderRepository
    OrderService -->|"3. createPayment(order, method)"| PaymentService
    OrderService -->|"4. asociar pago con pedido"| OrderRepository
```

**Figura 4: Patrón Facade en la Creación de Pedidos**

El método `addOrder()` [src/main/java/com/foodie/application/service/OrderService.java:67-89]() encapsula un flujo de trabajo de varios pasos:

1. Recuperar la entidad `User` desde `UserRepository`
2. Construir `Order` con los ítems `ProductList`
3. Guardar el pedido en `OrderRepository`
4. Delegar la creación del pago a `PaymentService`
5. Asociar el pago con el pedido

Esta complejidad queda oculta tras una única llamada al servicio.

### Patrón DTO

Los Data Transfer Objects (DTOs) desacoplan el modelo de dominio de la capa de presentación y previenen excepciones por carga perezosa fuera de los límites transaccionales.

**Ejemplo de Transformación DTO:**

- `OrderService.getAllOrdersAsDto()` [src/main/java/com/foodie/application/service/OrderService.java:491-506]() inicializa eagermente relaciones perezosas dentro de una transacción y luego convierte entidades a DTOs usando `OrderDto.fromOrder()`.
- Esto asegura que todos los datos estén cargados antes de salir de la capa de servicio, evitando `LazyInitializationException` en las vistas Vaadin.

### Gestión de Estado Basada en Sesión

El `CartService` utiliza `VaadinSession` para almacenar el estado del carrito, implementando almacenamiento transitorio con alcance de sesión en lugar de persistencia en la base de datos.

```mermaid
graph LR
    MenuView["MenuView"]
    CheckoutView["CheckoutView"]
    CartService["CartService"]
    VaadinSession["VaadinSession<br/>Almacenamiento por Usuario"]

    MenuView -->|"addToCart(product)"| CartService
    CartService -->|"almacenar ítems del carrito"| VaadinSession
    CheckoutView -->|"getCart()"| CartService
    CartService -->|"recuperar ítems del carrito"| VaadinSession
    CheckoutView -->|"clearCart()"| CartService
    CartService -->|"eliminar ítems del carrito"| VaadinSession
```

**Figura 5: Gestión de Carrito Basada en Sesión**

Esta elección de diseño cambia persistencia por rendimiento:

- **Ventajas**: Operaciones rápidas del carrito sin rondas a la base de datos, limpieza automática al expirar la sesión
- **Compromisos**: Los carritos se pierden en reinicios del servidor o expiración de sesión

### Métodos de Consulta en Repositorios

Spring Data JPA genera implementaciones de consulta a partir de las firmas de método. `OrderRepository` demuestra múltiples patrones de consulta:

**Consulta por un Solo Campo:**

```java
List<Order> findByStatus(OrderStatus status);
```

**Consulta por Rango de Fechas:**

```java
List<Order> findByDateRange(LocalDate start, LocalDate end);
```

**Consulta por Múltiples Condiciones:**

```java
List<Order> findByStatusAndDateRange(OrderStatus status, LocalDate start, LocalDate end);
```

`OrderService` ofrece métodos sobrecargados que aceptan tanto `String` como `OrderStatus` [src/main/java/com/foodie/application/service/OrderService.java:328-351](), convirtiendo cadenas a enums y delegando a métodos del repositorio. Esto salva la diferencia entre la capa de presentación (basada en cadenas) y la capa de dominio (basada en enums).

Fuentes: [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:57-69](), [src/main/java/com/foodie/application/service/OrderService.java:67-89](), [src/main/java/com/foodie/application/service/OrderService.java:491-506](), [src/main/java/com/foodie/application/service/OrderService.java:328-351]()

---

## Integración de Frameworks

### Integración con Spring Framework

Spring Framework 6 proporciona la base de la aplicación a través de:

**Contenedor de Inyección de Dependencias:**

- Escaneo de componentes vía `@SpringBootApplication`
- Registro automático de beans para clases anotadas con `@Service`, `@Repository`, `@Component`
- Inyección por constructor para dependencias explícitas

**Gestión Transaccional:**

- La anotación `@Transactional` para límites transaccionales declarativos
- Rollback automático en excepciones no comprobadas
- Integración con el ciclo de vida del `EntityManager` de JPA

**Integración de Seguridad:**

- Spring Security para autenticación/ autorización
- Control de acceso basado en roles (`ROLE_ADMIN`, `ROLE_USER`)
- Gestión automática de sesiones

### Integración Vaadin-Spring

Vaadin 24+ se integra con Spring mediante la extensión Vaadin-Spring:

**Registro Automático de Vistas:**

- Las vistas anotadas con `@Route` se descubren y registran automáticamente
- Spring gestiona las instancias de vista, permitiendo inyección de dependencias
- Los scopes de vista (p. ej., `@UIScope`, `@RouteScope`) controlan el ciclo de vida

**Gestión de Sesión:**

- `VaadinSession` proporciona almacenamiento por usuario accesible entre vistas
- Los atributos de sesión son type-safe (no requiere casteo)
- Limpieza automática al expirar la sesión

**Comunicación Servidor-Cliente:**

- Vaadin gestiona HTTP/WebSocket automáticamente
- La sincronización de estado de componentes es transparente
- Los eventos disparados en el cliente se ejecutan en el servidor

### Integración JPA-Hibernate

Spring Data JPA actúa como capa de abstracción sobre Hibernate:

**Abstracción de Repositorios:**

- `JpaRepository<T, ID>` provee operaciones CRUD estándar
- Métodos de consulta personalizados se generan desde firmas
- `@Query` para consultas complejas

**Gestión de Entidades:**

- Hibernate gestiona el ciclo de vida de las entidades (transitorio, persistente, detached)
- Dirty checking automático y flush en commit de transacción
- Lazy loading con proxies para asociaciones

**Gestión del Esquema:**

- `spring.jpa.hibernate.ddl-auto` controla la generación del esquema
- Las anotaciones de entidades impulsan la generación de DDL
- Flyway o Liquibase pueden integrarse para migraciones

```mermaid
graph TB
    Application["Código de la Aplicación<br/>Servicios & Vistas"]

    SpringBoot["Spring Boot<br/>Configuración"]
    SpringCore["Spring Core<br/>Contenedor IoC"]
    SpringData["Spring Data JPA<br/>Fábrica de Repositorios"]
    VaadinSpring["Integración Vaadin-Spring<br/>Proveedor de Vistas"]

    Hibernate["Hibernate ORM<br/>Proveedor de EntityManager"]
    VaadinFramework["Framework Vaadin<br/>Servlet UI"]

    JDBC["Controlador JDBC"]
    ServletContainer["Tomcat Embebido<br/>Contenedor Servlet"]

    Application --> SpringCore
    Application --> VaadinSpring

    SpringBoot --> SpringCore
    SpringBoot --> SpringData
    SpringBoot --> VaadinSpring
    SpringBoot --> ServletContainer

    SpringData --> Hibernate
    VaadinSpring --> VaadinFramework
    VaadinFramework --> ServletContainer

    Hibernate --> JDBC

    JDBC --> DB[("PostgreSQL")]
```

**Figura 6: Arquitectura de Integración de Frameworks**

Fuentes: [README.md:39-41]()

---

## Patrones y Principios de Diseño

### Separación de Responsabilidades

La arquitectura por capas aplica una separación estricta:

- **Presentación** (layouts, formularios, estilos) aislada en vistas Vaadin
- **Lógica de negocio** centralizada en la capa de servicios
- **Acceso a datos** abstraído en la capa de repositorios
- **Lógica de dominio** encapsulada en las clases de entidad

### Principio de Responsabilidad Única

Cada clase de servicio tiene una responsabilidad enfocada:

- `OrderService`: Ciclo de vida y consultas de pedidos únicamente
- `ProductService`: Operaciones del catálogo de productos únicamente
- `CartService`: Operaciones del carrito de compras únicamente
- `PaymentService`: Procesamiento de pagos únicamente

`AdminPanelView` [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:43-225]() demuestra composición sobre herencia delegando en componentes especializados en lugar de implementar toda la funcionalidad administrativa directamente.

### Principio Open/Closed

Los servicios están abiertos a extensión pero cerrados a modificación:

- `OrderService.filterOrders()` [src/main/java/com/foodie/application/service/OrderService.java:239-277]() acepta un `OrderFilterDto` que puede extenderse con nuevos criterios sin modificar el servicio
- Se pueden añadir métodos de consulta en repositorios sin cambiar métodos existentes

### Principio de Inversión de Dependencias

Los módulos de alto nivel dependen de abstracciones:

- Los servicios dependen de interfaces `JpaRepository<T, ID>`, no de implementaciones concretas
- Las vistas dependen de servicios, no de repositorios
- Spring gestiona las implementaciones concretas y el wiring

### Consistencia Transaccional

Las operaciones críticas usan `@Transactional` para asegurar propiedades ACID:

- `OrderService.addOrder()` crea pedido y pago de forma atómica
- `OrderService.updateOrder()` asegura la persistencia de cambios de estado
- El rollback se realiza automáticamente en excepciones

### Lazy Loading y Conversión a DTO

La aplicación gestiona los retos de lazy loading mediante inicialización eager dentro de transacciones seguida de conversión a DTOs:

- `OrderService.getAllOrdersAsDto()` [src/main/java/com/foodie/application/service/OrderService.java:491-506]() carga colecciones perezosas antes de convertir a DTOs
- Esto previene `LazyInitializationException` en la presentación
- Los DTOs son inmutables, evitando persistencia accidental de cambios desde la UI

### Composición de Componentes

Las vistas Vaadin componen componentes reutilizables:

- `AdminPanelView` usa un layout por pestañas con componentes de gestión cargados dinámicamente [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:166-224]()
- `contentContainer` se limpia y repuebla al cambiar de pestaña
- Cada componente de pestaña se instancia con los servicios requeridos mediante inyección por constructor

Fuentes: [src/main/java/com/foodie/application/ui/views/AdminPanelView.java:43-225](), [src/main/java/com/foodie/application/service/OrderService.java:239-277](), [src/main/java/com/foodie/application/service/OrderService.java:491-506]()

---

## Arquitectura de Despliegue

```mermaid
graph TB
    Cliente["Navegador Web<br/>HTML5 + JavaScript"]

    subgraph "Servidor de Aplicaciones"
        Tomcat["Tomcat Embebido<br/>Contenedor Servlet"]
        VaadinServlet["Servlet Vaadin<br/>Manejador WebSocket"]
        SpringContext["Contexto de Aplicación Spring<br/>Gestión de Beans"]
        ConnectionPool["HikariCP<br/>Pool de Conexiones"]
    end

    Database[("Base de Datos PostgreSQL<br/>Servidor de BD")]

    Cliente <-->|"HTTP/WebSocket"| Tomcat
    Tomcat --> VaadinServlet
    VaadinServlet --> SpringContext
    SpringContext --> ConnectionPool
    ConnectionPool --> Database
```

**Figura 7: Arquitectura de Despliegue en Tiempo de Ejecución**

La aplicación se ejecuta como una aplicación Spring Boot autocontenida con Tomcat embebido. Esto elimina la necesidad de desplegar en un servidor de aplicaciones externo:

- **Empaquetado**: JAR ejecutable que contiene todas las dependencias
- **Arranque**: `mvn spring-boot:run` o `java -jar foodie.jar`
- **Configuración**: `application.properties` para conexión a BD, puerto del servidor, ajustes JPA
- **Recursos estáticos**: Recursos cliente de Vaadin servidos por Tomcat embebido

Fuentes: [README.md:38-41]()