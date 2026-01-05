# Servicios de Apoyo

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/dto/ProductDto.java](src/main/java/com/foodie/application/dto/ProductDto.java)
* [src/main/java/com/foodie/application/repository/IngredientRepository.java](src/main/java/com/foodie/application/repository/IngredientRepository.java)
* [src/main/java/com/foodie/application/service/IngredientService.java](src/main/java/com/foodie/application/service/IngredientService.java)
* [src/main/java/com/foodie/application/service/ProductService.java](src/main/java/com/foodie/application/service/ProductService.java)
* [src/main/java/com/foodie/application/ui/MainLayout.java](src/main/java/com/foodie/application/ui/MainLayout.java)
* [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java](src/main/java/com/foodie/application/ui/components/CashClosingComponent.java)

</details>

## Propósito y Alcance

Este documento describe los servicios de apoyo en la capa de servicios de la aplicación Foodie. Estos servicios proporcionan funcionalidades especializadas que complementan los servicios de negocio principales documentados en [[Servicio de Pedidos|8_Order_Service]], [[Servicio de Productos|9_Product_Service]], [[Servicio de Carrito|10_Cart_Service]] y [[Servicios de Menú|11_Menu_Service]].

Los servicios de apoyo gestionan:

* Gestión de datos de ingredientes y alérgenos (`IngredientService`, `AllergenService`)
* Autenticación de usuarios y gestión de perfiles (`UserService`)
* Procesamiento de pagos (`PaymentService`)
* Operaciones de caja (`CashClosingService`)
* Información del establecimiento comercial (`EstablishmentService`)

Estos servicios siguen los mismos patrones arquitectónicos que los servicios principales: componentes gestionados por Spring con la anotación `@Service`, métodos transaccionales y acceso a datos basado en repositorios.

---

## Visión General de Servicios de Apoyo

```mermaid
graph TB
    subgraph "Servicios Principales (ver otras secciones)"
        OrderService["OrderService<br/>(4.1)"]
        ProductService["ProductService<br/>(4.2)"]
        CartService["CartService<br/>(4.3)"]
        MenuService["MenuService<br/>(4.4)"]
    end

    subgraph "Servicios de Apoyo"
        IngredientService["IngredientService"]
        AllergenService["AllergenService"]
        UserService["UserService"]
        PaymentService["PaymentService"]
        CashClosingService["CashClosingService"]
        EstablishmentService["EstablishmentService"]
    end

    subgraph "Repositorios"
        IngredientRepository[("IngredientRepository")]
        AllergenRepository[("AllergenRepository")]
        UserRepository[("UserRepository")]
        PaymentRepository[("PaymentRepository")]
        CashClosingRepository[("CashClosingRepository")]
        EstablishmentRepository[("EstablishmentRepository")]
    end

    ProductService -->|"usa"| IngredientService
    ProductService -->|"usa"| AllergenService

    OrderService -->|"usa"| UserService
    OrderService -->|"usa"| PaymentService

    IngredientService --> IngredientRepository
    AllergenService --> AllergenRepository
    UserService --> UserRepository
    PaymentService --> PaymentRepository
    CashClosingService --> CashClosingRepository
    EstablishmentService --> EstablishmentRepository

    MainLayout["MainLayout"]
    CheckoutView["CheckoutView"]
    CashClosingComponent["CashClosingComponent"]

    MainLayout -->|"getCurrentUser()"| UserService
    CheckoutView -->|"getCurrentUser()"| UserService
    CashClosingComponent -->|"openCash()<br/>closeCash()"| CashClosingService

```

**Fuentes:** [src/main/java/com/foodie/application/service/IngredientService.java:1-60](), [src/main/java/com/foodie/application/service/ProductService.java:1-354](), [src/main/java/com/foodie/application/ui/MainLayout.java:1-141](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:1-595]()

---

## Matriz de Responsabilidad del Servicio

