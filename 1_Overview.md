# Descripción General

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página wiki:

- [README.md](README.md)
- [src/main/java/com/foodie/application/ui/views/AdminPanelView.java](src/main/java/com/foodie/application/ui/views/AdminPanelView.java)

</details>

Este documento proporciona una introducción de alto nivel a la aplicación Foodie, incluyendo su propósito de negocio, capacidades principales, fundamentos arquitectónicos y stack tecnológico. Para información detallada sobre subsistemas específicos, consulta [[Arquitectura del Sistema|2_Arquitectura_del_Sistema]], [[Modelo de Dominio|3_Modelo_de_Dominio]], [[Capa de Servicio|7_Capa_de_Servicio]] y [[Capa de Interfaz de Usuario|13_User_Interface_Layer]].

## Propósito y Alcance

Foodie es un sistema de gestión de restaurantes de código abierto diseñado específicamente para pequeños negocios de comida rápida que requieren herramientas de gestión accesibles y económicas. La aplicación ofrece una solución completa que abarca tanto operaciones orientadas al cliente (navegación de menú online, pedidos, pagos) como operaciones administrativas (gestión de pedidos, catálogo, analítica de negocio, cierre de caja).

## Contexto de Negocio

### Público Objetivo

La aplicación sirve a dos grupos de usuarios distintos:

| Tipo de Usuario     | Funciones Principales                                                 | Requisitos Clave                                                                    |
| ------------------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **Clientes**        | Navegar menú, realizar pedidos, rastrear entregas, gestionar perfil   | Flujo de pedido intuitivo, visibilidad de alérgenos, historial de pedidos           |
| **Administradores** | Gestionar catálogo, procesar pedidos, analizar ventas, conciliar caja | Gestión eficiente de pedidos, configuración flexible de menú, controles financieros |

### Alcance Funcional

El sistema se organiza en dos grandes áreas funcionales según los requisitos del proyecto:

**Front Office (Orientado al Cliente)**

- Menú digital interactivo con información de alérgenos e ingredientes
- Carrito de compras basado en sesión
- Procesamiento de pagos con múltiples métodos (efectivo, tarjeta, billeteras digitales)
- Seguimiento en tiempo real del estado del pedido

**Back Office (Administrativo)**

- Gestión completa del ciclo de vida del pedido con progresión de estados
- Configuración dinámica del menú y catálogo de productos
- Analítica de ventas e informes de inteligencia de negocio
- Cierre de caja y conciliación al final del día

## Arquitectura Principal del Sistema

La aplicación Foodie sigue un patrón de arquitectura por capas con separación clara entre presentación, lógica de negocio, acceso a datos y persistencia.

### Capas Arquitectónicas

```mermaid
graph TB
    subgraph "Capa de Presentación"
        MainView["MainView<br/>(Página de inicio)"]
        MenuView["MenuView<br/>(Exploración de productos)"]
        CheckoutView["CheckoutView<br/>(Finalización de pedido)"]
        AdminPanelView["AdminPanelView<br/>(Panel de administración)"]
    end

    subgraph "Capa de Servicios"
        OrderService["OrderService<br/>(Gestión de pedidos)"]
        ProductService["ProductService<br/>(Gestión de catálogo)"]
        CartService["CartService<br/>(Carrito en sesión)"]
        MenuService["MenuService<br/>(Configuración de menús)"]
        UserService["UserService<br/>(Gestión de usuarios)"]
        PaymentService["PaymentService<br/>(Procesamiento de pagos)"]
        CashClosingService["CashClosingService<br/>(Operaciones de caja)"]
    end

    subgraph "Capa de Repositorios"
        OrderRepository["OrderRepository"]
        ProductRepository["ProductRepository"]
        UserRepository["UserRepository"]
        MenuRepository["MenuRepository"]
    end

    subgraph "Modelo de Dominio"
        Order["Entidad Order"]
        Product["Entidad Product"]
        User["Entidad User"]
        Menu["Entidad Menu"]
        MenuItem["Entidad MenuItem"]
    end

    subgraph "Persistencia"
        PostgreSQL[("Base de datos PostgreSQL")]
    end

    MenuView --> ProductService
    MenuView --> CartService
    CheckoutView --> OrderService
    CheckoutView --> CartService
    AdminPanelView --> OrderService
    AdminPanelView --> ProductService
    AdminPanelView --> MenuService
    AdminPanelView --> CashClosingService

    OrderService --> OrderRepository
    ProductService --> ProductRepository
    MenuService --> MenuRepository
    UserService --> UserRepository

    OrderRepository --> Order
    ProductRepository --> Product
    MenuRepository --> Menu
    MenuRepository --> MenuItem

    Order --> PostgreSQL
    Product --> PostgreSQL
    User --> PostgreSQL
    Menu --> PostgreSQL
```

