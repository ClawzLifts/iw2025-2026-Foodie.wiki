# Spring Security 

### Dependencias Maven

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>com.vaadin</groupId>
    <artifactId>vaadin-spring-boot-starter</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>

```

## Arquitectura de Seguridad

```
┌─────────────────────────────────────────────┐
│         Capa de Presentación (Vaadin)       │
│  ┌─────────────┐  ┌─────────────────────┐  │
│  │  LoginView  │  │ AccessControlInit   │  │
│  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────┐
│           Capa de Seguridad                 │
│  ┌──────────────────────────────────────┐  │
│  │       SecurityConfig                  │  │
│  │  - VaadinWebSecurity                  │  │
│  │  - HttpSecurity Configuration         │  │
│  └──────────────────────────────────────┘  │
│  ┌──────────────────────────────────────┐  │
│  │       AuthService                     │  │
│  │  - UserDetailsService                 │  │
│  │  - User Authentication                │  │
│  └──────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────┐
│        Capa de Persistencia                 │
│  ┌──────────────┐  ┌──────────────┐        │
│  │ UserRepository│  │ RoleService  │        │
│  └──────────────┘  └──────────────┘        │
└─────────────────────────────────────────────┘

```

---

## Componentes Principales

### 1. SecurityConfig

**Ubicación**: `com.foodie.application.security.SecurityConfig`

Clase central de configuración que extiende `VaadinWebSecurity` y define toda la configuración de seguridad de la aplicación.

#### Responsabilidades:

* Configuración de rutas públicas y protegidas.
* Definición de la vista de login.
* Configuración de logout.
* Gestión de access denied handlers.
* Configuración de success handlers personalizados.
* Registro de beans de seguridad.

#### Código Destacado:

```java
@EnableWebSecurity
@Configuration
public class SecurityConfig extends VaadinWebSecurity {

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        // Configurar recursos públicos
        http.authorizeHttpRequests(auth -> auth
            .requestMatchers(new AntPathRequestMatcher("/")).permitAll()
            .requestMatchers(new AntPathRequestMatcher("/main")).permitAll()
            .requestMatchers(new AntPathRequestMatcher("/images/**")).permitAll()
            .requestMatchers(new AntPathRequestMatcher("/image/**")).permitAll()
            .requestMatchers(new AntPathRequestMatcher("/icons/**")).permitAll()
        );

        // Configuración base de Vaadin
        super.configure(http);

        // Vista de login
        setLoginView(http, "/login");

        // Manejador de acceso denegado
        http.exceptionHandling(exception -> exception
            .accessDeniedHandler(customAccessDeniedHandler)
        );

        // Configuración de logout
        http.logout(logout -> logout
            .logoutUrl("/logout")
            .logoutSuccessUrl("/")
            .invalidateHttpSession(true)
            .deleteCookies("JSESSIONID")
            .permitAll()
        );

        // Success handler personalizado
        http.formLogin(form -> form
            .successHandler(authenticationSuccessHandler())
        );
    }
}

```

#### Beans Registrados:

1. **PasswordEncoder**: BCryptPasswordEncoder para hash de contraseñas.
2. **DaoAuthenticationProvider**: Proveedor de autenticación basado en DAO.
3. **AuthenticationManager**: Gestor de autenticación.
4. **AuthenticationSuccessHandler**: Redirección basada en roles tras login exitoso.

---

### 2. AuthService

**Ubicación**: `com.foodie.application.security.AuthService`

Servicio que implementa `UserDetailsService` para la autenticación de usuarios.

#### Responsabilidades:

* Cargar detalles del usuario desde la base de datos.
* Registro de nuevos usuarios.
* Codificación de contraseñas.
* Asignación de roles.

#### Implementación de UserDetailsService:

```java
@Service
public class AuthService implements UserDetailsService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final RoleService roleService;

    @Override
    public UserDetails loadUserByUsername(String username)
            throws UsernameNotFoundException {
        User user = userRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException("Usuario no encontrado"));

        // Asegurar prefijo ROLE_
        String roleName = user.getRole().getName().toUpperCase();
        if (!roleName.startsWith("ROLE_")) {
            roleName = "ROLE_" + roleName;
        }

        // Construir UserDetails de Spring Security
        return org.springframework.security.core.userdetails.User.builder()
                .username(user.getUsername())
                .password(user.getPassword())
                .authorities(roleName)
                .build();
    }

    public User registerUser(String username, String password, String email, String role) {
        User newUser = User.builder()
                .username(username)
                .password(passwordEncoder.encode(password))
                .email(email)
                .role(roleService.findOrCreateRole(role.toUpperCase()))
                .build();

        return userRepository.save(newUser);
    }
}