| Servicio | Responsabilidad Principal | Datos Gestionados | Dependencias Clave |
| --- | --- | --- | --- |
| `IngredientService` | Gestión del catálogo de ingredientes | Entidades `Ingredient` | `IngredientRepository` |
| `AllergenService` | Datos de referencia de alérgenos | Entidades `Allergen` | `AllergenRepository` |
| `UserService` | Autenticación de usuario y perfiles | Entidades `User` | `UserRepository`, Spring Security |
| `PaymentService` | Procesamiento de pagos | Entidades `Payment` | `PaymentRepository` |
| `CashClosingService` | Conciliación diaria de efectivo | Entidades `CashClosing` | `CashClosingRepository`, `OrderService` |
| `EstablishmentService` | Información del negocio | Entidades `Establishment` | `EstablishmentRepository` |

---

## IngredientService

### Propósito

`IngredientService` gestiona el catálogo de ingredientes utilizado para la composición de productos. Los ingredientes se muestran a los clientes para transparencia y toma de decisiones dietéticas.

### Métodos Clave

#### getAllIngredients()

Devuelve todos los ingredientes disponibles en el sistema.

**Declaración:** [src/main/java/com/foodie/application/service/IngredientService.java:22-24]()

```
public List<Ingredient> getAllIngredients()

```

#### findOrCreateByNames(Set<String>)

Método central para la gestión de ingredientes. Implementa el patrón "buscar o crear" (find-or-create) para evitar ingredientes duplicados cuando los productos se crean o actualizan con listas de ingredientes.

**Declaración:** [src/main/java/com/foodie/application/service/IngredientService.java:34-43]()

**Lógica:**

1. Consultar repositorio por ingredientes existentes por nombre.
2. Para ingredientes faltantes, crear nuevas entidades `Ingredient`.
3. Guardar nuevos ingredientes transaccionalmente.
4. Devolver conjunto unificado de todos los ingredientes.

**Uso en ProductService:** [src/main/java/com/foodie/application/service/ProductService.java:216-217]()

```
Set<Ingredient> ingredients = ingredientService.findOrCreateByNames(ingredientNames);
product.setIngredients(ingredients);

```

#### createIngredient(String)

Crea una entidad de ingrediente individual.

**Declaración:** [src/main/java/com/foodie/application/service/IngredientService.java:26-32]()

#### updateIngredientName(Integer, String)

Actualiza el nombre de un ingrediente. Lanza `EntityNotFoundException` si el ingrediente no existe.

**Declaración:** [src/main/java/com/foodie/application/service/IngredientService.java:45-50]()

#### deleteIngredient(Integer)

Elimina un ingrediente por ID. Valida la existencia antes de la eliminación.

**Declaración:** [src/main/java/com/foodie/application/service/IngredientService.java:52-58]()

### Integración con Repositorio

```mermaid
graph LR
    IngredientService -->|"findAll()"| IngredientRepository
    IngredientService -->|"findByName()"| IngredientRepository
    IngredientService -->|"findByNameIn()"| IngredientRepository
    IngredientService -->|"save()"| IngredientRepository
    IngredientService -->|"deleteById()"| IngredientRepository

    IngredientRepository -->|"gestiona"| Ingredient["Entidad Ingredient"]

```

**Métodos de Repositorio:** [src/main/java/com/foodie/application/repository/IngredientRepository.java:9-12]()

| Método de Repositorio | Propósito |
| --- | --- |
| `findByName(String)` | Búsqueda de ingrediente único |
| `findByNameIn(Set<String>)` | Búsqueda de ingredientes por lote |

**Fuentes:** [src/main/java/com/foodie/application/service/IngredientService.java:1-60](), [src/main/java/com/foodie/application/repository/IngredientRepository.java:1-13]()

---

## AllergenService

### Propósito

`AllergenService` gestiona los datos de referencia de alérgenos. Los alérgenos son críticos para la seguridad del cliente y el cumplimiento normativo, mostrándose prominentemente en los detalles del producto.

### Métodos Clave

El servicio sigue patrones similares a `IngredientService`:

