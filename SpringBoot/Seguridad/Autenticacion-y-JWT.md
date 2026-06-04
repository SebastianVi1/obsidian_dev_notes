---
title: "Autenticación y JWT"
categoria: SpringBoot
subcategoria: Seguridad
nivel: avanzado
fecha: 2026-06-03
tags: [springboot, java, jwt, autenticacion, token, security-context, json-web-token]
---

# Autenticación y JWT

## ¿Qué es?

JSON Web Token (JWT) es un estándar abierto (RFC 7519) que define un formato compacto y autocontenido para transmitir información entre partes como un objeto JSON firmado digitalmente. En Spring Security, JWT se utiliza típicamente para autenticación stateless: el cliente envía credenciales al endpoint `/auth/login`, recibe un JWT firmado como respuesta, y lo incluye en el header `Authorization: Bearer <token>` de cada petición subsecuente.

Un JWT se estructura en tres partes separadas por puntos: Header (algoritmo de firma y tipo de token), Payload (claims: datos del usuario, roles, expiración) y Signature (firma que garantiza integridad). La firma puede ser simétrica (HS256, un solo secreto compartido) o asimétrica (RS256, par de claves pública/privada). Para ambientes de microservicios, RS256 es preferible porque cualquier servicio puede verificar el token con la clave pública, sin necesidad de compartir secretos.

El flujo completo de autenticación JWT en Spring Security requiere un filtro personalizado que extienda `OncePerRequestFilter`. Este filtro se inserta en la cadena de seguridad antes de `UsernamePasswordAuthenticationFilter`. Su responsabilidad es extraer el token del header `Authorization`, validarlo (firma, expiración, emisor), extraer los claims, construir un `UsernamePasswordAuthenticationToken` y establecerlo en el `SecurityContextHolder`, haciendo que Spring Security reconozca al usuario autenticado para el resto de la petición.

El `SecurityContextHolder` es el corazón del modelo de seguridad de Spring: almacena el `SecurityContext` con la información de autenticación del usuario actual. Usa por defecto una estrategia `ThreadLocal`, lo que significa que cada hilo de petición tiene su propio contexto de seguridad aislado. Al finalizar la petición, Spring limpia automáticamente el contexto.

## Sintaxis / Configuración

```xml
<!-- Dependencias necesarias -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.5</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.5</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.5</version>
    <scope>runtime</scope>
</dependency>
```

```java
// Servicio de generación y validación de JWT
@Service
public class JwtService {

    @Value("${jwt.secret}")
    private String secretKey;

    @Value("${jwt.expiration-ms}")
    private long expirationMs;

    public String generarToken(UserDetails userDetails) {
        Map<String, Object> claims = new HashMap<>();
        claims.put("roles", userDetails.getAuthorities().stream()
            .map(GrantedAuthority::getAuthority)
            .collect(Collectors.toList()));

        return Jwts.builder()
            .claims(claims)
            .subject(userDetails.getUsername())
            .issuedAt(new Date())
            .expiration(new Date(System.currentTimeMillis() + expirationMs))
            .signWith(getSigningKey())
            .compact();
    }

    public String extraerUsername(String token) {
        return extraerClaim(token, Claims::getSubject);
    }

    public boolean esTokenValido(String token,
                                  UserDetails userDetails) {
        final String username = extraerUsername(token);
        return username.equals(userDetails.getUsername())
            && !estaExpirado(token);
    }

    private boolean estaExpirado(String token) {
        return extraerClaim(token, Claims::getExpiration)
            .before(new Date());
    }

    private <T> T extraerClaim(String token,
            Function<Claims, T> claimsResolver) {
        Claims claims = extraerTodosClaims(token);
        return claimsResolver.apply(claims);
    }

    private Claims extraerTodosClaims(String token) {
        return Jwts.parser()
            .verifyWith(getSigningKey())
            .build()
            .parseSignedClaims(token)
            .getPayload();
    }

    private SecretKey getSigningKey() {
        return Keys.hmacShaKeyFor(
            Decoders.BASE64.decode(secretKey));
    }
}
```