**Diagrama: Arquitectura Principal del Sistema con Entidades de Código**

Este diagrama mapea las capas arquitectónicas principales con sus implementaciones concretas en el código. Cada nodo representa una clase o interfaz que puede localizarse en el árbol de código.

### Responsabilidades de los Componentes

| Capa             | Responsabilidad                                                       | Patrones clave                                              |
| ---------------- | --------------------------------------------------------------------- | ----------------------------------------------------------- |
| **Presentación** | Componentes UI basados en Vaadin, enrutamiento, manejo de interacción | Renderizado del lado servidor, arquitectura por componentes |
| **Servicio**     | Lógica de negocio, gestión transaccional, transformación DTOs         | Patrón fachada, límites transaccionales                     |
| **Repositorio**  | Abstracción de acceso a datos, métodos de consulta                    | Spring Data JPA, patrón repositorio                         |
| **Dominio**      | Definición de entidades, relaciones, restricciones de negocio         | Anotaciones JPA, ciclo de vida de entidades                 |

## Fundamento Tecnológico

La aplicación está construida sobre un stack tecnológico moderno de Java empresarial:

### Tecnologías Principales

| Tecnología           | Versión | Propósito                                                            |
| -------------------- | ------- | -------------------------------------------------------------------- |
| **Java**             | 17/21   | Entorno de ejecución y lenguaje principal                            |
| **Spring Framework** | 6.x     | Inyección de dependencias, gestión transaccional, seguridad          |
| **Spring Boot**      | 3.x     | Auto-configuración, servidor embebido, características de producción |
| **Vaadin**           | 24+     | Framework UI del lado servidor para aplicaciones web Java            |
| **Spring Data JPA**  | 3.x     | Abstracción de repositorios y acceso a datos                         |
| **Hibernate**        | 6.x     | Implementación JPA y ORM                                             |
| **PostgreSQL**       | Última  | Base de datos relacional para almacenamiento persistente             |
| **Maven**            | 3.x     | Gestión de dependencias y herramienta de construcción                |
| **Lombok**           | Última  | Reducción de código boilerplate para entidades y DTOs                |

### Decisiones Arquitectónicas

**Renderizado del lado servidor (Vaadin)**
La aplicación utiliza el enfoque de renderizado del lado servidor de Vaadin en lugar de una arquitectura tradicional REST API + SPA. Esta elección ofrece:

- Desarrollo full-stack en Java con tipado seguro
- Sincronización automática de estado entre servidor y cliente
- Seguridad integrada mediante gestión de sesión en el servidor
- Modelo de desarrollo simplificado para equipos pequeños

**Gestión de carrito basada en sesión**
Los datos del carrito se almacenan en `VaadinSession` en lugar de persistirlos en la base de datos, optimizando el rendimiento y reduciendo la carga de la base de datos para estado transitorio.

**Modelo relacional en PostgreSQL**
La aplicación usa PostgreSQL con un esquema relacional normalizado para todas las entidades persistentes, aprovechando la integridad referencial y garantías ACID.

## Estructura de la Interfaz Administrativa