* `getAllAllergens()` - Devuelve catálogo completo de alérgenos.
* `createAllergen(String)` - Crea nueva entidad de alérgeno.
* `findOrCreateByNames(Set<String>)` - Patrón buscar-o-crear para operaciones por lote.
* `updateAllergenName(Integer, String)` - Actualiza nombre del alérgeno.
* `deleteAllergen(Integer)` - Elimina alérgeno del sistema.

### Integración con ProductService

```mermaid
graph TB
    ProductService -->|"1. Crear producto<br/>con nombres alérgenos"| createProductWithAllergenNames["createProductWithAllergenNames()"]

    createProductWithAllergenNames -->|"2. Resolver nombres<br/>a entidades"| AllergenService

    AllergenService -->|"3. findByNameIn()"| AllergenRepository

    AllergenRepository -->|"4. Retornar Set<Allergen>"| AllergenService

    AllergenService -->|"5. Retornar alérgenos"| createProductWithAllergenNames

    createProductWithAllergenNames -->|"6. Establecer alérgenos producto"| Product

    Product -->|"7. Guardar"| ProductRepository

```

**Uso en ProductService:** [src/main/java/com/foodie/application/service/ProductService.java:184-189]()

**Métodos de Asociación de Alérgenos:**

* [src/main/java/com/foodie/application/service/ProductService.java:138-144]() - `addProductAllergens()`
* [src/main/java/com/foodie/application/service/ProductService.java:147-153]() - `removeProductAllergens()`

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:1-354]()

---

## UserService

### Propósito

`UserService` gestiona la autenticación, autorización y datos de perfil del usuario. Se integra con Spring Security para el contexto de autenticación.

### Métodos Clave

#### getCurrentUser()

Recupera el usuario actualmente autenticado del contexto de Spring Security. Devuelve `null` si no hay usuario autenticado.

**Uso en MainLayout:** [src/main/java/com/foodie/application/ui/MainLayout.java:76-77]()

```java
var currentUser = userService.getCurrentUser();
if (currentUser != null) {
    // Usuario logueado - mostrar avatar con menú desplegable

```

#### Operaciones de Perfil de Usuario

* `updateUserProfile()` - Actualiza campos del perfil (nombre, teléfono, dirección, alergias).
* `updatePassword()` - Cambia la contraseña del usuario con validación.
* `deleteUser()` - Elimina la cuenta del usuario.

### Integración de Autenticación

```mermaid
graph TB
    UserView["Vista de Usuario<br/>(MainLayout, ProfileView)"] -->|"1. getCurrentUser()"| UserService

    UserService -->|"2. Obtener autenticación"| SecurityContext["Spring Security<br/>SecurityContextHolder"]

    SecurityContext -->|"3. Retornar principal"| UserService

    UserService -->|"4. Cargar detalles usuario"| UserRepository

    UserRepository -->|"5. Retornar entidad User"| UserService

    UserService -->|"6. Retornar usuario actual"| UserView

    UserView -->|"Si autenticado"| ShowUserMenu["Mostrar menú usuario<br/>avatar, enlace perfil"]
    UserView -->|"Si no autenticado"| ShowLoginButton["Mostrar botón login"]

```

**Menú de Usuario en MainLayout:** [src/main/java/com/foodie/application/ui/MainLayout.java:78-116]()

El contexto del usuario autenticado determina:

* Visualización del avatar con nombre de usuario [src/main/java/com/foodie/application/ui/MainLayout.java:79-81]()
* Menú de navegación del perfil [src/main/java/com/foodie/application/ui/MainLayout.java:87-90]()
* Acceso a Mis Pedidos [src/main/java/com/foodie/application/ui/MainLayout.java:92-94]()
* Acceso al panel de administración (basado en rol) [src/main/java/com/foodie/application/ui/MainLayout.java:97-101]()
* Funcionalidad de cierre de sesión [src/main/java/com/foodie/application/ui/MainLayout.java:107-114]()

