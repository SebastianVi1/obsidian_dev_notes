---
title: "SpringApplication y main"
categoria: SpringBoot
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [springboot, java, spring-application, main, banner]
---

# SpringApplication y main

## ¿Qué es?

`SpringApplication` es la clase de arranque de Spring Boot que orquesta todo el proceso de inicialización de una aplicación. Cuando llamas a `SpringApplication.run()`, internamente se ejecuta una secuencia compleja que incluye: inferir el tipo de aplicación (servlet, reactive o standalone), cargar los `ApplicationContextInitializer` y `ApplicationListener` desde `spring.factories`, crear el `ApplicationContext` apropiado, ejecutar el escaneo de componentes, y finalmente lanzar los runners (`CommandLineRunner`, `ApplicationRunner`).

La anotación `@SpringBootApplication` es un trío compacto que equivale a declarar tres anotaciones simultáneamente: `@SpringBootConfiguration` (que a su vez es `@Configuration`), `@EnableAutoConfiguration` (el mecanismo de auto-configuración) y `@ComponentScan` (escaneo de beans en el paquete actual y subpaquetes). Es decir, una sola anotación habilita la detección automática de componentes, la configuración declarativa y la auto-configuración.

El banner de inicio es ese ASCII art que aparece en consola al arrancar. Aunque parece cosmético, personalizar el banner con un archivo `banner.txt` en `src/main/resources/` es útil en entornos de producción para identificar rápidamente qué servicio está arrancando entre múltiples contenedores. También puedes deshabilitarlo con `.bannerMode(Banner.Mode.OFF)` para logs más limpios.

## Sintaxis / Configuración

```java
// Forma estándar: @SpringBootApplication + run
@SpringBootApplication
public class MiApp {
    public static void main(String[] args) {
        SpringApplication.run(MiApp.class, args);
    }
}
```

```java
// Configuración personalizada del arranque
@SpringBootApplication
public class MiAppCustom {
    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(MiAppCustom.class);
        app.setBannerMode(Banner.Mode.OFF);
        app.setAdditionalProfiles("local");
        app.setLazyInitialization(true);
        app.run(args);
    }
}
```

## Ejemplo práctico

```java
// Customizando el banner desde un archivo
// src/main/resources/banner.txt:
//   ____                  _
//  / ___| _ __  _ __ ___ (_) ___ ___
//  \___ \| '_ \| '__/ _ \| |/ __/ _ \
//   ___) | |_) | | | (_) | | (_|  __/
//  |____/| .__/|_|  \___// |\___\___|
//        |_|          |__/
//   ${spring.application.name} ${spring.application.version}

// CommandLineRunner para lógica post-arranque
@SpringBootApplication
public class TiendaApp {
    private static final Logger log =
        LoggerFactory.getLogger(TiendaApp.class);

    public static void main(String[] args) {
        ConfigurableApplicationContext ctx =
            SpringApplication.run(TiendaApp.class, args);
        log.info("Aplicación arrancada en puerto: {}",
            ctx.getEnvironment().getProperty("server.port"));
    }

    @Bean
    CommandLineRunner inicializar(ProductoService svc) {
        return args -> {
            svc.crearProducto("Semilla", "Producto inicial");
            log.info("Datos de prueba cargados");
        };
    }
}
```

## Buenas prácticas

- Siempre coloca la clase `main` en el paquete raíz de tu proyecto. `@ComponentScan` escanea desde el paquete de la clase anotada hacia abajo, así que ubicarla en la raíz asegura que todos los componentes sean detectados.
- Usa `CommandLineRunner` o `ApplicationRunner` para inicializar datos de prueba o realizar validaciones post-arranque. No ejecutes lógica pesada en el constructor de beans.
- En entornos cloud (Kubernetes), deshabilita el banner y configura `spring.main.lazy-initialization=true` para acelerar el arranque en frío; las dependencias se resolverán bajo demanda.

## Recursos
- [Baeldung - Spring Boot Main Class](https://www.baeldung.com/spring-boot-main-class)
- [Spring Docs - SpringApplication](https://docs.spring.io/spring-boot/docs/current/api/org/springframework/boot/SpringApplication.html)
