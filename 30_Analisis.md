# Requisitos Funcionales
A continuación, se detalla los requisitos funcionales de la aplicación.

## Actores del Sistema
- Usuario (Cliente): Interactúa con la parte pública de la aplicación (carta, pedidos, perfil).
- Administrador: Accede al panel de gestión para mantenimiento de datos y control financiero.

## Agrupación funcional - Gestión Usuario
<img width="1732" height="678" alt="image" src="https://github.com/user-attachments/assets/14926f3c-5658-43ba-b244-e8ad4dfb21e3" />

### Caso de Uso - Autenticar Usuario

- Actor: Usuario / Admin
- Objetivo: Confirmar identidad para permitir operaciones protegidas.
- Precondición: Credenciales introducidas.
- Flujo principal: 
  1. Usuario introduce credenciales (usuario/email + contraseña).
  2. Sistema valida formato de entrada.
  3. Sistema consulta repositorio de usuarios por identificador.
  4. Sistema compara hash de contraseña.
  5. Si coincide, crear sesión y devolver token/redirect.
  6. Mostrar pantalla principal/autorizada.
- Flujos alternativos:
  - A1: Credenciales inválidas → mostrar mensaje de error y permitir reintento.
  - A2: Usuario no existe → ofrecer registro o recuperar contraseña.
  - A3: Cuenta bloqueada/inactiva → mostrar motivo y pasos para recuperación.

- Postcondición: Sesión iniciada o mensaje de fallo.
- Relaciones: Caso reutilizado por operaciones administrativas y de pedido; aparece como `<<include>>` en la mayoría de operaciones protegidas.

### Caso de Uso - Crear Usuario
- Actor: Usuario de nuevo ingreso de la aplicación o Admin
- Objetivo: Registrar un nuevo usuario en el sistema.
- Precondición: El admin debe de estar autenticado en el sistema.
- Flujo Principal:
  1. Admin accede al formulario de creación (autenticado).
  2. Admin completa datos obligatorios y opcionales.
  3. Sistema valida unicidad de email/username y formato.
  4. Sistema persiste usuario (password hasheada).
  5. Notificar éxito al Admin.
- Flujos alternativos:
  - A1: Email/username ya existente → mostrar conflicto y pedir corrección.
  - A2: Validación fallida (formato, longitud) → destacar campos inválidos.
  - A3: Error de persistencia → mostrar error transaccional y reintentar.

- Postcondición: Usuario almacenado y disponible.
- Relaciones: Incluye validación y notificación, requiere Autenticar Usuario.

### Caso de Uso - Mostrar Usuario

- Actor: Admin / Usuario
- Objetivo: Presentar datos del usuario seleccionado.
- Precondición: Usuario/Admin autenticado y usuario seleccionado.
- Flujo principal:
  1. Usuario/Admin solicita ver detalle de un usuario.
  2. Sistema verifica permisos de lectura.
  3. Sistema recupera datos y renderiza vista de detalle.
- Flujos alternativos:
  - A1: Sin permisos → denegar y mostrar mensaje de acceso.
  - A2: Usuario no encontrado → mostrar mensaje y volver a lista.
- Postcondición: Datos visibles para revisión.
- Relaciones: Punto previo para `Modificar Usuario` y `Eliminar Usuario`.

### Caso de Uso - Modificar Usuario
- Actor: Admin / Usuario
- Objetivo: Actualizar atributos del usuario.
- Precondición: Autenticación y usuario cargado.
- Flujo principal:
  1. Acceder a detalle del usuario y elegir editar.
  2. Sistema verifica permisos de actualización.
  3. Admin/Usuario edita campos permitidos.
  4. Sistema valida cambios (unicidad, formatos).
  5. Persistir cambios y confirmar éxito.
- Flujos alternativos:
  - A1: Validación falla → mostrar errores por campo.
  - A2: Conflicto de unicidad → pedir nueva entrada.
  - A3: Sin permisos → denegar operación.
- Postcondición: Usuario actualizado.
- Relaciones: Extiende/usa `Mostrar Usuario`, incluye validación.

### Caso de Uso - Eliminar Usuario