La interfaz administrativa se implementa como una aplicación de una sola página con navegación por pestañas, proporcionando acceso a siete áreas de gestión:

```mermaid
graph LR
    AdminPanelView["AdminPanelView<br/>(Ruta: /admin)"]

    AdminPanelView --> MenuTab["Pestaña Menús<br/>MenuManagementComponent"]
    AdminPanelView --> ProductTab["Pestaña Productos<br/>ProductManagementComponent"]
    AdminPanelView --> UserTab["Pestaña Usuarios<br/>UserManagementComponent"]
    AdminPanelView --> OrderTab["Pestaña Pedidos<br/>OrderManagementComponent"]
    AdminPanelView --> StatsTab["Pestaña Estadísticas<br/>SalesStatisticsComponent"]
    AdminPanelView --> CashTab["Pestaña Control de Caja<br/>CashClosingComponent"]
    AdminPanelView --> EstabTab["Pestaña Establecimiento<br/>EstablishmentManagementComponent"]

    MenuTab --> MenuService
    MenuTab --> MenuItemService
    ProductTab --> ProductService
    ProductTab --> AllergenService
    ProductTab --> IngredientService
    OrderTab --> OrderService
    StatsTab --> OrderService
    CashTab --> CashClosingService
    EstabTab --> EstablishmentService
```

**Diagrama: Estructura de Pestañas del Panel de Administración y Dependencias de Servicios**

Cada pestaña en `AdminPanelView` carga dinámicamente un componente de gestión especializado con sus dependencias de servicio necesarias. El listener de selección de pestañas ([src/main/java/com/foodie/application/ui/views/AdminPanelView.java:140-157]()) cambia entre componentes borrando y repoblando el contenedor de contenido.

## Conceptos Clave del Sistema

### Diseño basado en Dominio

La aplicación organiza la lógica de negocio alrededor de conceptos centrales del dominio:

- **Order**: Entidad transaccional central que contiene los ítems del pedido (como snapshots JSON), información de pago, detalles de entrega y la progresión de estados
- **Product**: Ítem del catálogo con precio, descripción, imagen y asociaciones a alérgenos e ingredientes
- **Menu**: Contenedor para organizar productos en categorías (desayuno, almuerzo, especialidades, etc.)
- **MenuItem**: Entidad de unión que enlaza productos con menús con metadatos adicionales (destacado, porcentaje de descuento)
- **User**: Entidad de cuenta que soporta roles de cliente y administrador

Para detalles de las relaciones entre entidades, consulta [[Modelo de Dominio|3_Modelo_de_Dominio]].

### Límites de los Servicios

La capa de servicios define 11 clases de servicio distintas, cada una con responsabilidades enfocadas:

| Clase de Servicio      | Responsabilidad Principal                                                 | Dependencias Clave                                          |
| ---------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `OrderService`         | CRUD de pedidos, gestión de estados, analítica de ventas                  | `OrderRepository`, `PaymentService`, `UserService`          |
| `ProductService`       | Gestión del catálogo de productos, asociaciones de alérgenos/ingredientes | `ProductRepository`, `AllergenService`, `IngredientService` |
| `CartService`          | Operaciones de carrito basadas en sesión                                  | `VaadinSession` (sin persistencia)                          |
| `MenuService`          | CRUD de menús, consultas de visualización menú-producto                   | `MenuRepository`                                            |
| `MenuItemService`      | Vínculo producto-menú con metadatos de destacado/descuento                | `MenuRepository`, `ProductRepository`                       |
| `UserService`          | Autenticación de usuarios, gestión de perfil                              | `UserRepository`                                            |
| `PaymentService`       | Creación y procesamiento de pagos                                         | Repositorios de pago                                        |
| `CashClosingService`   | Operaciones de conciliación diaria de caja                                | Repositorios de cierre de caja                              |
| `AllergenService`      | Gestión de datos maestros de alérgenos                                    | `AllergenRepository`                                        |
| `IngredientService`    | Gestión de datos maestros de ingredientes                                 | `IngredientRepository`                                      |
| `EstablishmentService` | Gestión de información del establecimiento                                | Repositorios de establecimiento                             |