```

**Características Importantes**:

* Validación automática del prefijo `ROLE_` para compatibilidad con Spring Security.
* Uso de builder pattern para construcción de entidades.
* Integración con `PasswordEncoder` para seguridad de contraseñas.

---

### 3. CustomAccessDeniedHandler

**Ubicación**: `com.foodie.application.security.CustomAccessDeniedHandler`

Manejador personalizado para casos de acceso denegado.

#### Funcionalidad:

```java
@Component
public class CustomAccessDeniedHandler implements AccessDeniedHandler {

    @Override
    public void handle(HttpServletRequest request,
                      HttpServletResponse response,
                      AccessDeniedException accessDeniedException)
                      throws IOException, ServletException {

        // Redirigir intentos de acceso a /admin sin permisos
        if (request.getRequestURI().contains("/admin")) {
            response.sendRedirect("/foodmenu");
        } else {
            // Para otras peticiones, devolver 403
            response.sendError(HttpServletResponse.SC_FORBIDDEN, "Acceso denegado");
        }
    }
}

```

**Ventajas**:

* Experiencia de usuario mejorada (redirección vs error genérico).
* Control granular de respuestas de acceso denegado.
* Integración con el flujo de navegación de Vaadin.

---

### 4. AccessControlInitListener

**Ubicación**: `com.foodie.application.security.AccessControlInitListener`

Listener de Vaadin que intercepta la navegación para controlar el acceso a las vistas.

#### Responsabilidades:

* Interceptar eventos de navegación.
* Validar autenticación del usuario.
* Verificar permisos basados en anotaciones (`@RolesAllowed`, `@PermitAll`, etc.).
* Redirigir a vistas apropiadas según el resultado.

#### Flujo de Control:

```java
@Component
public class AccessControlInitListener implements VaadinServiceInitListener {

    private final AccessAnnotationChecker accessChecker = new AccessAnnotationChecker();

    @Override
    public void serviceInit(ServiceInitEvent initEvent) {
        initEvent.getSource().addUIInitListener(uiInitEvent -> {
            uiInitEvent.getUI().addBeforeEnterListener(this::beforeEnter);
        });
    }

    private void beforeEnter(BeforeEnterEvent event) {
        Class<?> navigationTarget = event.getNavigationTarget();

        // Permitir acceso público
        if (LoginView.class.equals(navigationTarget) ||
            MainView.class.equals(navigationTarget)) {
            return;
        }

        // Verificar autenticación
        if (!isUserLoggedIn()) {
            event.rerouteTo(LoginView.class);
            return;
        }

        // Verificar permisos
        if (!accessChecker.hasAccess(navigationTarget, getCurrentUser(), this::hasRole)) {
            event.forwardTo("foodmenu");
        }
    }
}

```

**Métodos Auxiliares**:

* `isUserLoggedIn()`: Verifica si hay un usuario autenticado.
* `getCurrentUser()`: Obtiene el objeto Authentication actual.
* `hasRole(String role)`: Verifica si el usuario tiene un rol específico.

---

## Flujo de Autenticación

### Diagrama de Flujo Completo

```
┌─────────────────┐
│   Usuario       │
│  accede /login  │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────┐
│         LoginView (Vaadin)                  │
│  - LoginForm con I18n en español            │
│  - Acción: "/login" (endpoint de Spring)    │
└────────┬────────────────────────────────────┘
         │ Envía credenciales
         ▼