- Actor: Admin (o el propio usuario con confirmación)
- Objetivo: Eliminar cuenta y datos asociados.
- Precondición: Autenticación y confirmación explícita.
- Flujo principal:
  1. Admin/Usuario solicita eliminación desde la vista de detalle.
  2. Sistema pide confirmación explícita (modal, contraseña).
  3. Verificar permisos y condiciones (dependencias, pedidos activos).
  4. Ejecutar borrado lógico o físico según política.
  5. Cerrar sesión si es el usuario activo; notificar resultado.
- Flujos alternativos:
  - A1: Usuario con pedidos activos → impedir borrado y sugerir inactivar.
  - A2: Confirmación cancelada → abortar operación.
- Postcondición: Cuenta eliminada.
- Relaciones: Extiende `Mostrar Usuario`, incluye notificación y cierre de sesión.

## Agrupación Funcional - Gestión Menú
<img width="1556" height="562" alt="image" src="https://github.com/user-attachments/assets/f9f99956-b64f-4952-b4eb-21d7b40bda5e" />

### Caso Uso -  Crear Menú

- Actor: Admin
- Objetivo: Añadir un menú o carta.
- Precondición: Admin autenticado.
- Flujo principal:
  1. Admin abre formulario de menú (autenticado).
  2. Definir nombre y asociar `menu_item` opcionales.
  3. Validar entrada y existencia de productos asociados.
  4. Persistir menú y items; confirmar creación.
- Flujos alternativos:
  - A1: Producto asociado no existe → error y solicitar corrección.
  - A2: Validación falla → mostrar errores.
- Postcondición: Menú disponible.
- Relaciones: Requiere `Autenticar Usuario`.

### Caso Uso -  Mostrar Menú

- Actor: Admin / Usuario
- Objetivo: Visualizar menú o lista de menús.
- Precondición: Menús existentes.
- Flujo principal:
  1. Usuario solicita lista o detalle del menú.
  2. Sistema recupera menú y los `menu_item` asociados (JOIN con `product`).
  3. Renderizar vista con información y precios.
- Flujos alternativos:
  - A1: Menú no encontrado → mostrar mensaje.
  - A2: Error en JOIN/datos incompletos → mostrar menú parcial o error.
- Postcondición: Menú mostrado; punto de entrada para editar/eliminar o crear pedido.
- Relaciones: Usado por `Modificar Menu`, `Eliminar Menu`, requieren `Autenticar Usuario`.

### Caso Uso -  Modificar Menú

- Actor: Admin
- Objetivo: Cambiar contenidos o configuración del menú.
- Precondición: Admin autenticado y menú seleccionado.
- Flujo principal:
  1. Admin selecciona menú y pulsa editar.
  2. Verificar permisos.
  3. Editar campos y añadir/quitar `menu_item`.
  4. Validar referencias a productos; persistir cambios.
  5. Confirmar actualización.
- Flujos alternativos:
  - A1: Producto referenciado eliminado → avisar y pedir reemplazo.
  - A2: Concurrencia (dos admins editando) → gestionar mediante locking o última escritura.
- Postcondición: Menú actualizado.
- Relaciones: Extiende `Mostrar Menú`, requieren validación.

### Caso Uso - Eliminar Menú
- Actor: Admin
- Objetivo: Quitar un menú del sistema.
- Precondición: Admin autenticado; confirmación.
- Flujo principal:
  1. Admin solicita eliminación y confirma.
  2. Verificar dependencias (vinculación a ofertas, pedidos futuros).
  3. Ejecutar borrado lógico o físico según política; notificar.
- Flujos alternativos:
  - A1: Dependencias detectadas → impedir borrado y listar dependencias.
  - A2:  Confirmación cancelada → abortar.
- Postcondición: Menú borrado; asociaciones de ítems actualizadas.
- Relaciones: Extiende `Mostrar Menú`, requieren notificación.

## Agrupación Funcional - Gestión Producto
<img width="1384" height="565" alt="image" src="https://github.com/user-attachments/assets/2bf3c291-2814-48ae-95bc-89f19355744f" />

### Caso Uso -  Crear Producto
- Actor: Admin
- Objetivo: Añadir un producto al catálogo.
- Precondición: Admin autenticado.
- Flujo principal:
  1. Admin abre formulario de producto.
  2. Introducir nombre, precio, ingredientes y alérgenos.
  3. Validar campos y asociaciones (ingredientes/alérgenos existentes o crear nuevos).
  4. Persistir producto y relaciones; confirmar.
- Flujos alternativos:
  - A1: Precio inválido (<0) → error de validación.
  - A2: Ingrediente faltante → opción para crear ingrediente o cancelar.
