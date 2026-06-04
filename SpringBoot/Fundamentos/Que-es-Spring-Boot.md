---
title: "Qué es Spring Boot"
categoria: SpringBoot
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [springboot, java, opinionated-framework, auto-configuracion, starters]
---

# Qué es Spring Boot

## ¿Qué es?

Spring Boot es un framework opinionado construido sobre el ecosistema Spring que simplifica drásticamente el desarrollo de aplicaciones Java empresariales. Su filosofía central es "convención sobre configuración": en lugar de obligarte a definir cada bean y cada propiedad manualmente, Spring Boot toma decisiones sensatas por defecto, permitiéndote enfocarte en la lógica de negocio desde el primer minuto.

La auto-configuración es el mecanismo estrella de Spring Boot. Gracias a las anotaciones condicionales como `@ConditionalOnClass` y `@ConditionalOnMissingBean`, el framework detecta automáticamente las dependencias presentes en el classpath y configura los beans necesarios sin que escribas una sola línea de configuración. Por ejemplo, si tienes `spring-boot-starter-data-jpa` en tu `pom.xml`, Spring Boot configura automáticamente un `DataSource`, un `EntityManagerFactory` y un `TransactionManager`.

Los starters son dependencias empaquetadas que agrupan todas las bibliotecas necesarias para una funcionalidad específica. En lugar de gestionar manualmente 15 dependencias compatibles entre sí, simplemente agregas `spring-boot-starter-web` y obtienes Tomcat embebido, Jackson para JSON, Spring MVC y validación, todo en una sola dependencia transitiva probada y compatible.

## Sintaxis / Configuración

```xml
<!-- pom.xml: starter web con todo incluido -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

```java
@SpringBootApplication
public class MiAplicacion {
    public static void main(String[] args) {
        SpringApplication.run(MiAplicacion.class, args);
    }
}
```

## Ejemplo práctico

```java
@SpringBootApplication
public class TiendaApplication {
    public static void main(String[] args) {
        SpringApplication.run(TiendaApplication.class, args);
    }
}

@RestController
@RequestMapping("/api/productos")
class ProductoController {

    @GetMapping
    public List<String> listar() {
        return List.of("Laptop", "Monitor", "Teclado");
    }
}
```

Con solo estas líneas tienes un servidor web corriendo en `localhost:8080/api/productos`, sin configurar Tomcat, sin web.xml, sin dispatcher servlet. Eso es Spring Boot.

## Buenas prácticas

- No incluyas starters que no necesitas: cada starter agrega dependencias y auto-configuraciones que aumentan el tiempo de arranque y el consumo de memoria. Sé quirúrgico con tus dependencias.
- Prefiere `spring-boot-starter-parent` como POM padre, ya que gestiona versiones compatibles de cientos de dependencias y evita el "dependency hell".
- Familiarízate con el reporte de auto-configuración: ejecuta tu app con `--debug` para ver exactamente qué configuraciones automáticas se aplicaron y cuáles no, y por qué.

## Recursos
- [Baeldung - Introduction to Spring Boot](https://www.baeldung.com/spring-boot)
- [Spring Docs - Spring Boot Reference](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/)
