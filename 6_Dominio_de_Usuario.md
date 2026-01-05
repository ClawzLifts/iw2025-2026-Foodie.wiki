# Dominio de Usuario

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/domain/Order.java](https://www.google.com/search?q=src/main/java/com/foodie/application/domain/Order.java)
* [src/main/java/com/foodie/application/domain/OrderStatus.java](https://www.google.com/search?q=src/main/java/com/foodie/application/domain/OrderStatus.java)
* [src/main/java/com/foodie/application/domain/ProductList.java](https://www.google.com/search?q=src/main/java/com/foodie/application/domain/ProductList.java)
* [src/main/java/com/foodie/application/domain/User.java](https://www.google.com/search?q=src/main/java/com/foodie/application/domain/User.java)
* [src/main/java/com/foodie/application/dto/OrderDto.java](https://www.google.com/search?q=src/main/java/com/foodie/application/dto/OrderDto.java)

</details>

## Propósito y Alcance

Este documento describe el modelo de dominio de Usuario, que representa a los usuarios autenticados en la aplicación Foodie. Cubre la estructura de la entidad `User`, el control de acceso basado en roles a través de la relación `Role`, mecanismos de autenticación, gestión de perfiles y la relación usuario-pedido. Para información sobre las entidades de pedido y su ciclo de vida, ver [Dominio de Pedidos](https://www.google.com/search?q=%233.1). Para información sobre la capa de servicio que gestiona las operaciones de usuario, ver [Servicios de Soporte](https://www.google.com/search?q=%234.5).

---

## Visión General de la Entidad Usuario

La entidad `User` [src/main/java/com/foodie/application/domain/User.java:25-56](https://www.google.com/search?q=) sirve como la entidad central de autenticación y gestión de perfiles en la aplicación. Implementa tanto cuentas de clientes como de usuarios administrativos a través de control de acceso basado en roles.

### Diagrama de Estructura de la Entidad

```mermaid
erDiagram
    User ||--|| Role : "tiene"
    User ||--o{ Order : "realiza"
    
    User {
        Integer id PK "Generado autom."
        String username UK "Identificador único"
        String password "Credencial hasheada"
        String email UK "Email único"
        String fullName "Nombre para mostrar"
        Long phoneNumber "Número de contacto"
        String address "Dirección de entrega"
        String profilePictureUrl "URL del avatar"
        Set_String allergies "Alergias del usuario"
        Integer role_id FK "Rol requerido"
    }
    
    Role {
        Integer id PK
        String name "ADMIN o CUSTOMER"
    }
    
    Order {
        Integer id PK
        Integer user_id FK
        LocalDate date
        OrderStatus status
    }

```

**Fuentes:** [src/main/java/com/foodie/application/domain/User.java:31-56](https://www.google.com/search?q=), [src/main/java/com/foodie/application/domain/Order.java:26-28](https://www.google.com/search?q=)

---

## Campos de Identidad Principal

La entidad `User` define tres campos de identidad principales que imponen unicidad a nivel de base de datos:

| Campo | Tipo | Restricciones | Propósito |
| --- | --- | --- | --- |
| `id` | `Integer` | Clave primaria, autogenerada, no nula, única | Identificador de base de datos |
| `username` | `String` | Único | Identificador de inicio de sesión |
| `email` | `String` | Único | Contacto e inicio de sesión alternativo |

### Configuración de Clave Primaria

El campo `id` [src/main/java/com/foodie/application/domain/User.java:33-36](https://www.google.com/search?q=) usa `GenerationType.IDENTITY`, delegando el comportamiento de auto-incremento a la base de datos PostgreSQL:

```java
@Id
@Column(unique = true, nullable = false)
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Integer id;

```

### Unicidad de Usuario y Correo

Tanto `username` [src/main/java/com/foodie/application/domain/User.java:38-39](https://www.google.com/search?q=) como `email` [src/main/java/com/foodie/application/domain/User.java:41-42](https://www.google.com/search?q=) están marcados con `@Column(unique = true)`, creando restricciones de unicidad a nivel de base de datos que previenen cuentas duplicadas.

**Fuentes:** [src/main/java/com/foodie/application/domain/User.java:33-42](https://www.google.com/search?q=)

---

## Campos de Autenticación

### Almacenamiento de Contraseña

El campo `password` [src/main/java/com/foodie/application/domain/User.java:40](https://www.google.com/search?q=) almacena la credencial del usuario procesada con hash. La aplicación utiliza Spring Security para el hashing de contraseñas, asegurando que nunca se almacenen en texto plano. El mecanismo de hashing se configura a nivel de la capa de servicio.

### Mecanismo de Inicio de Sesión

Los usuarios pueden autenticarse usando su `username` o `email` como identificador de inicio de sesión, con la `password` proporcionando la credencial. El flujo de autenticación es manejado por la integración de Spring Security, que valida las credenciales contra la contraseña hasheada almacenada.

**Fuentes:** [src/main/java/com/foodie/application/domain/User.java:38-42](https://www.google.com/search?q=)

---

## Campos de Información del Perfil

La entidad `User` incluye datos de perfil completos para personalización y gestión de pedidos:

### Detalles Personales

| Campo | Tipo | Nullable | Propósito |
| --- | --- | --- | --- |
| `fullName` | `String` | Sí | Nombre para mostrar en UI y facturas |
| `phoneNumber` | `Long` | Sí | Contacto para coordinación de entrega |
| `address` | `String` | Sí | Dirección de entrega predeterminada |
| `profilePictureUrl` | `String` | Sí | URL del avatar para visualización en UI |

Estos campos [src/main/java/com/foodie/application/domain/User.java:43-46](https://www.google.com/search?q=) son todos opcionales, permitiendo a los usuarios crear cuentas con información mínima y completar sus perfiles más tarde.

### Gestión de Alergias

El campo `allergies` [src/main/java/com/foodie/application/domain/User.java:47](https://www.google.com/search?q=) es un `Set<String>` que almacena alergias declaradas por el usuario. Esta colección:

* Habilita el filtrado de alérgenos en la experiencia de navegación del menú.
* Proporciona advertencias cuando los usuarios añaden productos que contienen sus alérgenos declarados al carrito.
* Se almacena como un tipo array de PostgreSQL.
* Usa la semántica de `Set` para prevenir entradas de alérgenos duplicadas.

**Fuentes:** [src/main/java/com/foodie/application/domain/User.java:43-47](https://www.google.com/search?q=)

---

## Control de Acceso Basado en Roles (RBAC)

### Relación de Roles

La entidad `User` tiene una relación requerida muchos-a-uno con la entidad `Role` [src/main/java/com/foodie/application/domain/User.java:49-51](https://www.google.com/search?q=):

```java
@ManyToOne
@JoinColumn(name = "role_id", nullable = false)
private Role role;

```

La restricción `nullable = false` impone que cada usuario debe tener un rol asignado. Esta relación se persiste vía una clave foránea `role_id` en la tabla `users`.

### Tipos de Roles

La aplicación implementa dos tipos de roles principales:

1. **CUSTOMER** - Usuarios estándar que pueden navegar productos, realizar pedidos y gestionar sus perfiles.
2. **ADMIN** - Usuarios administrativos que tienen acceso al panel de administración para gestión de pedidos, configuración del catálogo de productos y analíticas de negocio.

### Implicaciones del Control de Acceso

El campo `role` determina:

* A qué vistas de la UI puede acceder el usuario (vistas públicas vs. panel de admin).
* Qué operaciones de la capa de servicio puede realizar el usuario.
* Si el usuario aparece en interfaces de gestión de usuarios.
* Autorización de endpoints de API a través de verificaciones de roles de Spring Security.

**Fuentes:** [src/main/java/com/foodie/application/domain/User.java:49-51](https://www.google.com/search?q=)

---

## Relación Usuario-Pedido

### Asociación Bidireccional

La entidad `User` mantiene una relación uno-a-muchos con las entidades `Order` [src/main/java/com/foodie/application/domain/User.java:53-55](https://www.google.com/search?q=):

```java
@JsonIgnore
@OneToMany
private List<Order> orders;

```

### Características de la Relación

| Aspecto | Configuración | Propósito |
| --- | --- | --- |
| Cardinalidad | Uno-a-muchos | Un usuario puede realizar múltiples pedidos |
| Serialización JSON | `@JsonIgnore` | Previene referencias circulares en respuestas API |
| Estrategia de Fetch | Predeterminada (LAZY) | Pedidos cargados bajo demanda para optimizar rendimiento |
| Cascada | Ninguna | Los pedidos persisten independientemente de la eliminación del usuario |

### Relación Inversa

Desde el lado de `Order` [src/main/java/com/foodie/application/domain/Order.java:26-28](https://www.google.com/search?q=), la relación es obligatoria:

```java
@ManyToOne(optional = false)
@JoinColumn(name="user_id")
private User user;

```

La restricción `optional = false` asegura que cada pedido debe estar asociado con un usuario, manteniendo la integridad referencial para la atribución de pedidos.

### Atribución de Pedido en DTOs

Cuando los pedidos son transformados a `OrderDto` para presentación [src/main/java/com/foodie/application/dto/OrderDto.java:38-51](https://www.google.com/search?q=), la relación de usuario es representada por el campo `username`:

```java
.username(order.getUser().getUsername())

```

Esta desnormalización simplifica la renderización de la UI proporcionando acceso inmediato al identificador del usuario sin requerir consultas adicionales.

**Fuentes:** [src/main/java/com/foodie/application/domain/User.java:53-55](https://www.google.com/search?q=), [src/main/java/com/foodie/application/domain/Order.java:26-28](https://www.google.com/search?q=), [src/main/java/com/foodie/application/dto/OrderDto.java:40-41](https://www.google.com/search?q=)

---

## Mapeo de Base de Datos

### Configuración de Tabla

La entidad mapea a la tabla `users` [src/main/java/com/foodie/application/domain/User.java:30](https://www.google.com/search?q=):

```java
@Table(name = "users")

```

El nombre de tabla en plural sigue las convenciones de nombrado de PostgreSQL y evita conflictos con palabras reservadas de SQL.

### Anotaciones JPA

La entidad usa anotaciones JPA estándar:

```java
@Entity
@Table(name = "users")

```

Combinado con las anotaciones de datos de Lombok [src/main/java/com/foodie/application/domain/User.java:26-29](https://www.google.com/search?q=):

```java
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Data

```

Estas anotaciones proporcionan:

* `@Builder` - API fluida para construcción de objetos.
* `@NoArgsConstructor` - Requerido por JPA para instanciación de entidades.
* `@AllArgsConstructor` - Constructor con todos los campos.
* `@Data` - Getters, setters, equals, hashCode y toString.

### Resumen de Restricciones

| Campo | Restricción de Base de Datos | Anotación JPA |
| --- | --- | --- |
| `id` | PRIMARY KEY, NOT NULL, AUTO_INCREMENT | `@Id`, `@GeneratedValue` |
| `username` | UNIQUE | `@Column(unique = true)` |
| `email` | UNIQUE | `@Column(unique = true)` |
| `role_id` | FOREIGN KEY, NOT NULL | `@JoinColumn(nullable = false)` |

**Fuentes:** [src/main/java/com/foodie/application/domain/User.java:25-56](https://www.google.com/search?q=)

---

## Diagrama de Relaciones del Dominio de Usuario

```mermaid
graph TB
    subgraph "Dominio de Usuario"
        User["Entidad User<br/>@Entity @Table(users)"]
        UserFields["Campos Principales<br/>• id (PK)<br/>• username (UK)<br/>• email (UK)<br/>• password<br/>• fullName<br/>• phoneNumber<br/>• address<br/>• profilePictureUrl<br/>• allergies (Set)"]
    end
    
    subgraph "Entidades Relacionadas"
        Role["Entidad Role<br/>@ManyToOne(required)"]
        Order["Entidad Order<br/>@OneToMany"]
    end
    
    subgraph "Repositorios"
        UserRepository["UserRepository<br/>Spring Data JPA"]
    end
    
    subgraph "Servicios"
        UserService["UserService<br/>• getCurrentUser()<br/>• updateUserProfile()<br/>• deleteUser()"]
    end
    
    subgraph "Transferencia de Datos"
        OrderDto["OrderDto<br/>• campo username<br/>• fromOrder()"]
    end
    
    User --> UserFields
    User -->|"role_id FK<br/>nullable=false"| Role
    User -->|"@OneToMany<br/>@JsonIgnore"| Order
    
    UserRepository -->|"gestiona"| User
    UserService -->|"usa"| UserRepository
    UserService -->|"opera sobre"| User
    
    Order -->|"user_id FK<br/>optional=false"| User
    OrderDto -->|"extrae username de"| User
    
    style User fill:#e8f5e9
    style Role fill:#fff3e0
    style Order fill:#e1f5ff

```

**Fuentes:** [src/main/java/com/foodie/application/domain/User.java:25-56](https://www.google.com/search?q=), [src/main/java/com/foodie/application/domain/Order.java:26-28](https://www.google.com/search?q=), [src/main/java/com/foodie/application/dto/OrderDto.java:25-51](https://www.google.com/search?q=)

---

## Objetos de Transferencia de Datos Relacionados

### Campo Username en OrderDto

La clase `OrderDto` [src/main/java/com/foodie/application/dto/OrderDto.java:20-51](https://www.google.com/search?q=) incluye un campo `username` que desnormaliza la información del usuario para propósitos de visualización:

```java
private String username;

```

Este campo se puebla durante la transformación `fromOrder()` extrayendo el nombre de usuario de la entidad `User` asociada, evitando la necesidad de atravesar relaciones de carga diferida en la capa de presentación.

### DTOs de Perfil de Usuario

Aunque no se muestran en los archivos proporcionados, la capa de servicio utiliza DTOs para transferir información de perfil de usuario entre capas, protegiendo campos sensibles como `password` de ser expuestos en respuestas de API.

**Fuentes:** [src/main/java/com/foodie/application/dto/OrderDto.java:20-51](https://www.google.com/search?q=)

---

## Patrones de Diseño Clave

### Patrones de Diseño de Entidad

| Patrón | Implementación | Beneficio |
| --- | --- | --- |
| **Rol Requerido** | `@ManyToOne(nullable = false)` | Impone control de acceso a nivel de entidad |
| **Restricciones de Unicidad** | `@Column(unique = true)` en username/email | Previene cuentas duplicadas |
| **JSON Ignore** | `@JsonIgnore` en colección de pedidos | Rompe referencias circulares |
| **Lombok Builder** | Anotación `@Builder` | Simplifica la construcción de objetos |
| **Colección Set** | `Set<String>` para alergias | Previene entradas de alérgenos duplicadas |

### Patrones de Diseño de Relaciones

1. **Uno-a-Muchos Bidireccional** - La relación Usuario ↔ Pedido mantiene integridad referencial desde ambos lados.
2. **Clave Foránea Requerida** - Tanto `role_id` como `user_id` de los pedidos imponen asociaciones obligatorias.
3. **Carga Diferida (Lazy Loading)** - La colección de pedidos usa fetch LAZY por defecto para optimizar rendimiento de consulta.

**Fuentes:** [src/main/java/com/foodie/application/domain/User.java:25-56](https://www.google.com/search?q=), [src/main/java/com/foodie/application/domain/Order.java:26-28](https://www.google.com/search?q=)