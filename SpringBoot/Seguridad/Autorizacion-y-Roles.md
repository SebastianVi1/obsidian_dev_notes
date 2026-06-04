---
title: "Autorización y Roles"
categoria: SpringBoot
subcategoria: Seguridad
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, autorizacion, roles, preauthorize, rolesallowed, granted-authority, permisos]
---

# Autorización y Roles

## ¿Qué es?

La autorización determina qué puede hacer un usuario autenticado dentro del sistema. Mientras la autenticación responde "¿quién eres?", la autorización responde "¿qué tienes permitido hacer?". Spring Security maneja la autorización en dos niveles: a nivel de petición HTTP (seguridad web) y a nivel de método (seguridad de método).

`@PreAuthorize` es la anotación de seguridad de método más poderosa de Spring Security. Evalúa una expresión SpEL (Spring Expression Language) antes de ejecutar el método. Si la expresión resulta `false`, se lanza una `AccessDeniedException`. Permite chequeos complejos como verificar roles del usuario autenticado, acceder a parámetros del método (`#id`), e incluso invocar beans del contexto (`@miBean.metodo(#param)`).

`@RolesAllowed` es una alternativa estándar de Jakarta EE (JSR-250) que Spring Security también soporta. Es más simple y portable que `@PreAuthorize`, pero menos expresiva: solo verifica roles, no permite lógica condicional compleja. Para habilitarla necesitas `@EnableMethodSecurity(jsr250Enabled = true)`.

Las `GrantedAuthority` representan los permisos o roles concedidos a un usuario. Spring Security no impone una distinción semántica entre roles y permisos; ambos se almacenan como strings en la colección de authorities. Por convención, los roles se prefijan con `ROLE_` (ej: `ROLE_ADMIN`), mientras que los permisos finos no llevan prefijo (ej: `PRODUCTO_CREAR`, `REPORTE_EXPORTAR`). Esta distinción permite control de acceso fino donde un rol agrupa múltiples permisos.

## Sintaxis / Configuración

```java
@Service
public class ProductoService {

    // Seguridad a nivel de método
    @PreAuthorize("hasRole('ADMIN')")
    public Producto crear(CrearProductoDTO dto) {
        return productoRepository.save(dto.toEntity());
    }

    // Cualquiera con rol USER o ADMIN puede leer
    @PreAuthorize("hasAnyRole('USER', 'ADMIN')")
    public Producto obtener(Long id) {
        return productoRepository.findById(id)
            .orElseThrow(() -> new RecursoNoEncontradoException(
                "Producto", "id", id));
    }

    // Solo el dueño o un admin puede actualizar
    @PreAuthorize("hasRole('ADMIN') or " +
        "@productoRepository.findById(#id).get().creadorUsername " +
        "== authentication.principal.username")
    public Producto actualizar(Long id, ActualizarProductoDTO dto) {
        Producto producto = obtener(id);
        producto.setPrecio(dto.precio());
        return productoRepository.save(producto);
    }

    // Permiso granular con @PreAuthorize
    @PreAuthorize("hasAuthority('PRODUCTO_ELIMINAR')")
    public void eliminar(Long id) {
        productoRepository.deleteById(id);
    }
}
```

```java
// Seguridad declarativa con @Secured (otra alternativa)
@RestController
@RequestMapping("/api/reportes")
public class ReporteController {

    @Secured({"ROLE_ADMIN", "ROLE_GERENTE"})
    @GetMapping("/financiero")
    public ReporteDTO reporteFinanciero() {
        return reporteService.generarFinanciero();
    }

    @RolesAllowed("ROLE_ADMIN")
    @GetMapping("/auditoria")
    public List<AuditoriaDTO> auditoria() {
        return reporteService.obtenerAuditoria();
    }

    // Filtrado de resultados según rol del usuario
    @GetMapping("/mis-datos")
    public DatosUsuarioDTO misDatos(
            @AuthenticationPrincipal UserDetails userDetails) {
        return usuarioService.obtenerDatos(
            userDetails.getUsername());
    }
}
```

## Ejemplo práctico

```java
@Configuration
@EnableMethodSecurity(prePostEnabled = true,
                      securedEnabled = true,
                      jsr250Enabled = true)
public class MethodSecurityConfig {
    // Habilita @PreAuthorize, @Secured y @RolesAllowed
}

// Bean de permisos para usar en expresiones SpEL
@Component("permisos")
public class PermisosEvaluator {

    private final ProyectoRepository proyectoRepo;

    public PermisosEvaluator(ProyectoRepository proyectoRepo) {
        this.proyectoRepo = proyectoRepo;
    }

    public boolean esMiembro(Long proyectoId,
                              UserDetails user) {
        return proyectoRepo.esMiembro(
            proyectoId, user.getUsername());
    }

    public boolean esOwner(Long proyectoId,
                           UserDetails user) {
        return proyectoRepo.esPropietario(
            proyectoId, user.getUsername());
    }
}

@Service
public class ProyectoService {

    @PreAuthorize("@permisos.esMiembro(#proyectoId, authentication.principal)")
    public ProyectoDTO ver(@P("proyectoId") Long proyectoId) {
        return proyectoRepository.obtenerDTO(proyectoId);
    }

    @PreAuthorize("@permisos.esOwner(#proyectoId, authentication.principal)")
    public void eliminar(@P("proyectoId") Long proyectoId) {
        proyectoRepository.deleteById(proyectoId);
    }
}
```

```java
// Jerarquía de roles: ADMIN hereda permisos de USER
@Bean
public RoleHierarchy roleHierarchy() {
    return RoleHierarchyImpl.fromHierarchy(
        "ROLE_ADMIN > ROLE_MODERATOR\n" +
        "ROLE_MODERATOR > ROLE_USER");
}

// Con esta jerarquía, @PreAuthorize("hasRole('USER')")
// también es verdadero para ADMIN y MODERATOR
```

## Buenas prácticas

- Prefiere seguridad a nivel de método (`@PreAuthorize`) sobre seguridad a nivel de URL en APIs complejas. Las reglas de URL son frágiles cuando tienes endpoints con lógica de negocio que depende de quién es el usuario o a qué entidad accede.
- Implementa un modelo de permisos granulares, no solo roles. Un rol como `ADMIN` es un conjunto de permisos (`PRODUCTO_CREAR`, `PRODUCTO_ELIMINAR`, `REPORTE_EXPORTAR`, etc.). Esto te permite crear nuevos roles combinando permisos sin cambiar el código.
- Extrae la lógica de autorización compleja en beans (`@Component("permisos")`) para usar en expresiones SpEL. No escribas lógica de negocio en las strings de `@PreAuthorize`; limítalas a verificaciones simples o delegaciones a beans dedicados.

## Recursos
- [Baeldung - Spring Method Security](https://www.baeldung.com/spring-security-method-security)
- [Baeldung - Spring Security Role Hierarchy](https://www.baeldung.com/spring-security-role-hierarchy)
- [Spring Docs - Method Security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)