- Postcondición: Producto disponible en menús.
- Relaciones: Requiere `Autenticar Usuario`, incluye gestión de ingredientes/alérgenos.

### Caso Uso -  Mostrar Producto
- Actor: Admin / Usuario
- Objetivo: Ver detalle del producto (ingredientes, alérgenos, precio).
- Precondición: Producto existente.
- Flujo principal:
  1. Usuario/Admin solicita detalle de producto.
  2. Recuperar producto, ingredientes, alérgenos y mostrar ficha.
- Flujos alternativos:
  - A1: Producto no existe → mostrar mensaje.
- Postcondición: Información visible; permite edición o eliminación si hay permisos.
- Relaciones: Usado por `Modificar Producto`, `Eliminar Producto`.

### Caso Uso -  Modificar Producto
- Actor: Admin
- Objetivo: Actualizar atributos del producto.
- Precondición: Admin autenticado, producto cargado.
- Flujo principal:
  1. Admin selecciona producto y edita atributos.
  2. Verificar permisos y validar cambios.
  3. Actualizar producto y relaciones; confirmar.
- Flujos alternativos:
  - A1: Validación falla → mostrar errores.
  - A2: Producto asociado a pedidos históricos → evitar cambios en campos críticos sin snapshot.
- Postcondición: Producto actualizado.
- Relaciones: Extiende `Mostrar Producto`, incluye validación.

### Caso Uso -  Eliminar Producto
- Actor: Admin
- Objetivo: Eliminar ítem del catálogo.
- Precondición: Admin autenticado; confirmación.
- Flujo principal:
  1. Admin solicita eliminación y confirma.
  2. Comprobar si producto figura en pedidos históricos.
  3. Si no, eliminar o marcar `inactive`; notificar.
- Flujos alternativos:
  - A1: En pedidos históricos → marcar `inactive` y no permitir borrado físico.
  - A2: Confirmación cancelada → abortar.
- Postcondición: Producto eliminado; inventario/menús actualizados.
- Relaciones: Extiende `Mostrar Producto`, incluye notificación.

## Agrupación Funcional - Gestión Pedido

<img width="1321" height="574" alt="image" src="https://github.com/user-attachments/assets/ff6b0271-0a86-41d3-9515-d0cb69f90c55" />

### Caso Uso -  Crear Pedido

- Actor: User (cliente)
- Objetivo: Generar un pedido a partir del carrito o selección.
- Precondición: Usuario autenticado y items en carrito.
- Flujo principal:
  1. Usuario revisa carrito y procede a checkout.
  2. Verificar autenticación; si no, pedir inicio de sesión o permitir checkout invitado.
  3. Confirmar dirección y método de pago.
  4. Validar stock y calcular totales (impuestos, descuentos).
  5. Intentar cobro (crear `payment`).
  6. Si pago OK, persistir `orders` y `order_items` (snapshots), vaciar carrito y enviar notificación.
- Flujos alternativos:
  - A1: Usuario no autenticado y checkout no permitido → solicitar login.
  - A2: Stock insuficiente → notificar y ajustar carrito.
  - A3: Pago fallido → mostrar error y permitir reintento o cambio de método.
  - A4: Error de persistencia tras cobro → crear proceso de reconciliación y notificar soporte.
- Postcondición: Pedido persistido en estado inicial (pendiente).
- Relaciones: Incluye cálculo de totales y procesos de pago; requiere `Autenticar Usuario` cuando sea necesario.

### Caso Uso -  Mostrar Pedido

- Actor: User / Admin
- Objetivo: Visualizar contenido y estado de un pedido.
- Precondición: Pedido existente y permisos.
- Flujo principal:
  1. Usuario/Admin solicita ver pedido por id.
  2. Sistema verifica permisos (usuario propietario o admin).
  3. Recuperar pedido y líneas (`order_items`) y renderizar estado y trazabilidad.
- Flujos alternativos:
  - A1: Sin permisos → denegar acceso.
  - A2: Pedido no encontrado → mostrar mensaje.
- Postcondición: Pedido visible para seguimiento.
- Relaciones: Punto previo para `Modificar Pedido`, `Eliminar Pedido`.

