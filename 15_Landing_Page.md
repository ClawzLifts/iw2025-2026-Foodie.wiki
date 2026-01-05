# Página de Inicio (Landing Page)

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se utilizaron como contexto para generar esta página wiki:

* [src/main/java/com/foodie/application/ui/views/MainView.java](src/main/java/com/foodie/application/ui/views/MainView.java)

</details>

## Propósito y Alcance

Este documento describe la página de inicio **MainView**, que sirve como el punto de entrada inicial para los clientes que visitan la aplicación Foodie. La página de inicio presenta la identidad de marca del restaurante, especialidades y propuesta de valor, con una llamada a la acción (CTA) principal para comenzar el proceso de pedido.

Para información sobre la navegación del menú y la gestión del carrito que sigue a la página de inicio, ver [Compra y Checkout](%235.1.2). Para acceso al tablero administrativo, ver [Tablero de Administración](%235.2.1).

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:1-297]()

---

## Visión General

La clase `MainView` implementa la página de inicio en la ruta raíz (`""`). Es una vista basada en Vaadin que extiende `HorizontalLayout` y proporciona una experiencia de una sola página desplazable que muestra las ofertas del establecimiento y anima a los usuarios a realizar pedidos en línea.

**Características Clave:**

* **Ruta:** `@Route("")` - sirve como la raíz de la aplicación.
* **Título de Página:** "Bar Casa Manteca | Foodie".
* **Dependencia Primaria:** `EstablishmentService` para información de contacto dinámica.
* **Tipo de Layout:** Diseño de página única con desplazamiento vertical y cinco secciones distintas.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:23-33]()

---

## Arquitectura de Componentes

### Estructura de Alto Nivel

```mermaid
graph TB
    MainView["MainView<br/>(HorizontalLayout)"]
    LandingPage["VerticalLayout<br/>landingPage"]
    
    MainView --> LandingPage
    
    LandingPage --> HeroSection["Sección Hero<br/>VerticalLayout"]
    LandingPage --> AboutSection["Sección Sobre Nosotros<br/>VerticalLayout"]
    LandingPage --> SpecialtiesSection["Sección Especialidades<br/>VerticalLayout"]
    LandingPage --> WhySection["Sección Por Qué Pedir Online<br/>VerticalLayout"]
    LandingPage --> FooterSection["Sección Pie de Página<br/>VerticalLayout"]
    
    HeroSection --> H1_Title["H1: 'Bienvenido a Casa Manteca'"]
    HeroSection --> H2_Subtitle["H2: 'Tradición gaditana desde 1953'"]
    HeroSection --> OrderCTA["Botón: 'Realiza tu Pedido Online'"]
    
    AboutSection --> AboutTitle["H2: 'Nuestro Legado Gastronómico'"]
    AboutSection --> AboutText["Párrafo: Historia del restaurante"]
    
    SpecialtiesSection --> SpecTitle["H2: 'Nuestras Especialidades'"]
    SpecialtiesSection --> SpecGrid["HorizontalLayout: Grid"]
    
    SpecGrid --> Specialty1["createSpecialtyCard<br/>Montaditos de Atún"]
    SpecGrid --> Specialty2["createSpecialtyCard<br/>Jamón Ibérico"]
    SpecGrid --> Specialty3["createSpecialtyCard<br/>Conservas Gourmet"]
    
    WhySection --> WhyTitle["H2: '¿Por qué Pedir Online?'"]
    WhySection --> BenefitsGrid["HorizontalLayout: Grid"]
    
    BenefitsGrid --> Benefit1["createBenefitCard<br/>Comodidad"]
    BenefitsGrid --> Benefit2["createBenefitCard<br/>Entrega Rápida"]
    BenefitsGrid --> Benefit3["createBenefitCard<br/>Pago Seguro"]
    BenefitsGrid --> Benefit4["createBenefitCard<br/>Calidad Garantizada"]
    
    FooterSection --> FooterTitle["H3: 'Información de Contacto'"]
    FooterSection --> Address["Párrafo: Dirección desde EstablishmentService"]
    FooterSection --> Phone["Párrafo: Teléfono desde EstablishmentService"]

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:35-219]()

---

## Desglose de Secciones

### Sección Hero

La sección hero ocupa los 400px superiores del viewport y sirve como el ancla visual principal para la página de inicio.

| Elemento | Tipo Componente | Contenido | Clases de Estilo |
| --- | --- | --- | --- |
| Título | `H1` | "Bienvenido a Casa Manteca" | `FontSize.XXXLARGE`, `FontWeight.BOLD` |
| Subtítulo | `H2` | "Tradición gaditana desde 1953" | `FontSize.LARGE`, `FontWeight.LIGHT`, `TextColor.SECONDARY` |
| Botón CTA | `Button` | "Realiza tu Pedido Online" con icono de carrito | `ButtonVariant.LUMO_PRIMARY`, `ButtonVariant.LUMO_LARGE` |

**Comportamiento de Navegación:**
El botón CTA navega a la vista del menú usando la ruta `"foodmenu"`:

```java
orderCTAButton.addClickListener(e -> getUI().ifPresent(ui -> ui.navigate("foodmenu")));

