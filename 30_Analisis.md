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
- Flujo principal: Validar credenciales → Crear sesión o mostrar error.
- Postcondición: Sesión iniciada o mensaje de fallo.
- Relaciones: Caso reutilizado por operaciones administrativas y de pedido; aparece como `<<include>>` en la mayoría de operaciones protegidas.

### Caso de Uso - Crear Usuario
- Actor: Usuario de nuevo ingreso de la aplicación o Admin
- Objetivo: Registrar un nuevo usuario en el sistema.
- Precondición: El admin debe de estar autenticado en el sistema.
- Flujo: Introducir datos → Validar → Persistir usuario → Notificar resultado.
- Postcondición: Usuario almacenado y disponible.
- Relaciones: Incluye validación y notificación, requiere Autenticar Usuario.

### Caso de Uso - Mostrar Usuario

- Actor: Admin / Usuario
- Objetivo: Presentar datos del usuario seleccionado.
- Precondición: Usuario/Admin autenticado y usuario seleccionado.
- Flujo principal: Recuperar datos → Renderizar vista de detalle.
- Postcondición: Datos visibles para revisión.
- Relaciones: Punto previo para `Modificar Usuario` y `Eliminar Usuario`.

### Caso de Uso - Modificar Usuario
- Actor: Admin / Usuario
- Objetivo: Actualizar atributos del usuario.
- Precondición: Autenticación y usuario cargado.
- Flujo principal: Editar campos → Validar → Persistir → Confirmar.
- Postcondición: Usuario actualizado.
- Relaciones: Extiende/usa `Mostrar Usuario`, incluye validación.

### Caso de Uso - Eliminar Usuario

- Actor: Admin (o el propio usuario con confirmación)
- Objetivo: Eliminar cuenta y datos asociados.
- Precondición: Autenticación y confirmación explícita.
- Flujo principal: Solicitar eliminación → Confirmar irreversible → Borrar datos → Cerrar sesión (si aplica).
- Postcondición: Cuenta eliminada.
- Relaciones: Extiende `Mostrar Usuario`, incluye notificación y cierre de sesión.

## Agrupación Funcional - Gestión Menú
<img width="1556" height="562" alt="image" src="https://github.com/user-attachments/assets/f9f99956-b64f-4952-b4eb-21d7b40bda5e" />

### Caso Uso -  Crear Menú

- Actor: Admin
- Objetivo: Añadir un menú o carta.
- Precondición: Admin autenticado.
- Flujo principal: Definir metadatos y asociar ítems → Validar → Persistir.
- Postcondición: Menú disponible.
- Relaciones: Requiere `Autenticar Usuario`.

### Caso Uso -  Mostrar Menú

- Actor: Admin / Usuario
- Objetivo: Visualizar menú o lista de menús.
- Precondición: Menús existentes.
- Flujo principal: Solicitar lista → Recuperar → Renderizar.
- Postcondición: Menú mostrado; punto de entrada para editar/eliminar o crear pedido.
- Relaciones: Usado por `Modificar Menu`, `Eliminar Menu`, requieren `Autenticar Usuario`.

### Caso Uso -  Modificar Menú

- Actor: Admin
- Objetivo: Cambiar contenidos o configuración del menú.
- Precondición: Admin autenticado y menú seleccionado.
- Flujo principal: Editar → Validar → Persistir → Confirmar.
- Postcondición: Menú actualizado.
- Relaciones: Extiende `Mostrar Menú`, requieren validación.

### Caso Uso - Eliminar Menú

- Actor: Admin
- Objetivo: Quitar un menú del sistema.
- Precondición: Admin autenticado; confirmación.
- Flujo principal: Seleccionar → Confirmar → Eliminar → Notificar.
- Postcondición: Menú borrado; asociaciones de ítems actualizadas.
- Relaciones: Extiende `Mostrar Menú`, requieren notificación.

## Agrupación Funcional - Gestión Producto
<img width="1384" height="565" alt="image" src="https://github.com/user-attachments/assets/2bf3c291-2814-48ae-95bc-89f19355744f" />

### Caso Uso -  Crear Producto

- Actor: Admin
- Objetivo: Añadir un producto al catálogo.
- Precondición: Admin autenticado.
- Flujo principal: Proveer nombre/ingredientes/alérgenos/precio → Validar → Persistir.
- Postcondición: Producto disponible en menús.
- Relaciones: Requiere `Autenticar Usuario`, incluye gestión de ingredientes/alérgenos.

### Caso Uso -  Mostrar Producto

- Actor: Admin / Usuario
- Objetivo: Ver detalle del producto (ingredientes, alérgenos, precio).
- Precondición: Producto existente.
- Flujo principal: Recuperar detalle → Mostrar ficha.
- Postcondición: Información visible; permite edición o eliminación si hay permisos.
- Relaciones: Usado por `Modificar Producto`, `Eliminar Producto`.

### Caso Uso -  Modificar Producto

- Actor: Admin
- Objetivo: Actualizar atributos del producto.
- Precondición: Admin autenticado; producto cargado.
- Flujo principal: Editar → Validar → Persistir → Confirmar.
- Postcondición: Producto actualizado.
- Relaciones: Extiende `Mostrar Producto`, incluye validación.

### Caso Uso -  Eliminar Producto

- Actor: Admin
- Objetivo: Eliminar ítem del catálogo.
- Precondición: Admin autenticado; confirmación.
- Flujo principal: Seleccionar → Confirmar → Eliminar → Notificar.
- Postcondición: Producto eliminado; inventario/menús actualizados.
- Relaciones: Extiende `Mostrar Producto`, incluye notificación.

