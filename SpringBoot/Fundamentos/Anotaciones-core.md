---
title: "Anotaciones Core"
categoria: SpringBoot
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [springboot, java, autowired, qualifier, primary, value, anotaciones]
---

# Anotaciones Core

## ¿Qué es?

`@Autowired` es la anotación que activa la inyección automática de dependencias en Spring. El contenedor busca un bean cuyo tipo coincida con la dependencia declarada y lo inyecta. El mecanismo de resolución sigue este orden: primero por tipo, si encuentra exactamente un bean lo inyecta; si encuentra más de uno, busca entre ellos un `@Primary`; si no hay `@Primary`, intenta resolver por nombre del campo o parámetro; si aún hay ambigüedad, lanza `NoUniqueBeanDefinitionException`.

`@Qualifier` resuelve el problema de ambigüedad cuando existen múltiples beans del mismo tipo. Le das un nombre lógico al bean con `@Qualifier("nombre")` y lo usas en el punto de inyección para seleccionar explícitamente cuál quieres. Es más específico y expresivo que confiar en el nombre del campo.

`@Primary` es una solución más directa a la ambigüedad: marca un bean como "el preferido" cuando hay múltiples candidatos del mismo tipo. Ideal cuando tienes una implementación por defecto que usas en el 90% de los casos, y solo en situaciones específicas usas `@Qualifier` para las alternativas.

`@Value` inyecta valores desde propiedades externas (`application.properties`, variables de entorno, argumentos de línea de comandos) en campos de tus beans. Soporta valores por defecto con la sintaxis `${propiedad:valorPorDefecto}` y el poderoso SpEL (Spring Expression Language) para evaluar expresiones dinámicas.

## Sintaxis / Configuración

```java
@Service
public class NotificacionService {

    // @Autowired por constructor (forma recomendada, implícito desde Spring 4.3)
    private final EmailSender emailSender;
    private final SmsSender smsSender;

    public NotificacionService(
            @Qualifier("smtpSender") EmailSender emailSender,
            SmsSender smsSender) {
        this.emailSender = emailSender;
        this.smsSender = smsSender;
    }
}

@Configuration
public class SenderConfig {

    @Bean
    @Primary  // Este será el inyectado por defecto cuando alguien pida EmailSender
    public EmailSender smtpSender() {
        return new SmtpEmailSender();
    }

    @Bean
    @Qualifier("sendgridSender")
    public EmailSender sendgridSender() {
        return new SendgridEmailSender();
    }
}
```

```java
// @Value con propiedades externas
@Component
public class AppProperties {

    @Value("${app.nombre:Mi Aplicacion}")
    private String nombre;

    @Value("${app.max-reintentos:3}")
    private int maxReintentos;

    @Value("${app.endpoints:#{null}}")
    private List<String> endpoints;
}
```

## Ejemplo práctico

```java
// application.properties
// app.timeout-segundos=30
// app.modo=PRODUCCION

@RestController
@RequestMapping("/api/config")
public class ConfigController {

    @Value("${app.timeout-segundos:60}")
    private int timeout;

    @Value("${app.modo:DESARROLLO}")
    private String modo;

    @GetMapping
    public Map<String, Object> obtener() {
        return Map.of("timeout", timeout, "modo", modo);
    }
}

@Service
class ProcesadorService {
    private final EmailSender sender;

    // @Qualifier para elegir implementación específica
    public ProcesadorService(
            @Qualifier("sendgridSender") EmailSender sender) {
        this.sender = sender;
    }
}
```

## Buenas prácticas

- Evita `@Autowired` sobre campos (field injection). Hace el código imposible de testear sin Spring y oculta las dependencias reales de la clase. Usa siempre inyección por constructor, que desde Spring 4.3 es implícita si hay un solo constructor.
- No abuses de `@Primary` para "sobreescribir" beans. Para reemplazar un bean por completo, usa `@ConditionalOnMissingBean` o `@ConditionalOnProperty` que son más explícitos y predecibles.
- Externaliza valores configurables con `@Value` en lugar de hardcodearlos. Si tienes muchas propiedades relacionadas, considera usar `@ConfigurationProperties` con una clase POJO tipada en lugar de múltiples `@Value`.

## Recursos
- [Baeldung - Spring @Autowired](https://www.baeldung.com/spring-autowire)
- [Baeldung - Spring @Qualifier](https://www.baeldung.com/spring-qualifier-annotation)
- [Spring Docs - @Value](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/value-annotations.html)