### Caso Uso -  Modificar Pedido
- Actor: User (si permitido) / Admin
- Objetivo: Actualizar datos o estado del pedido.
- Precondición: Pedido en estado modificable; autenticación.
- Flujo principal:
  1. Usuario (si permitido) o Admin solicita edición del pedido.
  2. Verificar estado del pedido (solo en estados modificables) y permisos.
  3. Aplicar cambios permitidos (dirección, notas) y validar reglas de negocio.
  4. Persistir cambios y registrar historial.
- Flujos alternativos:
  - A1: Pedido en estado no modificable → denegar modificación.
  - A2: Cambio que afecta precio/stock → recalcular totales y solicitar confirmación.
- Postcondición: Pedido actualizado; registro de cambios.
- Relaciones: Extiende `Mostrar Pedido`, incluye validación de reglas negocio.

### Caso Uso -  Eliminar Pedido

- Actor: Admin / User (según reglas)
- Objetivo: Cancelar o borrar un pedido.
- Precondición: Pedido cancelable; autenticación; confirmación.
- Flujo principal:
  1. Solicitar cancelación o eliminación del pedido.
  2. Verificar permisos y condiciones (estado, tiempo límite).
  3. Si procede, actualizar estado a `cancelado` o eliminar según política; gestionar reembolsos si aplica.
  4. Notificar al cliente y equipo.
- Flujos alternativos:
  - A1: Pedido ya procesado/envíado → denegar cancelación o requerir intervención manual.
  - A2: Reembolso necesario → iniciar flujo de reembolso y esperar confirmación.
- Postcondición: Pedido cancelado o eliminado.
- Relaciones: Extiende `Mostrar Pedido`, incluye comprobaciones y notificaciones.

## Agrupación Funcional - Gestión Factura
<img width="1264" height="242" alt="image" src="https://github.com/user-attachments/assets/0aec6c1a-4034-41d1-8692-796127b6ec7c" />

### Caso Uso -  Crear Factura
- Actor: Admin / Sistema de facturación
- Objetivo: Generar factura vinculada a pedido.
- Precondición: Pedido confirmado y datos fiscales disponibles.
- Flujo principal:
  1. Admin/sistema solicita generación de factura para pedido confirmado.
  2. Verificar datos fiscales y calcular impuestos.
  3. Generar documento (PDF/JSON), persistir y asociar a pedido.
  4. Emitir/descargar y notificar al cliente.
- Flujos alternativos:
  - A1: Datos fiscales incompletos → solicitar corrección.
  - A2: Error en generación → marcar incidente y reintentar.
- Postcondición: Factura generada y asociada.
- Relaciones: Puede requerir `Autenticar Usuario`,  complementa con `Mostrar Factura`.

### Caso Uso -  Mostrar Factura

- Actor: Admin / User (según permisos)
- Objetivo: Visualizar o descargar factura asociada a pedido.
- Precondición: Factura generada.
- Flujo principal:
  1. Solicitar factura asociada a pedido.
  2. Verificar permisos y recuperar documento.
  3. Renderizar o descargar factura.
- Flujos alternativos:
  - A1: Factura no encontrada → mostrar mensaje.
- Postcondición: Factura disponible para consulta.

## Agrupación Funcional - Gestión Ingrediente
<img width="1272" height="465" alt="image" src="https://github.com/user-attachments/assets/00ee23b2-e241-47e0-87c4-96edf83aa6a4" />

### Caso Uso -  Crear Ingrediente

- Actor: Admin
- Objetivo: Añadir ingrediente para productos.
- Precondición: Admin autenticado.
- Flujo principal:
  1. Admin introduce nombre y opcionales (unidad, coste).
  2. Validar y persistir ingrediente.
  3. Confirmar y permitir asociación a productos.
- Flujos alternativos:
  - A1: Ingrediente ya existe → ofrecer reutilizar en lugar de crear duplicado.
- Postcondición: Ingrediente disponible.
- Relaciones: Incluye validación, requiere `Autenticar Usuario`.

### Caso Uso -  Crear Alergeno

- Actor: Admin
- Objetivo: Añadir alérgeno al catálogo.
- Precondición: Admin autenticado.
- Flujo principal:
  1. Admin abre formulario y añade nombre del alérgeno.
  2. Validar unicidad/formato.
  3. Persistir alérgeno y confirmar.
- Flujos alternativos:
  - A1: Nombre duplicado → mostrar conflicto.
- Postcondición: Alergeno disponible para asociación.
- Relaciones: Requiere `Autenticar Usuario`.

