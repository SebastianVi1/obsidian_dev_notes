---
title: "Beans y Anotaciones"
categoria: SpringBoot
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [springboot, java, beans, anotaciones, component, service, repository, controller]
---

# Beans y Anotaciones

## ¿Qué es?

En Spring, un "bean" es simplemente un objeto cuyo ciclo de vida es gestionado por el contenedor de IoC. Todo bean pasa por un proceso de instanciación, inyección de dependencias, inicialización y eventual destrucción, completamente orquestado por el ApplicationContext. No confundir con JavaBeans: un Spring bean es una instancia administrada, no necesariamente sigue la convención de getters/setters.

Las anotaciones estereotipadas (`@Component`, `@Service`, `@Repository`, `@Controller`) son el mecanismo principal para declarar beans mediante escaneo del classpath. Todas son funcionalmente equivalentes a nivel de contenedor, pero Spring las diferencia semánticamente para aplicar comportamientos adicionales: `@Repository` traduce excepciones de persistencia a la jerarquía `DataAccessException`, `@Controller` habilita el manejo de peticiones web, y `@Service` denota lógica de negocio.

La anotación `@Bean` se usa en métodos de clases anotadas con `@Configuration` para declarar beans explícitamente. Esto es necesario cuando necesitas instanciar clases de bibliotecas externas (que no puedes anotar con `@Component`), cuando la lógica de creación es compleja, o cuando requieres control fino sobre el orden de inicialización.

## Sintaxis / Configuración

```java
// Estereotipos: classpath scanning
@Component  // Bean genérico
public class Utilidades { }

@Repository // Capa de acceso a datos
public class ProductoRepository {
    public List<Producto> findAll() { /* ... */ }
}

@Service   // Capa de lógica de negocio
public class ProductoService {
    private final ProductoRepository repo;
    public ProductoService(ProductoRepository repo) {
        this.repo = repo;
    }
}

@Controller // Capa web (retorna vistas)
public class ProductoController { }

@RestController // Capa web REST (retorna JSON)
public class ProductoApiController { }
```

```java
// @Bean para instanciar clases externas
@Configuration
public class AppConfig {

    @Bean
    public ObjectMapper objectMapper() {
        return new ObjectMapper()
            .registerModule(new JavaTimeModule())
            .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
    }
}
```

## Ejemplo práctico

```java
@SpringBootApplication
public class BibliotecaApp {
    public static void main(String[] args) {
        SpringApplication.run(BibliotecaApp.class, args);
    }
}

@Repository
class LibroRepository {
    private final List<Libro> libros = new ArrayList<>();

    public void guardar(Libro libro) { libros.add(libro); }
    public List<Libro> todos() { return Collections.unmodifiableList(libros); }
}

@Service
class LibroService {
    private final LibroRepository repo;
    public LibroService(LibroRepository repo) { this.repo = repo; }

    public Libro registrar(String titulo, String autor) {
        Libro libro = new Libro(titulo, autor);
        repo.guardar(libro);
        return libro;
    }
}
```

## Buenas prácticas

- No anotes cada clase con `@Component` indiscriminadamente. Usa la anotación estereotipada correcta para comunicar intención y obtener comportamientos adicionales (traducción de excepciones en `@Repository`, transacciones en `@Service`).
- Separa `@Configuration` y `@Bean` en clases específicas para mantener organizado tu código de configuración. No mezcles lógica de negocio con definición de beans.
- Los beans singleton son el scope por defecto y el más eficiente: asegúrate de que tus servicios y repositorios sean stateless para que funcionen correctamente como singletons.

## Recursos
- [Baeldung - Spring Bean Annotations](https://www.baeldung.com/spring-bean-annotations)
- [Spring Docs - Using the @Bean Annotation](https://docs.spring.io/spring-framework/reference/core/beans/java/bean-annotation.html)
