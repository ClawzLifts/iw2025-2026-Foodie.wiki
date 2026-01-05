# Seguimiento de Pedidos y Perfil

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

- [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java](src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java)
- [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java](src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java)
- [src/main/java/com/foodie/application/ui/views/MyOrdersView.java](src/main/java/com/foodie/application/ui/views/MyOrdersView.java)
- [src/main/java/com/foodie/application/ui/views/ProfileView.java](src/main/java/com/foodie/application/ui/views/ProfileView.java)

</details>

## Propósito y Alcance

Este documento describe las vistas orientadas al cliente para el seguimiento del historial de pedidos y la gestión del perfil de usuario en la aplicación Foodie. Cubre dos vistas principales: `MyOrdersView` para ver y gestionar pedidos pasados, y `ProfileView` para actualizar la información de la cuenta de usuario. Estas vistas permiten a los clientes monitorear el estado de los pedidos, procesar pagos pendientes, descargar facturas y mantener su información personal.

Para información sobre el proceso de checkout que crea los pedidos, ver [Compra y Checkout](%235.1.2). Para la gestión administrativa de pedidos, ver [UI de Gestión de Pedidos](%235.2.2).

---

## MyOrdersView - Historial y Seguimiento de Pedidos

### Estructura de la Vista y Enrutamiento

`MyOrdersView` es una vista de Vaadin accesible en la ruta `/myorders`, integrada con `MainLayout` para una navegación consistente. La vista autentica usuarios vía `UserService` y muestra solo los pedidos pertenecientes al usuario actual.

**Configuración de Ruta:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:38-39]()

```mermaid
graph TB
    subgraph "Jerarquía de Componentes MyOrdersView"
        MyOrdersView["MyOrdersView<br/>@Route('myorders')"]
        Header["Sección Cabecera<br/>createHeader()"]
        Content["Sección Contenido<br/>createContent()"]
        EmptyState["emptyStateDiv<br/>Mensaje Sin Pedidos"]
        OrdersGrid["ordersGrid<br/>Grid&lt;OrderDto&gt;"]

        MyOrdersView --> Header
        MyOrdersView --> Content
        Content --> EmptyState
        Content --> OrdersGrid

        BackButton["Botón Volver al Menú"]
        GridColumns["Columnas Grilla:<br/>Fecha, ID, Artículos,<br/>Total, Estado, Acciones"]
        ActionButtons["Botones Acción:<br/>Pagar, Detalles,<br/>Ticket/Factura"]

        Header --> BackButton
        OrdersGrid --> GridColumns
        OrdersGrid --> ActionButtons
    end

    subgraph "Dependencias de Servicio"
        OrderService["OrderService<br/>getAllOrdersAsDto()"]
        UserService["UserService<br/>getCurrentUser()"]
    end

    MyOrdersView --> OrderService
    MyOrdersView --> UserService

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:40-65]()

### Visualización de la Grilla de Pedidos

La vista muestra pedidos en un `Grid<OrderDto>` con seis columnas, cada una mostrando diferentes atributos del pedido. La grilla usa `OrderDto` en lugar de clases de entidad para evitar acoplamiento con la capa de persistencia.

| Columna       | Fuente de Datos                            | Formato                            |
| ------------- | ------------------------------------------ | ---------------------------------- |
| **Fecha**     | `OrderDto.getDate()`                       | LocalDate toString                 |
| **ID Pedido** | `OrderDto.getId()`                         | Prefijado con "#"                  |
| **Artículos** | `OrderDto.getItems().size()`               | Conteo + "artículo(s)"             |
| **Total**     | `OrderDto.getPayment().getPaymentAmount()` | Formateado como "%.2f €"           |
| **Estado**    | `OrderDto.getStatus()`                     | Traducido con iconos emoji         |
| **Acción**    | Columna de componente                      | Renderizado condicional de botones |

**Configuración de Grilla:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:125-184]()

#### Etiquetas de Estado del Pedido

La vista traduce los valores del enum `OrderStatus` a etiquetas amigables en español con iconos visuales:

```mermaid
stateDiagram-v2
    [*] --> PENDING: "⏳ Pendiente"
    PENDING --> CONFIRMED: "✓ Confirmado"
    PENDING --> CANCELLED: "✕ Cancelado"
    CONFIRMED --> PREPARING: "👨‍🍳 Preparando"
    CONFIRMED --> CANCELLED: "✕ Cancelado"
    PREPARING --> READY: "✓✓ Listo"
    READY --> ON_THE_WAY: "🚚 En camino"
    READY --> COMPLETED: "📦 Completado"
    ON_THE_WAY --> COMPLETED: "📦 Completado"
    PENDING --> FAILED: "✕ Error"
    CONFIRMED --> FAILED: "✕ Error"

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:492-505]()

