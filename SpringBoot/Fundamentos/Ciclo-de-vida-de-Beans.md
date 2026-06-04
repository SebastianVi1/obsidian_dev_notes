---
title: "Ciclo de Vida de Beans"
categoria: SpringBoot
subcategoria: Fundamentos
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, beans, postconstruct, predestroy, scopes, ciclo-de-vida]
---

# Ciclo de Vida de Beans

## ¿Qué es?

Cada bean gestionado por el contenedor Spring atraviesa un ciclo de vida bien definido desde su creación hasta su destrucción. El proceso completo es: (1) el contenedor instancia el bean llamando a su constructor, (2) inyecta sus dependencias, (3) ejecuta callbacks de inicialización como `@PostConstruct`, y (4) el bean está listo para ser usado. Al cerrar el contenedor, Spring llama a los métodos `@PreDestroy` para liberar recursos antes de destruir las instancias.

`@PostConstruct` es una anotación de Jakarta EE (antes Java EE) que marca un método que se ejecutará automáticamente después de que Spring haya completado la inyección de dependencias. Es el lugar ideal para lógica de inicialización que depende de otros beans ya inyectados, como abrir conexiones, precargar datos en caché o validar configuración. Nunca uses el constructor para este tipo de lógica, porque en ese momento las dependencias aún no están disponibles.

`@PreDestroy` marca callbacks de limpieza que Spring invoca justo antes de destruir el bean. Útil para liberar conexiones a bases de datos, cerrar hilos, detener schedulers o cualquier recurso que no sea gestionado automáticamente por el garbage collector.

Los scopes definen el alcance y la duración de un bean. El scope por defecto es `singleton` (una única instancia por contenedor). Otros scopes comunes son: `prototype` (nueva instancia cada vez que se solicita el bean), `request` (una instancia por petición HTTP), `session` (una instancia por sesión HTTP) y `application` (una instancia por ServletContext). Los scopes web solo están disponibles en contexto de aplicación web.

## Sintaxis / Configuración

```java
@Service
public class CacheService {

    private final Map<String, Object> cache = new ConcurrentHashMap<>();

    @PostConstruct
    public void inicializar() {
        // Se ejecuta después de inyectar dependencias
        cache.put("version", "1.0.0");
        System.out.println("Cache inicializada con datos base");
    }

    @PreDestroy
    public void limpiar() {
        cache.clear();
        System.out.println("Cache limpiada antes de shutdown");
    }
}
```

```java
// Beans con diferentes scopes
@Configuration
public class ScopeConfig {

    @Bean
    @Scope("singleton")  // scope por defecto, una instancia global
    public ServicioSingleton servicio() {
        return new ServicioSingleton();
    }

    @Bean
    @Scope("prototype")  // nueva instancia en cada getBean()
    public ServicioPrototype servicioPrototype() {
        return new ServicioPrototype();
    }
}
```

```java
// Alternativa moderna con interfaces de Spring
@Component
public class MiServicio {

    @EventListener(ContextRefreshedEvent.class)
    public void onApplicationReady() {
        // Alternativa a @PostConstruct para lógica que requiere
        // que TODO el contexto esté completamente cargado
        System.out.println("Aplicación completamente lista");
    }
}
```

## Ejemplo práctico

```java
@Service
@Scope("prototype")
public class ProcesadorArchivo {
    private String nombreArchivo;
    private boolean procesado = false;

    @PostConstruct
    public void preparar() {
        System.out.println("Procesador listo para: " + nombreArchivo);
    }

    public void setArchivo(String nombre) {
        this.nombreArchivo = nombre;
    }

    @PreDestroy
    public void cerrar() {
        if (!procesado) {
            System.out.println("ADVERTENCIA: Archivo no procesado: "
                + nombreArchivo);
        }
    }
}

@RestController
class ArchivoController {
    @Autowired
    private ApplicationContext ctx;

    @PostMapping("/procesar")
    public String procesar(@RequestParam String archivo) {
        // Cada petición obtiene una nueva instancia (prototype)
        ProcesadorArchivo p = ctx.getBean(ProcesadorArchivo.class);
        p.setArchivo(archivo);
        return "Procesando " + archivo;
    }
}
```

## Buenas prácticas

- Usa `@PostConstruct` para validar que tus dependencias inyectadas no son nulas o que la configuración es correcta. Fallar rápido en el arranque (fail-fast) es mejor que una `NullPointerException` en producción.
- Ten cuidado con el scope `prototype`: Spring no gestiona el ciclo de vida completo de los beans prototype. Los métodos `@PreDestroy` no se ejecutan automáticamente en beans prototype; debes implementar un `DisposableBean` y limpiarlos manualmente.
- Prefiere `ApplicationListener<ContextRefreshedEvent>` sobre `@PostConstruct` cuando tu código de inicialización depende de que absolutamente todos los beans del contexto estén listos, no solo tus dependencias directas.

## Recursos
- [Baeldung - Spring Bean Lifecycle](https://www.baeldung.com/spring-bean-lifecycle)
- [Spring Docs - Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html)