┌─────────────────────────────────────────────┐
│   Spring Security Filter Chain              │
│  - UsernamePasswordAuthenticationFilter     │
└────────┬────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────┐
│      AuthenticationManager                  │
│  - DaoAuthenticationProvider                │
└────────┬────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────┐
│        AuthService.loadUserByUsername()     │
│  1. Busca usuario en UserRepository         │
│  2. Valida existencia                       │
│  3. Construye UserDetails con rol           │
└────────┬────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────┐
│      PasswordEncoder.matches()              │
│  - Compara hash BCrypt                      │
└────────┬────────────────────────────────────┘
         │
    ┌────┴────┐
    │         │
Éxito      Fallo
    │         │
    ▼         ▼
┌───────┐  ┌──────────────┐
│Success│  │ LoginView    │
│Handler│  │ con error    │
└───┬───┘  └──────────────┘
    │
    ▼
Verificar rol
    │
┌───┴────────┐
│            │
ADMIN       USER
│            │
▼            ▼
/admin    /foodmenu

```

### Pasos Detallados

1. **Presentación de Credenciales**
* Usuario accede a `/login`.
* Introduce username y password en `LoginForm`.
* Form realiza POST a `/login` (endpoint de Spring Security).


2. **Procesamiento en Filter Chain**
* `UsernamePasswordAuthenticationFilter` intercepta la petición.
* Extrae credenciales y crea `UsernamePasswordAuthenticationToken`.
* Delega al `AuthenticationManager`.


3. **Autenticación**
* `DaoAuthenticationProvider` usa `AuthService.loadUserByUsername()`.
* Se recupera el usuario de la base de datos.
* Se valida la existencia del usuario.
* Se construye `UserDetails` con roles.


4. **Validación de Contraseña**
* `BCryptPasswordEncoder` compara hashes.
* Si coincide → autenticación exitosa.
* Si no → lanza `BadCredentialsException`.


5. **Post-Autenticación**
* En caso de éxito: `AuthenticationSuccessHandler` personalizado.
* Redirección basada en rol:
* `ROLE_ADMIN` → `/admin`.
* `ROLE_USER` → `/foodmenu`.


* En caso de fallo: redirección a `/login?error`.



---

## Gestión de Autorización

### Niveles de Autorización

El sistema implementa autorización en tres niveles:

#### 1. Nivel de Configuración HTTP (SecurityConfig)

```java
http.authorizeHttpRequests(auth -> auth
    .requestMatchers(new AntPathRequestMatcher("/")).permitAll()
    .requestMatchers(new AntPathRequestMatcher("/main")).permitAll()
    .requestMatchers(new AntPathRequestMatcher("/images/**")).permitAll()
    // ... otros recursos públicos
);