### Carga y Filtrado de Pedidos

El método `loadOrders()` recupera todos los pedidos desde `OrderService` y los filtra para mostrar solo los del usuario actual. Si no existen pedidos, muestra un estado vacío con un botón de llamada a la acción para navegar al menú.

**Flujo de Carga de Pedidos:**

```mermaid
sequenceDiagram
    participant MyOrdersView
    participant UserService
    participant OrderService
    participant UI as "Interfaz de Usuario"

    MyOrdersView->>UserService: getCurrentUser()
    alt Usuario no autenticado
        UserService-->>MyOrdersView: null
        MyOrdersView->>UI: Navegar a login
    else Usuario autenticado
        UserService-->>MyOrdersView: Objeto Usuario
        MyOrdersView->>OrderService: getAllOrdersAsDto()
        OrderService-->>MyOrdersView: List<OrderDto>
        MyOrdersView->>MyOrdersView: Filtrar por nombre de usuario
        alt Existen pedidos
            MyOrdersView->>UI: Mostrar grilla de pedidos
        else Sin pedidos
            MyOrdersView->>UI: Mostrar estado vacío
        end
    end

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:199-227]()

### Diálogo de Detalles del Pedido

El método `showOrderDetails()` crea un diálogo completo mostrando toda la información del pedido organizada en secciones: info del pedido, info de pago, info de entrega, lista de ítems y notas opcionales.

**Estructura del Diálogo:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:232-385]()

#### Secciones de Información

| Sección          | Campos                                      | Método de Layout                 |
| ---------------- | ------------------------------------------- | -------------------------------- |
| **Info Pedido**  | ID, Fecha, Estado                           | `createInfoDiv()`                |
| **Info Pago**    | Método, Monto, Estado Pago                  | Grid layout (2 columnas)         |
| **Info Entrega** | Dirección                                   | Layout de columna única          |
| **Ítems**        | Nombre producto, cantidad, precio, subtotal | `createItemDiv()` para cada ítem |
| **Notas**        | Notas del cliente (opcional)                | Área de texto estilizada         |

#### Botones de Acción Condicionales

El pie del diálogo muestra diferentes botones de acción basados en el estado del pedido:

```mermaid
graph LR
    OrderStatus{Estado Pedido}

    OrderStatus -->|PENDING| PendingActions["Botón Pagar<br/>Botón Modificar<br/>Botón Cancelar"]
    OrderStatus -->|CONFIRMED| ConfirmedActions["Botón Cancelar"]
    OrderStatus -->|COMPLETED| CompletedActions["Botón Ticket/Factura"]
    OrderStatus -->|Otro| NoActions["Sin Acciones Especiales"]

    PendingActions --> CloseButton["Botón Cerrar<br/>(Siempre mostrado)"]
    ConfirmedActions --> CloseButton
    CompletedActions --> CloseButton
    NoActions --> CloseButton

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:357-381]()

### Acciones de Pedido

#### Procesamiento de Pago

Para pedidos en estado `PENDING`, la vista muestra un botón "Pagar" que abre el `PaymentGatewayComponent`. Este componente maneja la selección del método de pago y procesa el pago, actualizando el estado del pedido a `CONFIRMED`.

**Integración de Pago:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:536-543]()