**Fuentes:** [src/main/java/com/foodie/application/ui/MainLayout.java:1-141]()

---

## PaymentService

### Propósito

`PaymentService` maneja la creación y procesamiento de entidades de pago. Se integra con el flujo de pedidos para registrar transacciones de pago.

### Métodos Clave

#### createPayment(PaymentMethod, Double)

Crea una entidad `Payment` con el método y monto especificados. Establece el estado inicial a `PENDING`.

**Métodos de Pago Soportados:**

* `CASH` - Pagos en efectivo
* `CARD` - Pagos con tarjeta/crédito
* `TRANSFER` - Transferencia bancaria
* `BIZUM` - Sistema de pago móvil

#### processPayment(Payment)

Actualiza el estado del pago después del procesamiento. Transiciona de `PENDING` a `COMPLETED` o `FAILED` basado en el resultado del procesamiento.

### Relación Pago-Pedido

```mermaid
graph TB
    CheckoutView["CheckoutView"] -->|"1. Enviar pedido con<br/>método de pago"| OrderService

    OrderService -->|"2. createPayment(metodo, total)"| PaymentService

    PaymentService -->|"3. Crear entidad Payment<br/>status=PENDING"| Payment["Payment"]

    PaymentService -->|"4. Guardar pago"| PaymentRepository

    PaymentRepository -->|"5. Retornar Payment guardado"| PaymentService

    PaymentService -->|"6. Retornar pago"| OrderService

    OrderService -->|"7. Crear Order<br/>con referencia pago"| Order["Order"]

    Order -->|"8. payment_id FK"| Payment

```

**Relación de Dominio:** Cada `Order` tiene exactamente un `Payment`. El estado del pago se rastrea independientemente del estado del pedido, permitiendo reintentar pagos fallidos sin recrear el pedido.

**Fuentes:** Diagramas de arquitectura

---

## CashClosingService

### Propósito

`CashClosingService` implementa la conciliación de caja al final del día. Rastrea saldos iniciales, ventas esperadas por método de pago y montos reales contados, calculando discrepancias.

### Flujo Principal

```mermaid
stateDiagram-v2
    [*] --> SinCajaAbierta: Inicio del día
    SinCajaAbierta --> CajaAbierta: openCash(saldoInicial)
    CajaAbierta --> CajaAbierta: Pedidos procesados<br/>getTodaysSales()
    CajaAbierta --> CajaCerrada: closeCash(montosReales, notas)
    CajaCerrada --> SinCajaAbierta: Siguiente día
    CajaCerrada --> [*]

```

### Métodos Clave

#### openCash(Map<String, Double>)

Abre la caja registradora para el día. Almacena el saldo inicial para cada método de pago.

**Llamado desde:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:332]()

**Diálogo de Apertura:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:284-351]()

* Recolecta saldo inicial por método de pago.
* Por defecto es 0.0 para cada método.
* Crea entidad `CashClosing` con `isClosed = false`.

#### getTodaysSalesByPaymentMethod()

Agrega pedidos completados para el día actual, agrupados por método de pago. Devuelve mapa de `PaymentMethod → Monto Total`.

**Uso:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:178]()

```java
Map<String, Double> todaysSales = cashClosingService.getTodaysSalesByPaymentMethod();

```

#### closeCash(Map<String, Double>, String)

Cierra la caja registradora, registrando montos reales contados y calculando discrepancias.

**Llamado desde:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:433]()

**Lógica de Cálculo:**

```
Para cada método de pago:
  esperado = saldo_inicial + ventas_hoy
  diferencia = monto_real - esperado

```

**Diálogo de Cierre:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:353-453]()

* Muestra ventas esperadas por método.
* Recolecta montos reales contados.
* Acepta notas opcionales.
* Calcula y almacena diferencias.
* Establece `isClosed = true`.

#### getTodaysCashClosing()

Devuelve la entidad `CashClosing` del día actual, o `null` si no se ha abierto aún.

### Estructura de Entidad CashClosing