```

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:36-67]()

---

### Sección Sobre Nosotros (About Section)

Presenta la narrativa de marca del restaurante y el contexto histórico.

**Estructura de Contenido:**

* **Título:** "Nuestro Legado Gastronómico".
* **Descripción:** Un párrafo de 90 palabras describiendo los más de 70 años de historia de Casa Manteca, especialidades y propuesta de valor de pedidos en línea.

El contenido del texto enfatiza:

* Herencia: "más de 70 años de historia".
* Ofertas principales: "montaditos de atún, jamón ibérico y conservas gourmet".
* Posicionamiento de marca: Gastronomía tradicional de Cádiz con conveniencia moderna.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:69-97]()

---

### Sección de Especialidades

Muestra tres categorías de productos insignia usando un diseño de cuadrícula basado en tarjetas.

```mermaid
graph LR
    SpecSection["Sección Especialidades"]
    Grid["HorizontalLayout<br/>FlexWrap.WRAP"]
    
    SpecSection --> Grid
    
    Grid --> Card1["Tarjeta Especialidad 1"]
    Grid --> Card2["Tarjeta Especialidad 2"]
    Grid --> Card3["Tarjeta Especialidad 3"]
    
    Card1 --> Icon1["VaadinIcon.SPOON"]
    Card1 --> Title1["'Montaditos de Atún'"]
    Card1 --> Desc1["Texto descripción"]
    
    Card2 --> Icon2["VaadinIcon.CUTLERY"]
    Card2 --> Title2["'Jamón Ibérico'"]
    Card2 --> Desc2["Texto descripción"]
    
    Card3 --> Icon3["VaadinIcon.PACKAGE"]
    Card3 --> Title3["'Conservas Gourmet'"]
    Card3 --> Desc3["Texto descripción"]