```mermaid
sequenceDiagram
    participant User
    participant MyOrdersView
    participant PaymentGateway as "PaymentGatewayComponent"
    participant OrderService

    User->>MyOrdersView: Clic botón "Pagar"
    MyOrdersView->>PaymentGateway: new PaymentGatewayComponent(order, orderService, callback)
    PaymentGateway->>User: Mostrar diálogo de pago
    User->>PaymentGateway: Seleccionar método & confirmar
    PaymentGateway->>OrderService: updateOrder(orderId, CONFIRMED)
    OrderService-->>PaymentGateway: Éxito
    PaymentGateway->>MyOrdersView: Ejecutar callback (loadOrders)
    PaymentGateway->>PaymentGateway: close()
    MyOrdersView->>MyOrdersView: Refrescar lista de pedidos

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:161-167](), [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:34-42]()

#### Cancelación de Pedido

Los pedidos en estado `PENDING` o `CONFIRMED` pueden ser cancelados a través de un diálogo de confirmación. La cancelación actualiza el estado del pedido a `CANCELLED` vía `OrderService`.

**Flujo de Cancelación:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:454-479]()

```mermaid
graph TD
    User["Usuario hace clic<br/>Cancelar Pedido"]
    ConfirmDialog["ConfirmDialog:<br/>'¿Estás seguro?'"]
    UserChoice{¿Usuario<br/>Confirma?}
    UpdateStatus["orderService.updateOrder(<br/>orderId, CANCELLED)"]
    Success["Mostrar notificación éxito<br/>Cerrar diálogos<br/>Recargar pedidos"]
    Error["Mostrar notificación error"]
    Cancel["Cerrar diálogo"]

    User --> ConfirmDialog
    ConfirmDialog --> UserChoice
    UserChoice -->|Sí| UpdateStatus
    UserChoice -->|No| Cancel
    UpdateStatus --> Success
    UpdateStatus -->|Excepción| Error

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:357-362]()

#### Modificación de Pedido

El método `openModifyOrderDialog()` permite a los usuarios actualizar la dirección de entrega y las notas del pedido para pedidos `PENDING`. Esto permite a los clientes corregir información sin cancelar y recrear el pedido.

**Campos de Modificación:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:548-611]()

- **Campo Dirección**: `TextArea` para dirección de entrega (altura 80px).
- **Campo Notas**: `TextArea` para instrucciones especiales (altura 80px).

El método llama a `OrderService.updateOrderDetails()` para persistir los cambios:

```mermaid
sequenceDiagram
    participant User
    participant ModifyDialog as "Diálogo Modificar"
    participant OrderService
    participant MyOrdersView

    User->>ModifyDialog: Clic "Modificar Pedido"
    ModifyDialog->>User: Mostrar campos dirección & notas<br/>(pre-llenados con valores actuales)
    User->>ModifyDialog: Editar campos & clic "Guardar"
    ModifyDialog->>OrderService: updateOrderDetails(orderId, notas, direccion)
    OrderService-->>ModifyDialog: Éxito
    ModifyDialog->>ModifyDialog: Cerrar diálogo modificar
    ModifyDialog->>MyOrdersView: Cerrar diálogo detalles padre
    MyOrdersView->>MyOrdersView: loadOrders() - refrescar grilla

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:365-370](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:583-602]()

#### Generación de Factura

Para pedidos `COMPLETED`, los usuarios pueden ver e imprimir facturas a través del `InvoiceDialogComponent`. Esto es accesible tanto desde la columna de acción de la grilla como dentro del diálogo de detalles del pedido.

**Puntos de Acceso a Factura:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:170-175](), [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:373-378]()

---

## ProfileView - Gestión de Cuenta de Usuario

### Estructura de la Vista y Enrutamiento

`ProfileView` proporciona una interfaz dedicada para que los usuarios gestionen la información de su cuenta. La vista es accesible en la ruta `/profile` y requiere autenticación.

**Configuración de Ruta:** [src/main/java/com/foodie/application/ui/views/ProfileView.java:33-34]()

```mermaid
graph TB
    subgraph "Estructura Layout ProfileView"
        ProfileView["ProfileView<br/>@Route('profile')"]
        Header["Sección Cabecera<br/>createHeader()"]
        MainContent["Contenido Principal<br/>createMainContent()"]

        ProfileView --> Header
        ProfileView --> MainContent

        LeftSection["Sección Izquierda<br/>Información Perfil<br/>createProfileSection()"]
        RightSection["Sección Derecha<br/>Opciones & Seguridad<br/>createOptionsSection()"]

        MainContent --> LeftSection
        MainContent --> RightSection

        FormFields["Campos Formulario:<br/>Username (solo lectura)<br/>Nombre Completo<br/>Email<br/>Teléfono<br/>Dirección"]
        SaveButton["Botón Guardar Cambios"]

        PasswordSection["Sección Seguridad:<br/>Cambiar Contraseña"]
        DangerZone["Zona de Peligro:<br/>Eliminar Cuenta"]

        LeftSection --> FormFields
        LeftSection --> SaveButton
        RightSection --> PasswordSection
        RightSection --> DangerZone
    end

    subgraph "Capa de Servicio"
        UserService["UserService<br/>getCurrentUser()<br/>updateUserProfile()<br/>deleteUser()"]
    end

    ProfileView --> UserService

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/ProfileView.java:46-67]()