## Agrupación Funcional - Gestión Carrito
<img width="1196" height="504" alt="image" src="https://github.com/user-attachments/assets/258649bd-583b-4ad2-ac20-f257133671ec" />

### Caso Uso -  Crear Carrito

- Actor: User
- Objetivo: Iniciar sesión de compra (carrito) para agregar productos.
- Precondición: Usuario activo (anónimo o autenticado según reglas).
- Flujo principal:
  1. Usuario inicia sesión o sesión anónima crea carrito.
  2. Añadir primer ítem al carrito con cantidad y opciones.
  3. Persistir estado de carrito (session o BD) y devolver identificador.
- Flujos alternativos:
  - A1: Producto fuera de stock → impedir añadir y notificar.
- Postcondición: Carrito creado y asociado.
- Relaciones: Usado como base para `Crear Pedido`.

### Caso Uso -  Modificar Carrito

- Actor: User
- Objetivo: Añadir/quitar/ajustar cantidades de ítems.
- Precondición: Carrito existente.
- Flujo principal:
  1. Usuario solicita modificación (añadir/quitar/actualizar cantidades).
  2. Validar existencia de producto y stock.
  3. Recalcular totales y persistir cambios.
- Flujos alternativos:
  - A1: Stock insuficiente para cantidad solicitada → ajustar cantidad máxima disponible.
  - A2: Producto eliminado del catálogo → remover del carrito y notificar.
- Postcondición: Carrito actualizado.
- Relaciones: Incluye comprobación de stock y recalculo de totales.

### Caso Uso -  Mostrar Carrito

- Actor: User
- Objetivo: Revisar contenidos y totales del carrito.
- Precondición: Carrito con ítems.
- Flujo principal:
  1. Usuario solicita ver carrito.
  2. Recuperar líneas, calcular totales y mostrar desglose.
- Flujos alternativos:
  - A1: Carrito vacío → mostrar estado y sugerir productos.
- Postcondición: Usuario decide proceder a pago o editar.

### Caso Uso -  Eliminar Carrito

- Actor: User
- Objetivo: Vaciar o eliminar carrito.
- Precondición: Carrito existente; confirmación opcional.
- Flujo principal:
  1. Usuario solicita vaciado o eliminación del carrito.
  2. Confirmar acción; si confirmado, eliminar o marcar `ordered`/vacío.
  3. Notificar resultado al usuario.
- Flujos alternativos:
  - A1: Confirmación cancelada → mantener carrito.
- Postcondición: Carrito vacío o eliminado.

# Requisitos de Información
## Entidad: `users`

| Campo               | Tipo               | Obligatorio | Comentarios                        |
| ------------------- | ------------------ | ----------: | ---------------------------------- |
| username            | varchar(255)       |          Sí | Único                              |
| password            | varchar(255)       |          Sí | Hash (bcrypt/argon2)               |
| full_name           | varchar(255)       |          No | Nombre completo                    |
| email               | varchar(255)       |          Sí | Único, validar formato             |
| phone_number        | varchar(20)        |          No | Formato internacional opcional     |
| address             | varchar(255)       |          No | Dirección postal                   |
| profile_picture_url | varchar(255)       |          No | URL imagen                         |
| role_id             | role               |          Sí | Rol del usuario                    |
| allergies           | jsonb / text       |          No | Lista de alérgenos (ids o nombres) |
| created_at          | timestamp          |          Sí | Fecha creación                     |
| updated_at          | timestamp          |          No | Fecha última modificación          |

## Entidad: `role`

| Campo | Tipo         | Obligatorio | Comentarios      |
| ----- | ------------ | ----------: | ---------------- |
| name  | varchar(255) |          Sí | Ej.: admin, user |

## Entidad: `product`

| Campo       | Tipo          | Obligatorio | Comentarios                    |
| ----------- | ------------- | ----------: | ------------------------------ |
| name        | varchar(255)  |          Sí |                                |
| description | text          |          No |                                |
| image_url   | varchar(255)  |          No |                                |
| price       | numeric(10,2) |          Sí | >= 0                           |
| allergens   | jsonb / text  |          No | Derivado de `product_allergen` |
| created_at  | timestamp     |          Sí |                                |
| updated_at  | timestamp     |          No |                                |

## Entidad: `menu`

