---
title: "Inversión de Control y DI"
categoria: SpringBoot
subcategoria: Fundamentos
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, ioc, di, application-context, bean-factory]
---

# Inversión de Control y DI

## ¿Qué es?

La Inversión de Control (IoC) es un principio de diseño donde el flujo de control de un programa se invierte: en lugar de que tu código llame a un framework, es el framework quien llama a tu código. En Spring, el IoC Container es el responsable de instanciar, configurar y ensamblar los objetos (beans), liberándote de gestionar manualmente sus ciclos de vida y dependencias.

La Inyección de Dependencias (DI) es la implementación concreta de IoC que utiliza Spring. En lugar de que una clase cree sus propias dependencias con `new`, el contenedor se las inyecta desde afuera. Spring soporta tres tipos de inyección: por constructor (la recomendada), por setter y por campo. La inyección por constructor promueve inmutabilidad, facilita el testing y hace explícitas las dependencias obligatorias.

La diferencia clave entre `ApplicationContext` y `BeanFactory` es que el primero es un superconjunto avanzado del segundo. `BeanFactory` es la interfaz raíz, que provee el contenedor básico con carga perezosa (lazy). `ApplicationContext` extiende `BeanFactory` agregando internacionalización (`MessageSource`), publicación de eventos, integración con AOP y carga eager de singletons en el arranque. En aplicaciones modernas, siempre usarás `ApplicationContext`.

## Sintaxis / Configuración

```java
// Clase de negocio con dependencias inyectadas por constructor
@Service
public class PedidoService {
    private final PedidoRepository pedidoRepository;
    private final NotificacionService notificacionService;

    // Spring inyecta las dependencias automáticamente
    public PedidoService(PedidoRepository pedidoRepository,
                         NotificacionService notificacionService) {
        this.pedidoRepository = pedidoRepository;
        this.notificacionService = notificacionService;
    }
}

// La interfaz BeanFactory vs ApplicationContext
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        ConfigurableApplicationContext ctx =
            SpringApplication.run(App.class, args);

        // ApplicationContext expone el BeanFactory subyacente
        BeanFactory bf = ctx.getBeanFactory();
        System.out.println("Singleton beans: " + ctx.getBeanDefinitionCount());
    }
}
```

## Ejemplo práctico

```java
@Configuration
public class AppConfig {

    @Bean
    public ClienteRepository clienteRepository() {
        return new ClienteRepositoryImpl();
    }

    @Bean
    public ClienteService clienteService(ClienteRepository repo) {
        // Inyección manual desde @Configuration
        return new ClienteService(repo);
    }
}

@SpringBootApplication
public class Main {
    public static void main(String[] args) {
        var ctx = SpringApplication.run(Main.class, args);
        ClienteService service = ctx.getBean(ClienteService.class);
        System.out.println(service.listarClientes());
    }
}
```

## Buenas prácticas

- Usa siempre inyección por constructor en lugar de `@Autowired` sobre campos. Facilita escribir tests unitarios sin necesidad de un contenedor Spring y evita `NullPointerException` por dependencias no inicializadas.
- Evita usar `ctx.getBean()` en código de producción; es un antipatrón. La DI existe precisamente para que no tengas que buscar beans manualmente.
- Prefiere `ApplicationContext` sobre `BeanFactory` en el 99.9% de los casos. Solo usarías `BeanFactory` directamente en escenarios extremos de memoria limitada (ej. applets o dispositivos embebidos antiguos).

## Recursos
- [Baeldung - Inversion of Control and Dependency Injection in Spring](https://www.baeldung.com/inversion-control-and-dependency-injection-in-spring)
- [Spring Docs - The IoC Container](https://docs.spring.io/spring-framework/reference/core/beans.html)