```

**Estructura de Tarjeta (método createSpecialtyCard):**

Cada tarjeta de especialidad es un `VerticalLayout` con:

* **Icono:** Icono coloreado grande (enum VaadinIcon).
* **Título:** Encabezado H3.
* **Descripción:** Div con texto secundario.
* **Dimensiones:** Ancho máximo 280px.
* **Estilo:** Esquinas redondeadas, sombra paralela, alineación centrada.

| Especialidad | Icono | Título | Descripción |
| --- | --- | --- | --- |
| 1 | `SPOON` | Montaditos de Atún | "Nuestro emblema. Atún de la mejor calidad..." |
| 2 | `CUTLERY` | Jamón Ibérico | "Jamón de pata negra de máxima calidad..." |
| 3 | `PACKAGE` | Conservas Gourmet | "Selección de conservas artesanales..." |

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:99-146](), [src/main/java/com/foodie/application/ui/views/MainView.java:221-258]()

---

### Sección Por Qué Pedir Online

Muestra cuatro tarjetas de beneficios explicando la propuesta de valor de ordenar en línea.

**Cuadrícula de Beneficios:**

El método `createBenefitCard` genera tarjetas más pequeñas (ancho máximo 200px) con iconos coloreados de éxito:

| Beneficio | Icono | Título | Descripción |
| --- | --- | --- | --- |
| 1 | `CLOCK` | Comodidad | "Pide desde casa en cualquier momento" |
| 2 | `TRUCK` | Entrega Rápida | "Recibe tu pedido en poco tiempo" |
| 3 | `CREDIT_CARD` | Pago Seguro | "Múltiples opciones de pago disponibles" |
| 4 | `STAR` | Calidad Garantizada | "Los mismos productos premium de siempre" |

**Diferencias de Estilo con Tarjetas de Especialidad:**

* Color de icono: `TextColor.SUCCESS` (vs. `TextColor.PRIMARY` para especialidades).
* Ancho de tarjeta: 200px (vs. 280px para especialidades).
* Set de iconos: Orientado a servicio (reloj, camión, tarjeta, estrella) vs. orientado a producto (cuchara, cubiertos, paquete).

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:148-179](), [src/main/java/com/foodie/application/ui/views/MainView.java:260-296]()

---

## Integración de Servicios

### Dependencia EstablishmentService

El constructor de `MainView` recibe una instancia de `EstablishmentService` vía inyección de dependencias, lo cual proporciona metadatos del establecimiento para la sección del pie de página.

```mermaid
graph LR
    Spring["Contenedor Spring"]
    EstService["EstablishmentService"]
    MainView["Constructor MainView"]
    Establishment["Entidad Establishment"]
    Footer["Sección Pie de Página"]
    
    Spring -->|"@Inject"| MainView
    MainView -->|"dependencia"| EstService
    EstService -->|"getEstablishment()"| Establishment
    Establishment -->|"address, phone"| Footer

```

**Flujo de Datos:**

1. **Invocación del Servicio:** [src/main/java/com/foodie/application/ui/views/MainView.java:198]()
```java
var establishment = establishmentService.getEstablishment();

```


2. **Visualización de Dirección:** [src/main/java/com/foodie/application/ui/views/MainView.java:200-202]()
* Muestra la dirección del establecimiento con fallback: `"Dirección no disponible"`.


3. **Visualización de Teléfono:** [src/main/java/com/foodie/application/ui/views/MainView.java:204-206]()
* Muestra el teléfono del establecimiento con fallback: `"Teléfono no disponible"`.



**Seguridad contra Nulos (Null Safety):**
Tanto los campos de dirección como de teléfono usan operadores ternarios para proporcionar texto predeterminado cuando los datos del establecimiento son nulos, previniendo `NullPointerException` durante el renderizado.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:27-33](), [src/main/java/com/foodie/application/ui/views/MainView.java:197-208]()

---

## Navegación y Flujo de Usuario

### Punto de Entrada del Viaje del Cliente

La página de inicio sirve como el primer punto de contacto en el viaje del cliente y proporciona una única acción de navegación primaria.

```mermaid
flowchart TD
    Browser["Usuario abre<br/>raíz de aplicación"]
    Route["@Route('')"]
    MainView["MainView renderiza"]
    Hero["Sección Hero muestra"]
    CTA["Usuario hace clic<br/>'Realiza tu Pedido Online'"]
    Navigate["ui.navigate('foodmenu')"]
    MenuView["MenuView<br/>(Navegación productos)"]
    
    Browser --> Route
    Route --> MainView
    MainView --> Hero
    Hero --> CTA
    CTA --> Navigate
    Navigate --> MenuView
    
    MainView --> Scroll["Usuario desplaza<br/>para ver secciones"]
    Scroll --> About["Lee sección Sobre Nosotros"]
    Scroll --> Specialties["Ve Especialidades"]
    Scroll --> Benefits["Entiende Beneficios"]
    Scroll --> Footer["Ve Info Contacto"]