```mermaid
erDiagram
    CashClosing {
        Integer id PK
        LocalDate date
        Boolean isClosed
        jsonb openingBalance
        jsonb expectedAmount
        jsonb realAmount
        jsonb difference
        String notes
    }

    CashClosing ||--o{ PaymentMethodData : "contiene"

    PaymentMethodData {
        String method
        Double openingAmount
        Double expectedAmount
        Double realAmount
        Double difference
    }

```

**Estructura JSON:** Cada campo JSONB almacena `Map<String, Double>` mapeando nombres de métodos de pago a montos.

### Integración UI de Cierre de Caja

**Estructura de CashClosingComponent:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:34-593]()

| Sección del Componente | Propósito | Líneas |
| --- | --- | --- |
| Layout de Acciones | Botones Abrir/Cerrar | [266-282]() |
| Layout de Ventas | Grilla de ventas del día actual | [175-264]() |
| Grilla Histórica | Registros de cierres pasados | [102-162]() |

**Visualización de Cierres Históricos:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:102-162]()

* La grilla muestra una fila por fecha.
* Columnas para cada método de pago mostrando diferencias.
* Código de colores: verde para excedente, rojo para faltante.
* Ordenado por fecha descendente.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:1-595]()

---

## EstablishmentService

### Propósito

`EstablishmentService` gestiona la información del establecimiento comercial mostrada en la página de inicio y pie de página. Almacena nombre del restaurante, dirección, información de contacto y horarios de atención.

### Métodos Clave

#### getEstablishment()

Devuelve la única entidad `Establishment` representando el negocio. Esto es típicamente un patrón singleton donde solo existe un registro de establecimiento.

**Uso en MainView:** La página de inicio muestra info del establecimiento incluyendo:

* Nombre del negocio y logo.
* Dirección física.
* Número de teléfono.
* Horarios de operación.
* Platos especiales.

### Entidad Establishment

```mermaid
graph TB
    MainView["MainView<br/>Página de Inicio"] -->|"getEstablishment()"| EstablishmentService

    EstablishmentService -->|"findFirst()"| EstablishmentRepository

    EstablishmentRepository -->|"Retornar Establishment"| EstablishmentService

    EstablishmentService -->|"Retornar establecimiento"| MainView

    MainView -->|"Mostrar en sección hero"| HeroSection["Sección Hero<br/>• Nombre<br/>• Eslogan<br/>• Botones CTA"]

    MainView -->|"Mostrar en pie de página"| Footer["Pie de Página<br/>• Dirección<br/>• Teléfono<br/>• Horarios"]

```

**Propiedades de Establishment:**

* `name` - Nombre del negocio
* `address` - Ubicación física
* `phoneNumber` - Número de contacto
* `email` - Email de contacto
* `description` - Descripción del negocio
* `logoUrl` - URL de imagen del logo
* `openingHours` - Horario de operación

**Fuentes:** Diagramas de arquitectura

---

## Patrones de Integración de Servicios

### Patrón Buscar-o-Crear (Find-or-Create)

Tanto `IngredientService` como `AllergenService` implementan el patrón buscar-o-crear para manejar datos de referencia eficientemente:

```mermaid
graph TB
    ClientCode["Código Cliente<br/>(ProductService)"] -->|"findOrCreateByNames(['sal', 'pimienta'])"| Service["IngredientService o<br/>AllergenService"]

    Service -->|"Para cada nombre"| CheckExists["findByName(name)"]

    CheckExists -->|"Si existe"| ReturnExisting["Añadir a conjunto resultado"]
    CheckExists -->|"Si no existe"| CreateNew["Crear nueva entidad<br/>save()"]

    CreateNew --> ReturnExisting

    ReturnExisting -->|"Todos nombres procesados"| ReturnSet["Retornar Set<Entity>"]

    ReturnSet --> ClientCode

```

**Implementación:** [src/main/java/com/foodie/application/service/IngredientService.java:35-43]()

**Beneficios:**