### Gestión de Información Personal

El formulario de perfil muestra información del usuario en un `FormLayout` responsivo con validación. El campo de nombre de usuario es de solo lectura para prevenir cambios de identidad, mientras que otros campos son editables.

#### Campos del Formulario y Validación

| Campo               | Tipo         | Validación                      | Notas                           |
| ------------------- | ------------ | ------------------------------- | ------------------------------- |
| **Username**        | `TextField`  | N/A                             | Campo de solo lectura           |
| **Nombre Completo** | `TextField`  | Máx 100 caracteres              | Opcional                        |
| **Email**           | `EmailField` | Requerido, formato email válido | Indicador de requerido mostrado |
| **Teléfono**        | `TextField`  | Solo numérico, opcional         | Acepta solo dígitos             |
| **Dirección**       | `TextField`  | Ninguna                         | Campo de texto libre            |

**Implementación del Formulario:** [src/main/java/com/foodie/application/ui/views/ProfileView.java:141-212]()

#### Lógica de Validación de Campos

```mermaid
graph TD
    FullNameChange["Cambio Nombre Completo"]
    FullNameValidation{¿Longitud > 100?}
    FullNameError["Set invalid = true<br/>Error: 'Máximo 100 caracteres'"]
    FullNameClear["Set invalid = false"]

    PhoneChange["Cambio Teléfono"]
    PhoneValidation{¿Coincide<br/>patrón numérico?}
    PhoneError["Set invalid = true<br/>Error: 'Solo se permiten números'"]
    PhoneClear["Set invalid = false"]

    FullNameChange --> FullNameValidation
    FullNameValidation -->|Sí| FullNameError
    FullNameValidation -->|No| FullNameClear

    PhoneChange --> PhoneValidation
    PhoneValidation -->|No| PhoneError
    PhoneValidation -->|Sí| PhoneClear

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/ProfileView.java:165-195]()

### Operación de Guardado de Perfil

El método `saveProfile()` valida y persiste los cambios de información del usuario a través de `UserService.updateUserProfile()`.

**Flujo de Guardado:**

```mermaid
sequenceDiagram
    participant User
    participant ProfileView
    participant UserService

    User->>ProfileView: Clic "Guardar Cambios"
    ProfileView->>ProfileView: Validar email (requerido)
    alt Email vacío
        ProfileView->>User: Mostrar advertencia: "El correo es requerido"
    else Email válido
        ProfileView->>ProfileView: Parsear número teléfono
        alt Teléfono formato inválido
            ProfileView->>User: Mostrar advertencia: "El teléfono debe ser un número válido"
        else Todos campos válidos
            ProfileView->>UserService: updateUserProfile(id, fullName, email, phone, address)
            UserService-->>ProfileView: Éxito
            ProfileView->>UserService: getCurrentUser() - refrescar
            UserService-->>ProfileView: Objeto Usuario actualizado
            ProfileView->>User: Mostrar éxito: "Perfil actualizado correctamente"
        end
    end

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/ProfileView.java:273-321]()

### Características de Seguridad

#### Diálogo de Cambio de Contraseña

El método `showChangePasswordDialog()` muestra un diálogo para actualizaciones de contraseña. La implementación incluye campos para contraseña actual, nueva contraseña y confirmación, con validación para coincidencia de contraseñas y longitud mínima.