## Agrupación Funcional - Gestión Pedido

<img width="1321" height="574" alt="image" src="https://github.com/user-attachments/assets/ff6b0271-0a86-41d3-9515-d0cb69f90c55" />

### Caso Uso -  Crear Pedido

- Actor: User (cliente)
- Objetivo: Generar un pedido a partir del carrito o selección.
- Precondición: Usuario autenticado y items en carrito.
- Flujo principal: Revisar carrito → Confirmar dirección y pago → Crear pedido → Notificar.
- Postcondición: Pedido persistido en estado inicial (pendiente).
- Relaciones: Incluye cálculo de totales y procesos de pago; requiere `Autenticar Usuario` cuando sea necesario.

### Caso Uso -  Mostrar Pedido

- Actor: User / Admin
- Objetivo: Visualizar contenido y estado de un pedido.
- Precondición: Pedido existente y permisos.
- Flujo principal: Solicitar detalle → Recuperar → Mostrar líneas y estado.
- Postcondición: Pedido visible para seguimiento.
- Relaciones: Punto previo para `Modificar Pedido`, `Eliminar Pedido`.

### Caso Uso -  Modificar Pedido

- Actor: User (si permitido) / Admin
- Objetivo: Actualizar datos o estado del pedido.
- Precondición: Pedido en estado modificable; autenticación.
- Flujo principal: Editar campos permitidos → Validar reglas → Persistir.
- Postcondición: Pedido actualizado; registro de cambios.
- Relaciones: Extiende `Mostrar Pedido`, incluye validación de reglas negocio.

### Caso Uso -  Eliminar Pedido

- Actor: Admin / User (según reglas)
- Objetivo: Cancelar o borrar un pedido.
- Precondición: Pedido cancelable; autenticación; confirmación.
- Flujo principal: Solicitar cancelación → Confirmar → Actualizar estado/eliminar → Notificar.
- Postcondición: Pedido cancelado o eliminado.
- Relaciones: Extiende `Mostrar Pedido`, incluye comprobaciones y notificaciones.

## Agrupación Funcional - Gestión Factura
<img width="1264" height="242" alt="image" src="https://github.com/user-attachments/assets/0aec6c1a-4034-41d1-8692-796127b6ec7c" />

### Caso Uso -  Crear Factura

- Actor: Admin / Sistema de facturación
- Objetivo: Generar factura vinculada a pedido.
- Precondición: Pedido confirmado y datos fiscales disponibles.
- Flujo principal: Tomar pedido → Calcular totales e impuestos → Generar documento → Persistir/emitir.
- Postcondición: Factura generada y asociada.
- Relaciones: Puede requerir `Autenticar Usuario`,  complementa con `Mostrar Factura`.

### Caso Uso -  Mostrar Factura

- Actor: Admin / User (según permisos)
- Objetivo: Visualizar o descargar factura asociada a pedido.
- Precondición: Factura generada.
- Flujo principal: Recuperar documento → Renderizar/descargar.
- Postcondición: Factura disponible para consulta.

## Agrupación Funcional - Gestión Ingrediente
<img width="1272" height="465" alt="image" src="https://github.com/user-attachments/assets/00ee23b2-e241-47e0-87c4-96edf83aa6a4" />

### Caso Uso -  Crear Ingrediente

- Actor: Admin
- Objetivo: Añadir ingrediente para productos.
- Precondición: Admin autenticado.
- Flujo principal: Definir ingrediente → Validar → Persistir → Asociar.
- Postcondición: Ingrediente disponible.
- Relaciones: Incluye validación, requiere `Autenticar Usuario`.

### Caso Uso -  Crear Alergeno

- Actor: Admin
- Objetivo: Añadir alérgeno al catálogo.
- Precondición: Admin autenticado.
- Flujo principal: Introducir nombre → Validar → Persistir.
- Postcondición: Alergeno disponible para asociación.
- Relaciones: Requiere `Autenticar Usuario`.

## Agrupación Funcional - Gestión Carrito
<img width="1196" height="504" alt="image" src="https://github.com/user-attachments/assets/258649bd-583b-4ad2-ac20-f257133671ec" />

### Caso Uso -  Crear Carrito

- Actor: User
- Objetivo: Iniciar sesión de compra (carrito) para agregar productos.
- Precondición: Usuario activo (anónimo o autenticado según reglas).
- Flujo principal: Inicializar carrito → Añadir primer ítem → Guardar estado.
- Postcondición: Carrito creado y asociado.
- Relaciones: Usado como base para `Crear Pedido`.

### Caso Uso -  Modificar Carrito

- Actor: User
- Objetivo: Añadir/quitar/ajustar cantidades de ítems.
- Precondición: Carrito existente.
- Flujo principal: Seleccionar ítem → Ajustar cantidad/opciones → Recalcular totales → Guardar.
- Postcondición: Carrito actualizado.
- Relaciones: Incluye comprobación de stock y recalculo de totales.

### Caso Uso -  Mostrar Carrito

- Actor: User
- Objetivo: Revisar contenidos y totales del carrito.
- Precondición: Carrito con ítems.
- Flujo principal: Recuperar estado → Presentar lista y totales.
- Postcondición: Usuario decide proceder a pago o editar.

### Caso Uso -  Eliminar Carrito

- Actor: User
- Objetivo: Vaciar o eliminar carrito.
- Precondición: Carrito existente; confirmación opcional.
- Flujo principal: Solicitar vaciado → Confirmar → Eliminar contenido → Notificar.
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