```

**Lógica de Navegación del Botón CTA:**

El listener de clic del botón usa la API de navegación programática de Vaadin:

[src/main/java/com/foodie/application/ui/views/MainView.java:64]()

```java
orderCTAButton.addClickListener(e -> getUI().ifPresent(ui -> ui.navigate("foodmenu")));

```

Este patrón:

1. Recupera la instancia opcional de `UI`.
2. Si está presente, navega a la ruta llamada `"foodmenu"` (corresponde a `MenuView`).
3. Dispara la sincronización cliente-servidor de Vaadin para actualizar la vista del navegador.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:62-65]()

---

## Sistema de Estilo y Diseño

### Clases de Utilidad Lumo

`MainView` utiliza extensivamente las clases de utilidad del sistema de diseño Lumo de Vaadin para un estilo consistente sin CSS personalizado.

**Patrones Comunes:**

| Categoría | Clases Usadas | Propósito |
| --- | --- | --- |
| Relleno (Padding) | `Padding.XLARGE`, `Padding.LARGE`, `Padding.NONE` | Espaciado de sección |
| Fondo | `Background.PRIMARY_10`, `Background.CONTRAST_5`, `Background.CONTRAST_10` | Diferenciación de sección |
| Alineación Texto | `TextAlignment.CENTER` | Presentación de contenido centrado |
| Tamaño Fuente | `FontSize.XXXLARGE`, `FontSize.XXLARGE`, `FontSize.LARGE` | Jerarquía tipográfica |
| Peso Fuente | `FontWeight.BOLD`, `FontWeight.LIGHT` | Énfasis de texto |
| Color Texto | `TextColor.SECONDARY`, `TextColor.PRIMARY`, `TextColor.SUCCESS` | Coloración semántica |
| Layout | `FlexWrap.WRAP`, `JustifyContent.CENTER` | Comportamiento de cuadrícula responsiva |

**Jerarquía de Fondo de Sección:**

* **Hero:** `Background.PRIMARY_10` (color primario claro).
* **Sobre Nosotros:** Fondo por defecto.
* **Especialidades:** `Background.CONTRAST_5` (gris claro).
* **Por Qué Pedir:** Fondo por defecto.
* **Pie de Página:** `Background.CONTRAST_10` (gris medio).

Este patrón alternante crea separación visual entre secciones sin bordes explícitos.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:38-42](), [src/main/java/com/foodie/application/ui/views/MainView.java:71-74](), [src/main/java/com/foodie/application/ui/views/MainView.java:101-105]()

---

## Composición del Layout

### Comportamiento de Cuadrícula Responsiva

Tanto la sección de especialidades como la de beneficios usan `HorizontalLayout` con ajuste de línea (wrapping) habilitado para soportar visualización responsiva a través de tamaños de viewport.

**Configuración de Cuadrícula:**

[src/main/java/com/foodie/application/ui/views/MainView.java:116-122]()

```java
HorizontalLayout specialtiesGrid = new HorizontalLayout();
specialtiesGrid.addClassNames(
    LumoUtility.JustifyContent.CENTER,
    LumoUtility.FlexWrap.WRAP,
    LumoUtility.Gap.LARGE
);
specialtiesGrid.setWidthFull();

```

**Comportamiento Responsivo:**

* **Escritorio:** Las tarjetas se muestran en una fila horizontal con espacios grandes.
* **Móvil:** Las tarjetas se envuelven a una pila vertical cuando el viewport se estrecha.
* **Restricción de Ancho:** Tarjetas de especialidad máx 280px, tarjetas de beneficio máx 200px.

### Jerarquía de Contenedores

```mermaid
graph TB
    MainView["MainView<br/>HorizontalLayout"]
    LandingPage["landingPage<br/>VerticalLayout<br/>Ancho: Full<br/>Padding: Ninguno<br/>Espaciado: falso"]
    
    MainView --> LandingPage
    
    LandingPage --> Sections["5 VerticalLayouts de Sección"]
    
    Sections --> Section1["Ancho: Full<br/>Padding: XLARGE<br/>Centrado"]
    Sections --> Section2["Ancho: Full<br/>Padding: XLARGE<br/>Centrado"]
    Sections --> Section3["Ancho: Full<br/>Padding: XLARGE<br/>Centrado<br/>Fondo: CONTRAST_5"]
    Sections --> Section4["Ancho: Full<br/>Padding: XLARGE<br/>Centrado"]
    Sections --> Section5["Ancho: Full<br/>Padding: LARGE<br/>Centrado<br/>Fondo: CONTRAST_10"]