```java
// Filtro JWT que intercepta cada petición
@Component
public class JwtAuthenticationFilter
        extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    public JwtAuthenticationFilter(JwtService jwtService,
            UserDetailsService userDetailsService) {
        this.jwtService = jwtService;
        this.userDetailsService = userDetailsService;
    }

    @Override
    protected void doFilterInternal(
            @NonNull HttpServletRequest request,
            @NonNull HttpServletResponse response,
            @NonNull FilterChain filterChain)
            throws ServletException, IOException {

        String authHeader = request.getHeader("Authorization");

        if (authHeader == null
                || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        String jwt = authHeader.substring(7);
        String username = jwtService.extraerUsername(jwt);

        if (username != null
                && SecurityContextHolder.getContext()
                    .getAuthentication() == null) {

            UserDetails userDetails =
                userDetailsService.loadUserByUsername(username);

            if (jwtService.esTokenValido(jwt, userDetails)) {
                UsernamePasswordAuthenticationToken authToken =
                    new UsernamePasswordAuthenticationToken(
                        userDetails, null,
                        userDetails.getAuthorities());

                authToken.setDetails(
                    new WebAuthenticationDetailsSource()
                        .buildDetails(request));

                SecurityContextHolder.getContext()
                    .setAuthentication(authToken);
            }
        }

        filterChain.doFilter(request, response);
    }
}
```

## Ejemplo práctico

```java
// Controlador de autenticación
@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private final AuthenticationManager authManager;
    private final JwtService jwtService;
    private final UsuarioService usuarioService;

    public AuthController(AuthenticationManager authManager,
            JwtService jwtService, UsuarioService usuarioService) {
        this.authManager = authManager;
        this.jwtService = jwtService;
        this.usuarioService = usuarioService;
    }

    @PostMapping("/login")
    public ResponseEntity<TokenResponse> login(
            @RequestBody @Valid LoginRequest request) {

        // Autentica con Spring Security
        Authentication authentication = authManager.authenticate(
            new UsernamePasswordAuthenticationToken(
                request.username(), request.password()));

        SecurityContextHolder.getContext()
            .setAuthentication(authentication);

        UserDetails userDetails =
            (UserDetails) authentication.getPrincipal();
        String jwt = jwtService.generarToken(userDetails);

        return ResponseEntity.ok(
            new TokenResponse(jwt, "Bearer",
                jwtService.extraerUsername(jwt)));
    }

    @PostMapping("/registro")
    public ResponseEntity<TokenResponse> registro(
            @RequestBody @Valid RegistroRequest request) {
        usuarioService.registrar(request);
        // Loguear automáticamente después del registro...
        return login(new LoginRequest(
            request.username(), request.password()));
    }
}

// DTOs
public record LoginRequest(
    @NotBlank String username,
    @NotBlank String password) {}

public record TokenResponse(
    String accessToken,
    String tokenType,
    String username) {}
```

## Buenas prácticas

- Los tokens JWT deben tener una expiración corta (15-60 minutos). Si necesitas sesiones largas, implementa un mecanismo de refresh token: el access token expira rápido, y el refresh token (de mayor duración, almacenado en BD) permite obtener nuevos access tokens sin re-login.
- Usa un secreto fuerte de al menos 256 bits para HS256, almacenado en variables de entorno o servicios de secretos (Vault, AWS Secrets Manager), nunca hardcodeado en `application.properties`.
- No almacenes información sensible en el payload del JWT (contraseñas, datos de tarjetas). El payload es solo base64-encoded, no encriptado. Cualquiera que obtenga el token puede decodificar su contenido.

## Recursos
- [Baeldung - JWT with Spring Security](https://www.baeldung.com/spring-security-jwt)
- [JWT.io - Debugger and Library List](https://jwt.io/)
- [Spring Docs - SecurityContext](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html)