```

**Recursos Públicos**:

* `/` - Landing page.
* `/images/**`, `/image/**`, `/icons/**` - Recursos estáticos.

#### 2. Nivel de Anotaciones en Vistas (Vaadin)

Spring Security soporta las siguientes anotaciones en las vistas de Vaadin:

```java
// Acceso público sin autenticación
@AnonymousAllowed
@Route("login")
public class LoginView extends VerticalLayout { ... }

// Requiere autenticación, cualquier rol
@PermitAll
@Route(value = "cart", layout = MainLayout.class)
public class CartView extends VerticalLayout { ... }

// Requiere roles específicos
@RolesAllowed({"ROLE_USER", "ROLE_ADMIN"})
@Route(value = "profile", layout = MainLayout.class)
public class ProfileView extends VerticalLayout { ... }

// Solo administradores
@RolesAllowed("ROLE_ADMIN")
@Route(value = "admin", layout = MainLayout.class)
public class AdminView extends VerticalLayout { ... }

```

#### 3. Nivel de Código (Programático)

En servicios y componentes:

```java
// Obtener usuario actual
Authentication authentication = SecurityContextHolder.getContext().getAuthentication();

// Verificar autenticación
boolean isAuthenticated = authentication != null
    && authentication.isAuthenticated()
    && !(authentication instanceof AnonymousAuthenticationToken);

// Verificar rol
boolean isAdmin = authentication.getAuthorities().stream()
    .anyMatch(auth -> auth.getAuthority().equals("ROLE_ADMIN"));

```

### Matriz de Permisos

| Vista/Recurso | Anónimo | USER | ADMIN |
| --- | --- | --- | --- |
| `/` (Landing) | ✅ | ✅ | ✅ |
| `/login` | ✅ | * | * |
| `/register` | ✅ | * | * |
| `/foodmenu` | ❌ | ✅ | ✅ |
| `/profile` | ❌ | ✅ | ✅ |
| `/cart` | ❌ | ✅ | ✅ |
| `/admin` | ❌ | ❌ | ✅ |
| Recursos estáticos | ✅ | ✅ | ✅ |

**Usuarios autenticados son redirigidos automáticamente desde login/register*

---

## Modelo de Datos

### Entidad User

```java
@Entity
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Data
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    @Column(unique = true)
    private String username;

    private String password; // Hash BCrypt

    @Column(unique = true)
    private String email;

    private String profilePictureUrl;
    private Long phoneNumber;
    private String address;
    private String fullName;
    private Set<String> allergies;

    @ManyToOne
    @JoinColumn(name = "role_id", nullable = false)
    private Role role;

    @JsonIgnore
    @OneToMany
    private List<Order> orders;
}

```

### Entidad Role

```java
@Data
@Entity
@Builder
@AllArgsConstructor
@NoArgsConstructor
@Table(name = "role")
public class Role {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    @Column(nullable = false, unique = true)
    private String name; // "USER", "ADMIN"
}

```

### Relaciones

<img width="1169" height="427" alt="image" src="https://github.com/user-attachments/assets/f38a1048-b805-4150-a183-e635ff45ee19" />


### UserRepository

```java
public interface UserRepository extends JpaRepository<User, Integer> {
    Optional<User> findByUsername(String username);
    Optional<User> findByEmail(String email);
    boolean existsByUsername(String username);
    boolean existsByEmail(String email);
}

```

---

## Configuración y Beans

### Beans de Seguridad Registrados

#### 1. PasswordEncoder

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}

```

**Características**:

* Algoritmo BCrypt con salt automático.
* Factor de trabajo configurable (por defecto: 10).
* Resistente a rainbow tables y ataques de fuerza bruta.

#### 2. DaoAuthenticationProvider

```java
@Bean
public DaoAuthenticationProvider authenticationProvider(
    UserDetailsService userDetailsService,
    PasswordEncoder passwordEncoder) {

    DaoAuthenticationProvider authProvider = new DaoAuthenticationProvider();
    authProvider.setUserDetailsService(userDetailsService);
    authProvider.setPasswordEncoder(passwordEncoder);
    return authProvider;
}

```

**Función**: Conecta el `UserDetailsService` con el `PasswordEncoder` para autenticación basada en base de datos.

#### 3. AuthenticationManager

```java
@Bean
public AuthenticationManager authenticationManager(
    AuthenticationConfiguration config) throws Exception {
    return config.getAuthenticationManager();
}

```

**Función**: Expone el `AuthenticationManager` como bean para uso programático en la aplicación.

#### 4. AuthenticationSuccessHandler

```java
@Bean
public AuthenticationSuccessHandler authenticationSuccessHandler() {
    return (request, response, authentication) -> {
        boolean isAdmin = authentication.getAuthorities().stream()
            .anyMatch(auth -> auth.getAuthority().equals("ROLE_ADMIN"));

        if (isAdmin) {
            response.sendRedirect("/admin");
        } else {
            response.sendRedirect("/foodmenu");
        }
    };
}

```

**Función**: Redirige usuarios según su rol después de login exitoso.

---

## Gestión de Sesiones

### Configuración de Logout

```java
http.logout(logout -> logout
    .logoutUrl("/logout")
    .logoutSuccessUrl("/")
    .invalidateHttpSession(true)
    .deleteCookies("JSESSIONID")
    .permitAll()
);

```

### Proceso de Logout

El logout se implementa de dos formas:

#### 1. Mediante Endpoint de Spring Security

```java
// En MainLayout
Button logoutButton = new Button("Cerrar Sesión", event -> {
    var request = VaadinServletRequest.getCurrent();
    if (request != null) {
        new SecurityContextLogoutHandler().logout(
            request.getHttpServletRequest(), null, null
        );
        getUI().ifPresent(ui -> {
            ui.getSession().close();
            ui.getPage().setLocation("/login");
        });
    }
});

```

#### 2. Mediante Navegación al Endpoint

```java
getUI().ifPresent(ui -> ui.getPage().setLocation("/logout"));

```

### Características de Sesión

* **Invalidación de sesión**: La sesión HTTP se invalida completamente.
* **Eliminación de cookies**: Cookie `JSESSIONID` se elimina del navegador.
* **Limpieza de contexto**: `SecurityContext` se limpia.
* **Redirección**: Usuario redirigido a la página principal.

---

## Casos de Uso

### 1. Registro de Usuario

```java
// En RegisterView
public void registerNewUser(String username, String password, String email) {
    try {
        authService.registerUser(username, password, email, "USER");
        Notification.show("Registro exitoso", 3000, Notification.Position.MIDDLE);
        UI.getCurrent().navigate(LoginView.class);
    } catch (Exception e) {
        Notification.show("Error: " + e.getMessage(),
            3000,
            Notification.Position.MIDDLE);
    }
}

```

### 2. Login Manual Programático

```java
// Autenticación programática (si fuera necesaria)
UsernamePasswordAuthenticationToken authReq =
    new UsernamePasswordAuthenticationToken(username, password);
Authentication auth = authenticationManager.authenticate(authReq);
SecurityContextHolder.getContext().setAuthentication(auth);

```

### 3. Obtener Usuario Actual

```java
// En UserService
public User getCurrentUser() {
    Authentication authentication =
        SecurityContextHolder.getContext().getAuthentication();

    if (authentication == null || !authentication.isAuthenticated()) {
        return null;
    }

    String username = authentication.getName();
    return userRepository.findByUsername(username).orElse(null);
}

```

### 4. Protección de Vista Basada en Rol

```java
@Route(value = "admin", layout = MainLayout.class)
@PageTitle("Admin Panel | Foodie")
@RolesAllowed("ROLE_ADMIN")
public class AdminView extends VerticalLayout {
    // Solo accesible por administradores
    // Spring Security + AccessControlInitListener manejan la protección
}

```

### 5. Validación de Acceso en Tiempo de Ejecución

```java
// En un componente o vista
private void checkAdminAccess() {
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();

    boolean isAdmin = auth.getAuthorities().stream()
        .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));

    if (!isAdmin) {
        Notification.show("Acceso denegado");
        UI.getCurrent().navigate("foodmenu");
    }
}

```

---

## Mejores Prácticas

### 1. Gestión de Contraseñas

**Hacer**:

* Siempre usar `BCryptPasswordEncoder` para hash de contraseñas.
* Nunca almacenar contraseñas en texto plano.
* Validar fortaleza de contraseñas en el frontend y backend.

**Evitar**:

* Usar MD5 o SHA-1 sin salt.
* Permitir contraseñas débiles.
* Exponer contraseñas en logs.

```java
//  Correcto
String hashedPassword = passwordEncoder.encode(rawPassword);
user.setPassword(hashedPassword);

//  Incorrecto
user.setPassword(rawPassword); // ¡Texto plano!

```

### 2. Prefijos de Roles

**Hacer**:

* Siempre usar el prefijo `ROLE_` para roles de Spring Security.
* Normalizar nombres de roles en mayúsculas.
* Validar prefijo en `AuthService.loadUserByUsername()`.

```java
//  Correcto
String roleName = user.getRole().getName().toUpperCase();
if (!roleName.startsWith("ROLE_")) {
    roleName = "ROLE_" + roleName;
}

//  Incorrecto
return User.builder()
    .authorities(user.getRole().getName()) // Puede faltar prefijo
    .build();

```

### 3. Anotaciones de Seguridad

**Hacer**:

* Usar `@AnonymousAllowed` para vistas públicas.
* Usar `@PermitAll` para vistas que requieren autenticación.
* Usar `@RolesAllowed` para protección basada en roles.

**Evitar**:

* Olvidar anotaciones de seguridad en vistas.
* Mezclar lógica de autorización en múltiples capas sin coordinación.

### 4. Redirecciones Post-Login

**Hacer**:

* Implementar `AuthenticationSuccessHandler` personalizado.
* Redirigir según el rol del usuario.
* Verificar autenticación en vistas públicas y redirigir si es necesario.

```java
//  En LoginView
@Override
public void beforeEnter(BeforeEnterEvent event) {
    var currentUser = userService.getCurrentUser();
    if (currentUser != null) {
        // Ya autenticado, redirigir según rol
        if (currentUser.getRole().getName().equals("ADMIN")) {
            event.forwardTo("admin");
        } else {
            event.forwardTo("foodmenu");
        }
    }
}

```

### 5. Gestión de Sesiones

**Hacer**:

* Invalidar sesión completamente en logout.
* Eliminar cookies relacionadas.
* Limpiar `SecurityContext`.

```java
//  Correcto
new SecurityContextLogoutHandler().logout(request, null, null);
ui.getSession().close();
ui.getPage().setLocation("/login");

//  Incorrecto
SecurityContextHolder.clearContext(); // Solo limpia el contexto, no la sesión HTTP

```

### 6. Manejo de Errores

**Hacer**:

* Implementar `AccessDeniedHandler` personalizado.
* Proporcionar mensajes de error claros.
* Redirigir a vistas apropiadas en lugar de mostrar error 403.

**Evitar**:

* Exponer detalles técnicos en mensajes de error.
* Permitir que excepciones de seguridad se propaguen sin control.

---

## Debugging y Troubleshooting

### Problemas Comunes

#### 1. "Access Denied" o 403

**Causa**: Usuario no tiene el rol requerido.

**Solución**:

* Verificar que el rol tenga el prefijo `ROLE_`.
* Comprobar anotación `@RolesAllowed` en la vista.
* Validar que el usuario tenga el rol asignado en la BD.

```sql
-- Verificar rol del usuario
SELECT u.username, r.name
FROM users u
JOIN role r ON u.role_id = r.id
WHERE u.username = 'test_user';

```

#### 2. Redirecciones Infinitas

**Causa**: Vista de login requiere autenticación.

**Solución**:

* Asegurar que `LoginView` tenga `@AnonymousAllowed`.
* Verificar configuración en `SecurityConfig`:

```java
setLoginView(http, "/login");

```

#### 3. Contraseña No Coincide

**Causa**: Contraseña no hasheada o algoritmo incorrecto.

**Solución**:

* Verificar que `passwordEncoder.encode()` se use en registro.
* Comprobar que `BCryptPasswordEncoder` esté configurado como bean.

#### 4. Usuario No Encontrado

**Causa**: `loadUserByUsername()` lanza excepción.

**Solución**:

* Verificar que el usuario exista en la BD.
* Comprobar logs de `AuthService` para el username buscado.

---

## Referencias

* [Spring Security Documentation](https://docs.spring.io/spring-security/reference/)
* [Vaadin Spring Security Integration](https://vaadin.com/docs/latest/security/enabling-security)
* [BCrypt Algorithm](https://en.wikipedia.org/wiki/Bcrypt)
* [Spring Security Architecture](https://spring.io/guides/topicals/spring-security-architecture)