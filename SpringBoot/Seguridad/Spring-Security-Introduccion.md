---
title: "Spring Security - Introducción"
categoria: SpringBoot
subcategoria: Seguridad
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, spring-security, security-filter-chain, autenticacion, autorizacion]
---

# Spring Security - Introducción

## ¿Qué es?

Spring Security es el framework de seguridad de facto para aplicaciones Spring, proporcionando autenticación, autorización y protección contra vulnerabilidades web comunes (CSRF, XSS, Clickjacking, Session Fixation). Se integra profundamente con Spring Boot mediante `spring-boot-starter-security`, que al agregarlo configura automáticamente una cadena de filtros de seguridad que intercepta todas las peticiones HTTP antes de que lleguen a tus controladores.

La arquitectura de Spring Security se basa en una cadena de filtros (Security Filter Chain). Cada filtro tiene una responsabilidad específica: `UsernamePasswordAuthenticationFilter` procesa el login, `BasicAuthenticationFilter` maneja HTTP Basic Auth, `BearerTokenAuthenticationFilter` procesa JWT tokens, `SecurityContextHolderFilter` gestiona el contexto de seguridad, y `ExceptionTranslationFilter` convierte excepciones de seguridad en respuestas HTTP apropiadas.

Con Spring Security 6+, la configuración ha evolucionado hacia un modelo más funcional usando `SecurityFilterChain` como bean. La clase `WebSecurityConfigurerAdapter` fue deprecada en 5.7 y removida en 6.0. Ahora defines un bean de tipo `SecurityFilterChain` usando el DSL lambda de `HttpSecurity`, lo que resulta en configuraciones más legibles y tipadas. Además, la seguridad por defecto protege todos los endpoints con autenticación básica y genera una contraseña aleatoria al arrancar.

## Sintaxis / Configuración

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        http
            // Deshabilitar CSRF para APIs REST stateless
            .csrf(AbstractHttpConfigurer::disable)

            // Configurar reglas de autorización por endpoint
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .requestMatchers(HttpMethod.POST, "/api/productos")
                    .hasAuthority("PRODUCTO_CREAR")
                .anyRequest().authenticated()
            )

            // Autenticación básica (solo para desarrollo)
            .httpBasic(Customizer.withDefaults())

            // Form login (para aplicaciones con vistas)
            .formLogin(form -> form
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard", true)
                .permitAll()
            )

            .logout(logout -> logout
                .logoutUrl("/logout")
                .logoutSuccessUrl("/login?logout")
                .invalidateHttpSession(true)
                .deleteCookies("JSESSIONID")
            );

        return http.build();
    }
}
```

## Ejemplo práctico

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity  // Habilita @PreAuthorize en métodos
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http,
            AuthenticationManager authManager) throws Exception {

        http
            .csrf(csrf -> csrf.disable())
            .sessionManagement(session ->
                session.sessionCreationPolicy(
                    SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                // Rutas públicas
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers("/swagger-ui/**",
                                 "/v3/api-docs/**").permitAll()

                // Rutas por rol
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .requestMatchers(HttpMethod.GET,
                    "/api/productos/**").hasAnyRole("USER", "ADMIN")
                .requestMatchers(HttpMethod.POST,
                    "/api/productos/**").hasRole("ADMIN")

                // Todo lo demás requiere autenticación
                .anyRequest().authenticated()
            )
            .authenticationManager(authManager);

        return http.build();
    }

    // PasswordEncoder como bean para usar en toda la app
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    // AuthenticationManager para uso programático
    @Bean
    public AuthenticationManager authenticationManager(
            AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }
}
```

```java
// UserDetailsService personalizado
@Service
public class CustomUserDetailsService
        implements UserDetailsService {

    private final UsuarioRepository usuarioRepository;

    public CustomUserDetailsService(UsuarioRepository repo) {
        this.usuarioRepository = repo;
    }

    @Override
    public UserDetails loadUserByUsername(String username)
            throws UsernameNotFoundException {

        Usuario usuario = usuarioRepository
            .findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException(
                "Usuario no encontrado: " + username));

        return new User(usuario.getUsername(),
            usuario.getPassword(),
            usuario.isActivo(),
            true, true, true,
            usuario.getRoles().stream()
                .map(rol -> new SimpleGrantedAuthority(
                    "ROLE_" + rol.getNombre()))
                .collect(Collectors.toSet()));
    }
}
```

## Buenas prácticas

- Usa `SessionCreationPolicy.STATELESS` para APIs REST con JWT. Esto le indica a Spring Security que no cree sesiones HTTP, eliminando la necesidad de protección CSRF (que solo aplica a cookies de sesión) y haciendo tu API verdaderamente stateless.
- Implementa siempre un `UserDetailsService` personalizado que consulte tu base de datos real, no uses `InMemoryUserDetailsManager` en producción. Centraliza la lógica de carga de usuarios, roles y permisos en un solo lugar.
- Nunca almacenes contraseñas en texto plano. Usa `BCryptPasswordEncoder` (recomendado por OWASP) con un factor de costo de al menos 12. Alternativas más modernas incluyen `Argon2PasswordEncoder` o `SCryptPasswordEncoder`.

## Recursos
- [Baeldung - Spring Security Architecture](https://www.baeldung.com/spring-security-architecture)
- [Baeldung - Spring Security without WebSecurityConfigurerAdapter](https://www.baeldung.com/spring-security-without-websecurityconfigureradapter)
- [Spring Docs - Spring Security Reference](https://docs.spring.io/spring-security/reference/)