Para detalles de implementación, consulta [[Capa de Servicio|7_Capa_de_Servicio]].

### Arquitectura de Componentes UI

La capa de presentación sigue una arquitectura basada en componentes usando el modelo de componentes de Vaadin:

**Componentes Compartidos** (reutilizables entre vistas):

- `MainLayout`: Navegación global, cabecera, indicador del carrito
- `ShoppingCartComponent`: Visualización y gestión del carrito en un diálogo
- `PaymentGatewayComponent`: Selección y procesamiento de métodos de pago
- `InvoiceDialogComponent`: Generación y visualización de factura/ticket

**Componentes de Vista** (páginas enrutadas):

- Vistas públicas: `MainView`, `MenuView`, `CheckoutView`, `MyOrdersView`, `ProfileView`
- Vistas admin: `AdminPanelView` con componentes de gestión embebidos

Para detalles de la arquitectura UI, consulta [[Capa de Interfaz de Usuario|13_User_Interface_Layer]].

## Patrones de Flujo de Datos

### Flujo de Pedido del Cliente

1. El cliente navega productos vía `MenuView` → llama a `ProductService.getAllProductsAsDto()`
2. El cliente añade ítems al carrito → `CartService.addToCart()` los guarda en `VaadinSession`
3. El cliente procede al pago → `CheckoutView` lee el carrito desde la sesión
4. El cliente envía el pedido → `OrderService.addOrder()` crea la entidad `Order` con un snapshot JSON de los ítems
5. El pedido se persiste en PostgreSQL vía `OrderRepository`

Para el flujo completo, consulta [[Flujo de Pedido del Cliente|26_Customer_Order_Flow]].

### Flujo de Operaciones Administrativas

1. El admin visualiza pedidos en `OrderManagementComponent` → `OrderService.filterOrders()` con criterios de fecha/estado
2. El admin actualiza el estado del pedido → `OrderService.updateOrder()` con un nuevo valor del enum `OrderStatus`
3. El admin configura el menú → `MenuManagementComponent` llama a `MenuService` y `MenuItemService`
4. El admin cierra la caja → `CashClosingComponent` llama a `CashClosingService.closeCash()` con montos reales

Para flujos administrativos, consulta [[Operaciones Administrativas|28_Administrative_Operations]].

## Navegación y Control de Acceso

La aplicación implementa control de acceso basado en roles mediante integración con Spring Security:

| Ruta         | Componente       | Nivel de Acceso       | Propósito                                      |
| ------------ | ---------------- | --------------------- | ---------------------------------------------- |
| `/`          | `MainView`       | Público               | Página de inicio con información del negocio   |
| `/menu`      | `MenuView`       | Público               | Exploración de productos y gestión del carrito |
| `/checkout`  | `CheckoutView`   | Clientes autenticados | Finalización de pedido                         |
| `/my-orders` | `MyOrdersView`   | Clientes autenticados | Historial de pedidos y seguimiento             |
| `/profile`   | `ProfileView`    | Usuarios autenticados | Gestión de cuenta                              |
| `/admin`     | `AdminPanelView` | Rol administrador     | Interfaz administrativa completa               |

## Contexto de Desarrollo

La aplicación Foodie se desarrolla como un proyecto open-source por un equipo de tres desarrolladores (Jaime Bellido Medina, Jesus Rodriguez Acosta, Jose Luis Venega Sánchez) para la asignatura de Ingeniería Web en el curso académico 2025/26. El proyecto sigue metodologías ágiles con roles definidos que incluyen Scrum Master, Product Owner, Arquitecto de Software, Analista, Programadores, Tester y Administrador de Sistemas.

El repositorio del código está alojado en: https://github.com/ClawzLifts/iw2025-2026-Foodie