| Campo      | Tipo         | Obligatorio | Comentarios           |
| ---------- | ------------ | ----------: | --------------------- |
| name       | varchar(255) |          No | Nombre del menú/carta |
| created_at | timestamp    |          Sí |                       |
| updated_at | timestamp    |          No |                       |

## Entidad: `menu_item` (join)

| Campo               | Tipo                  | Obligatorio | Comentarios     |
| ------------------- | --------------------- | ----------: | --------------- |
| menu_id             | menu                  |          Sí |                 |
| product_id          | products              |          Sí |                 |
| discount_percentage | int                   |          No | 0-100           |
| featured            | boolean               |          No | Destacado en UI |
| created_at          | timestamp             |          Sí |                 |

## Entidad: `ingredient`

| Campo | Tipo         | Obligatorio | Comentarios |
| ----- | ------------ | ----------: | ----------- |
| name  | varchar(255) |          Sí |             |

## Entidad: `product_ingredient` (m:n)

| Campo         | Tipo                     | Obligatorio | Comentarios               |
| ------------- | ------------------------ | ----------: | ------------------------- |
| ingredient_id | ingredient               |          Sí | PK compuesta              |
| product_id    | products                 |          Sí | PK compuesta              |
| quantity      | varchar(50)              |          No | Cantidad/porción opcional |

## Entidad: `allergen`

| Campo | Tipo         | Obligatorio | Comentarios |
| ----- | ------------ | ----------: | ----------- |
| name  | varchar(255) |          Sí |             |

## Entidad: `product_allergen` (m:n)

| Campo       | Tipo                   | Obligatorio | Comentarios  |
| ----------- | ---------------------- | ----------: | ------------ |
| allergen_id | allergen               |          Sí | PK compuesta |
| product_id  | products               |          Sí | PK compuesta |

## Entidad: `orders`

| Campo            | Tipo                  | Obligatorio | Comentarios                                     |
| ---------------- | --------------------- | ----------: | ----------------------------------------------- |
| date             | timestamp             |          Sí | Fecha pedido                                    |
| user_id          | users                 |          Sí | Cliente                                         |
| items            | jsonb / order_items   |          Sí | Recomendado normalizar en `order_items`         |
| payment_id       | payment               |          No | nullable                                        |
| status           | varchar(255)          |          Sí | enum: pendiente, confirmado, enviado, cancelado |
| total_amount     | numeric(10,2)         |          Sí | Calculado (snapshot)                            |
| address_snapshot | text                  |          No | Dirección al crear pedido                       |
| created_at       | timestamp             |          Sí |                                                 |
| updated_at       | timestamp             |          No |                                                 |

## Entidad: `order_items` (recomendada)

| Campo               | Tipo                  | Obligatorio | Comentarios                             |
| ------------------- | --------------------- | ----------: | --------------------------------------- |
| order_id            | orders                |          Sí |                                         |
| product_id          | products              |          Sí |                                         |
| name_snapshot       | varchar(255)          |          Sí | Nombre al momento de la compra          |
| unit_price_snapshot | numeric(10,2)         |          Sí | Precio al momento                       |
| qty                 | int                   |          Sí | Cantidad                                |
| line_total          | numeric(10,2)         |          Sí | unit_price_snapshot \* qty - descuentos |

## Entidad: `payment`

| Campo                 | Tipo          | Obligatorio | Comentarios              |
| --------------------- | ------------- | ----------: | ------------------------ |
| payment_amount        | numeric(10,2) |          Sí |                          |
| payment_method        | varchar(255)  |          Sí | card, cash, etc.         |
| payment_status        | varchar(255)  |          Sí | pending, success, failed |
| transaction_reference | varchar(255)  |          No | Id proveedor             |
| created_at            | timestamp     |          Sí |                          |

## Entidad: `cart` (opcional)

| Campo        | Tipo                | Obligatorio | Comentarios                 |
| ------------ | ------------------- | ----------: | --------------------------- |
| user_id      | users               |          No | Nullable para anónimo       |
| items        | jsonb               |          Sí | Lista provisional de líneas |
| total_amount | numeric(10,2)       |          Sí | Calculado                   |
| status       | varchar(50)         |          Sí | active, ordered             |
| created_at   | timestamp           |          Sí |                             |

## Diagrama Conceptual
<img width="834" height="884" alt="image" src="https://github.com/user-attachments/assets/e0f4efee-a446-45e7-925e-27a6ead4ed47" />