```

**Propiedades Clave de Layout:**

* **Sin espaciado entre secciones:** `setSpacing(false)` crea un flujo visual continuo.
* **Cumplimiento de ancho completo:** Todas las secciones usan `setWidthFull()` para diseño de borde a borde.
* **Padding consistente:** Padding grande (XLARGE) en todas las secciones excepto pie de página (LARGE).
* **Alineación centrada:** Todo el contenido centrado horizontalmente vía `setAlignItems(FlexComponent.Alignment.CENTER)`.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:211-219]()

---

## Detalles de Implementación Técnica

### Constructor e Inicialización

`MainView` sigue un patrón de inicialización basado en constructor:

[src/main/java/com/foodie/application/ui/views/MainView.java:29-33]()

```java
public MainView(EstablishmentService establishmentService) {
    this.establishmentService = establishmentService;
    VerticalLayout landingPage = createLandingPage();
    add(landingPage);
}

```

**Secuencia de Inicialización:**

1. **Inyección de Dependencias:** Spring inyecta `EstablishmentService`.
2. **Asignación de Campo:** Servicio almacenado como campo de instancia.
3. **Construcción de Página:** `createLandingPage()` construye todo el árbol de componentes.
4. **Adición de Componente:** Layout completado añadido al contenedor `MainView`.

### Métodos de Fábrica de Componentes

Dos métodos de fábrica privados generan componentes de tarjeta reutilizables:

**createSpecialtyCard:**

* Parámetros: `VaadinIcon icon`, `String title`, `String description`.
* Retorna: `VerticalLayout` configurado con icono, título y descripción.
* Ancho Máx: 280px.
* Color Icono: Primario.

**createBenefitCard:**

* Parámetros: `VaadinIcon icon`, `String title`, `String description`.
* Retorna: `VerticalLayout` configurado con icono, título y descripción.
* Ancho Máx: 200px.
* Color Icono: Éxito.

Ambos métodos encapsulan la lógica de creación de tarjetas, promoviendo la reutilización de código y manteniendo un estilo consistente a través de elementos de UI similares.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:221-258](), [src/main/java/com/foodie/application/ui/views/MainView.java:260-296]()

---

## Estrategia de Contenido Estático

### Contenido Hardcoded vs. Dinámico

La página de inicio utiliza una **estrategia de contenido híbrida**:

**Contenido Estático (Hardcoded en Java):**

* Título y subtítulo Hero.
* Texto de sección Sobre Nosotros.
* Descripciones de especialidades (3 ítems).
* Descripciones de beneficios (4 ítems).
* Encabezados de sección.

**Contenido Dinámico (Impulsado por Servicio):**

* Dirección pie de página: Recuperada de `EstablishmentService.getEstablishment().getAddress()`.
* Teléfono pie de página: Recuperado de `EstablishmentService.getEstablishment().getPhone()`.

**Justificación:**

* El contenido de marketing (especialidades, beneficios) permanece estable y se beneficia de la verificación en tiempo de compilación.
* La información de contacto puede cambiar y se gestiona centralmente en la entidad `Establishment`.
* Este enfoque evita la sobreingeniería mientras mantiene la flexibilidad para datos críticos del negocio.

**Fuentes:** [src/main/java/com/foodie/application/ui/views/MainView.java:85-89](), [src/main/java/com/foodie/application/ui/views/MainView.java:197-208]()