**Campos del Diálogo:** [src/main/java/com/foodie/application/ui/views/ProfileView.java:326-387]()

- **Contraseña Actual**: `PasswordField` (requerido).
- **Nueva Contraseña**: `PasswordField` (requerido, min 6 caracteres).
- **Confirmar Contraseña**: `PasswordField` (requerido, debe coincidir nueva contraseña).

**Nota:** La funcionalidad de cambio de contraseña muestra una notificación de "no implementado" ya que el método del servicio backend para verificación de contraseña está incompleto. [src/main/java/com/foodie/application/ui/views/ProfileView.java:377-380]()

#### Eliminación de Cuenta

La sección de zona de peligro proporciona eliminación de cuenta a través de un `ConfirmDialog`. Tras la confirmación, la cuenta es eliminada vía `UserService.deleteUser()`, la sesión se cierra y el usuario es redirigido a la página de login.

**Flujo de Eliminación:** [src/main/java/com/foodie/application/ui/views/ProfileView.java:392-425]()

```mermaid
sequenceDiagram
    participant User
    participant ProfileView
    participant ConfirmDialog
    participant UserService
    participant VaadinSession
    participant UI

    User->>ProfileView: Clic "Eliminar Cuenta"
    ProfileView->>ConfirmDialog: Mostrar diálogo advertencia
    User->>ConfirmDialog: Confirmar eliminación
    ConfirmDialog->>UserService: deleteUser(userId)
    UserService-->>ConfirmDialog: Éxito
    ConfirmDialog->>User: Mostrar notificación éxito
    ConfirmDialog->>VaadinSession: close()
    ConfirmDialog->>UI: navigate("login")

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/ProfileView.java:403-422]()

---

## Componentes de Soporte

### PaymentGatewayComponent

El `PaymentGatewayComponent` es un componente de diálogo reutilizable para procesar pagos de pedidos. Acepta un `OrderDto`, referencia a `OrderService`, y una función callback para ejecutar después de un pago exitoso.

#### Estructura del Componente

```mermaid
graph TB
    subgraph "Diálogo PaymentGatewayComponent"
        Component["PaymentGatewayComponent<br/>extiende Dialog"]
        OrderSummary["Tarjeta Resumen Pedido<br/>createOrderSummary()"]
        PaymentMethods["Selección Método Pago<br/>createPaymentMethodsSection()"]
        SecurityInfo["Información Seguridad<br/>createSecurityInfo()"]
        ActionButtons["Botones Acción<br/>createActionButtons()"]

        Component --> OrderSummary
        Component --> PaymentMethods
        Component --> SecurityInfo
        Component --> ActionButtons

        OrderInfo["ID Pedido<br/>Conteo Ítems<br/>Monto Total"]
        MethodCards["Tarjetas Método:<br/>Crédito<br/>Débito<br/>PayPal<br/>Transferencia"]
        PayButton["Botón Pagar<br/>processPayment()"]

        OrderSummary --> OrderInfo
        PaymentMethods --> MethodCards
        ActionButtons --> PayButton
    end

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:25-79]()

#### Procesamiento de Pago

El método `processPayment()` simula el procesamiento de pago con un retraso de 1.5 segundos, luego actualiza el estado del pedido a `CONFIRMED` y ejecuta el callback de éxito.

**Lógica de Procesamiento:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:246-288]()

```mermaid
stateDiagram-v2
    [*] --> ValidateMethod: Usuario hace clic "Realizar Pago"
    ValidateMethod --> ShowWarning: Sin método seleccionado
    ValidateMethod --> DisableButton: Método seleccionado
    DisableButton --> SimulateAPI: Thread.sleep(1500)
    SimulateAPI --> UpdateStatus: orderService.updateOrder(id, CONFIRMED)
    UpdateStatus --> ShowSuccess: Notificación éxito
    ShowSuccess --> ExecuteCallback: onPaymentSuccess.run()
    ExecuteCallback --> CloseDialog
    CloseDialog --> [*]

    SimulateAPI --> ShowError: Excepción capturada
    ShowError --> EnableButton: Re-habilitar botón

```

**Métodos de Pago:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:139-149]()