* Previene datos de referencia duplicados.
* Elimina la necesidad de pre-población.
* Simplifica el flujo de trabajo de creación de productos.
* Asegura integridad referencial.

### Límites Transaccionales

Todos los métodos modificadores de datos en servicios de apoyo usan la anotación `@Transactional` para garantías ACID:

| Servicio | Alcance de Transacción | Condiciones de Rollback |
| --- | --- | --- |
| `IngredientService` | Por método | `EntityNotFoundException` |
| `AllergenService` | Por método | `EntityNotFoundException` |
| `UserService` | Por método | Fallos de validación, `EntityNotFoundException` |
| `PaymentService` | Coordina con OrderService | Fallos de procesamiento de pago |
| `CashClosingService` | Por método | Violaciones de regla de negocio (e.g., caja ya cerrada) |

**Ejemplo:** [src/main/java/com/foodie/application/service/IngredientService.java:26]()

```java
@Transactional
public Ingredient createIngredient(String ingredientName) {
    // Límite de transacción
}

```

### Composición de Servicios

Los servicios de apoyo son frecuentemente compuestos por servicios de nivel superior:

```mermaid
graph TB
    ProductService["ProductService<br/>(Nivel superior)"]

    ProductService -->|"Resolución ingredientes"| IngredientService
    ProductService -->|"Resolución alérgenos"| AllergenService

    OrderService["OrderService<br/>(Nivel superior)"]

    OrderService -->|"Validación usuario"| UserService
    OrderService -->|"Creación pago"| PaymentService

    CashClosingService["CashClosingService<br/>(Específico del dominio)"]

    CashClosingService -->|"Agregación ventas"| OrderService

    IngredientService -->|"Acceso a datos"| IngredientRepository[("IngredientRepository")]
    AllergenService -->|"Acceso a datos"| AllergenRepository[("AllergenRepository")]
    UserService -->|"Acceso a datos"| UserRepository[("UserRepository")]
    PaymentService -->|"Acceso a datos"| PaymentRepository[("PaymentRepository")]

```

**Dependencias de ProductService:** [src/main/java/com/foodie/application/service/ProductService.java:20-30]()

* Inyecta `IngredientService` para operaciones de ingredientes.
* Inyecta `AllergenRepository` directamente para consultas de alérgenos.
* Delega creación/búsqueda de ingredientes a `IngredientService`.

**Fuentes:** [src/main/java/com/foodie/application/service/ProductService.java:1-354](), [src/main/java/com/foodie/application/service/IngredientService.java:1-60]()

---

## Resumen

Los servicios de apoyo proporcionan funcionalidad especializada y enfocada de la cual dependen los servicios de negocio principales:

| Servicio | Responsabilidad Clave | Consumidores Principales |
| --- | --- | --- |
| `IngredientService` | Catálogo ingredientes, buscar-o-crear | `ProductService` |
| `AllergenService` | Datos referencia alérgenos | `ProductService` |
| `UserService` | Contexto autenticación, perfiles | Todas vistas UI, `OrderService` |
| `PaymentService` | Gestión entidad pago | `OrderService` |
| `CashClosingService` | Conciliación diaria efectivo | `CashClosingComponent` (Admin UI) |
| `EstablishmentService` | Información del negocio | `MainView`, componentes pie de página |

Estos servicios siguen patrones arquitectónicos consistentes:

* Componentes Spring `@Service` con inyección por constructor.
* Métodos `@Transactional` para modificaciones de datos.
* Acceso a datos basado en repositorios.
* Transformaciones Entidad-a-DTO donde sea necesario.
* Manejo de excepciones con `EntityNotFoundException`.

**Fuentes:** [src/main/java/com/foodie/application/service/IngredientService.java:1-60](), [src/main/java/com/foodie/application/service/ProductService.java:1-354](), [src/main/java/com/foodie/application/ui/MainLayout.java:1-141](), [src/main/java/com/foodie/application/ui/components/CashClosingComponent.java:1-595]()