- `credit_card` - Tarjeta de Crédito (Visa, Mastercard, American Express).
- `debit_card` - Tarjeta de Débito.
- `paypal` - PayPal.
- `bank_transfer` - Transferencia Bancaria.

**Fuentes:** [src/main/java/com/foodie/application/ui/components/PaymentGatewayComponent.java:304-322]()

### InvoiceDialogComponent

El `InvoiceDialogComponent` es una clase de utilidad estática que muestra diálogos de factura/ticket con desglose de IVA (Impuesto sobre el Valor Añadido). Proporciona tanto visualización en pantalla como funcionalidad de impresión.

#### Estructura de Factura

La factura muestra información en una fuente monoespaciada estilizada para parecerse a un recibo físico:

| Sección              | Contenido                                              |
| -------------------- | ------------------------------------------------------ |
| **Cabecera**         | Nombre restaurante ("🍔 FOODIE"), tipo servicio        |
| **Detalles Factura** | Número ticket, fecha, usuario cliente                  |
| **Ítems**            | Nombre producto, cantidad, precio unitario, total ítem |
| **Cálculos**         | Subtotal (sin IVA), IVA (21%), Total (con IVA)         |
| **Pie**              | Mensaje de agradecimiento                              |

**Método de Visualización:** [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:24-243]()

#### Cálculo de IVA

La factura asume que los precios almacenados en `OrderDto` ya incluyen IVA al 21%. El componente calcula el desglose de la siguiente manera:

```
totalConIVA = suma de todos los precios de ítems
subtotal = totalConIVA / 1.21
iva = totalConIVA - subtotal

```

**Lógica de Cálculo:** [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:150-198]()

```mermaid
graph LR
    Items["Ítems Pedido"]
    Calculate["Calcular Total:<br/>Σ(precio × cantidad)"]
    TotalWithIVA["totalConIVA"]
    SubtotalCalc["Cálculo Subtotal:<br/>totalConIVA / 1.21"]
    IVACalc["Cálculo IVA:<br/>totalConIVA - subtotal"]
    Display["Visualización:<br/>Subtotal: €X.XX<br/>IVA (21%): €X.XX<br/>TOTAL: €X.XX"]

    Items --> Calculate
    Calculate --> TotalWithIVA
    TotalWithIVA --> SubtotalCalc
    TotalWithIVA --> IVACalc
    SubtotalCalc --> Display
    IVACalc --> Display

```

**Fuentes:** [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:154-157]()

#### Funcionalidad de Impresión

El botón de imprimir dispara `printTicket()`, el cual genera contenido HTML y lo abre en una nueva ventana del navegador para imprimir mediante ejecución de JavaScript.

**Implementación de Impresión:** [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:307-321]()

El método `generatePrintContent()` produce HTML con CSS embebido optimizado para impresión de recibos (ancho 300px, fuente monoespaciada). [src/main/java/com/foodie/application/ui/components/InvoiceDialogComponent.java:245-305]()

---

## Flujo de Datos e Integración de Servicios

### Dependencias de la Capa de Servicio

Ambas vistas dependen de abstracciones de la capa de servicio para acceder a lógica de negocio y datos:

```mermaid
graph TB
    subgraph "Capa UI"
        MyOrdersView["MyOrdersView"]
        ProfileView["ProfileView"]
        PaymentGateway["PaymentGatewayComponent"]
    end

    subgraph "Capa de Servicio"
        OrderService["OrderService"]
        UserService["UserService"]
    end

    subgraph "Métodos de Servicio Clave"
        GetOrders["getAllOrdersAsDto():<br/>List&lt;OrderDto&gt;"]
        UpdateOrder["updateOrder(id, status)"]
        UpdateDetails["updateOrderDetails(id, notas, direccion)"]

        GetUser["getCurrentUser():<br/>User"]
        UpdateProfile["updateUserProfile(id, name, email, phone, address)"]
        DeleteUser["deleteUser(id)"]
    end

    MyOrdersView --> OrderService
    MyOrdersView --> UserService
    ProfileView --> UserService
    PaymentGateway --> OrderService

    OrderService --> GetOrders
    OrderService --> UpdateOrder
    OrderService --> UpdateDetails

    UserService --> GetUser
    UserService --> UpdateProfile
    UserService --> DeleteUser

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:42-50](), [src/main/java/com/foodie/application/ui/views/ProfileView.java:37-47]()

### Patrón de Uso de DTO

Ambas vistas usan Objetos de Transferencia de Datos (DTOs) para evitar acoplamiento directo con entidades de dominio:

- `MyOrdersView` trabaja exclusivamente con `OrderDto` [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:45]().
- `ProfileView` trabaja con la entidad `User` directamente desde `UserService` [src/main/java/com/foodie/application/ui/views/ProfileView.java:38]().

El `OrderDto` contiene:

- Metadatos del pedido (id, fecha, estado, notas, dirección entrega).
- Información de pago (`PaymentDto`).
- Lista de ítems (`List<ProductListDto>`).
- Nombre de usuario (desnormalizado para visualización).

**Referencias DTO:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:1-8]()

---

## Flujos de Trabajo de Usuario

### Flujo de Seguimiento de Pedidos

```mermaid
sequenceDiagram
    participant Customer
    participant MyOrdersView
    participant OrderService
    participant UserService

    Customer->>MyOrdersView: Navegar a /myorders
    MyOrdersView->>UserService: getCurrentUser()
    UserService-->>MyOrdersView: Usuario o null

    alt No autenticado
        MyOrdersView->>Customer: Redirigir a /login
    else Autenticado
        MyOrdersView->>OrderService: getAllOrdersAsDto()
        OrderService-->>MyOrdersView: List<OrderDto>
        MyOrdersView->>MyOrdersView: Filtrar por nombre usuario

        alt Tiene pedidos
            MyOrdersView->>Customer: Mostrar grilla pedidos
            Customer->>MyOrdersView: Clic "Detalles"
            MyOrdersView->>Customer: Mostrar diálogo detalles pedido

            alt Pedido es PENDING
                Customer->>MyOrdersView: Clic "Pagar"
                MyOrdersView->>Customer: Abrir PaymentGatewayComponent
                Customer->>OrderService: Procesar pago (CONFIRMED)
            else Pedido es COMPLETED
                Customer->>MyOrdersView: Clic "Ticket/Factura"
                MyOrdersView->>Customer: Mostrar InvoiceDialogComponent
            end
        else Sin pedidos
            MyOrdersView->>Customer: Mostrar estado vacío
            Customer->>MyOrdersView: Clic "Ir al Menú"
            MyOrdersView->>Customer: Navegar a /foodmenu
        end
    end

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MyOrdersView.java:199-227]()

### Flujo de Gestión de Perfil

```mermaid
sequenceDiagram
    participant Customer
    participant ProfileView
    participant UserService

    Customer->>ProfileView: Navegar a /profile
    ProfileView->>UserService: getCurrentUser()
    UserService-->>ProfileView: Usuario o null

    alt No autenticado
        ProfileView->>Customer: Mostrar mensaje login requerido
    else Autenticado
        ProfileView->>Customer: Mostrar formulario perfil<br/>(pre-llenado con datos actuales)

        alt Actualizar perfil
            Customer->>ProfileView: Editar campos & clic "Guardar Cambios"
            ProfileView->>ProfileView: Validar email, teléfono
            ProfileView->>UserService: updateUserProfile(...)
            UserService-->>ProfileView: Éxito
            ProfileView->>UserService: getCurrentUser() (refrescar)
            ProfileView->>Customer: Mostrar notificación éxito
        else Cambiar contraseña
            Customer->>ProfileView: Clic "Cambiar Contraseña"
            ProfileView->>Customer: Mostrar diálogo contraseña
            Customer->>ProfileView: Ingresar contraseñas
            ProfileView->>Customer: Mostrar notificación "no implementado"
        else Eliminar cuenta
            Customer->>ProfileView: Clic "Eliminar Cuenta"
            ProfileView->>Customer: Mostrar diálogo confirmación
            Customer->>ProfileView: Confirmar eliminación
            ProfileView->>UserService: deleteUser(id)
            ProfileView->>ProfileView: Cerrar sesión
            ProfileView->>Customer: Navegar a /login
        end
    end

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/ProfileView.java:46-67](), [src/main/java/com/foodie/application/ui/views/ProfileView.java:273-321]()
