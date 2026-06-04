---
title: "Profiles y Entornos"
categoria: SpringBoot
subcategoria: Configuracion
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, profiles, entornos, desarrollo, produccion, configuracion]
---

# Profiles y Entornos

## ¿Qué es?

Los profiles de Spring Boot permiten tener configuraciones diferentes para distintos entornos de ejecución (desarrollo, testing, staging, producción) manteniendo un único código base. Un profile es simplemente un identificador lógico (`dev`, `test`, `prod`) que activa un conjunto de beans y archivos de configuración específicos. Los archivos siguen la convención `application-{profile}.yml` (ej: `application-dev.yml`, `application-prod.yml`).

La activación de profiles puede hacerse de múltiples formas: mediante la propiedad `spring.profiles.active` en `application.yml`, con la variable de entorno `SPRING_PROFILES_ACTIVE=prod`, con el argumento de línea de comandos `--spring.profiles.active=prod`, o programáticamente con `SpringApplication.setAdditionalProfiles()`. En producción, la mejor práctica es usar variables de entorno en el despliegue (Docker, Kubernetes, cloud) para que el mismo artefacto se comporte diferente según el entorno.

La anotación `@Profile` a nivel de bean condiciona la creación de beans a profiles activos. Puedes aplicar lógica booleana: `@Profile("dev")` (solo en dev), `@Profile("!prod")` (todos menos prod), `@Profile("dev | test")` (dev o test). Esto es poderoso para tener beans que solo existen en ciertos entornos: por ejemplo, un bean que carga datos de prueba solo en desarrollo, o un cliente HTTP que apunta a un mock en testing y al servicio real en producción.

Spring Boot soporta "profile groups", una característica que permite definir grupos de profiles que se activan juntos. Por ejemplo, puedes definir el grupo `production` que active automáticamente los profiles `proddb`, `prodmetrics` y `prodlogging`. Esto simplifica la gestión cuando tienes muchos profiles especializados.

## Sintaxis / Configuración

```yaml
# application.yml - Configuración base compartida
spring:
  application:
    name: mi-aplicacion
  jpa:
    open-in-view: false
    properties:
      hibernate:
        format_sql: true

server:
  port: 8080

---
# application-dev.yml - Entorno de desarrollo local
spring:
  config:
    activate:
      on-profile: dev
  datasource:
    url: jdbc:h2:mem:devdb
    username: sa
    password:
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
  h2:
    console:
      enabled: true

logging:
  level:
    root: DEBUG
    com.miempresa: TRACE

app:
  url-api-externa: https://sandbox.api-terceros.com

---
# application-prod.yml - Entorno de producción
spring:
  config:
    activate:
      on-profile: prod
  datasource:
    url: ${DATABASE_URL}
    username: ${DATABASE_USER}
    password: ${DATABASE_PASSWORD}
    hikari:
      maximum-pool-size: 50
      minimum-idle: 10
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false

logging:
  level:
    root: WARN
    com.miempresa: INFO

app:
  url-api-externa: https://api.produccion-terceros.com

---
# application-test.yml - Entorno de testing
spring:
  config:
    activate:
      on-profile: test
  datasource:
    url: jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1
  jpa:
    hibernate:
      ddl-auto: create-drop

logging:
  level:
    root: INFO
```

```java
// Beans condicionados por profile
@Configuration
public class EntornoConfig {

    @Bean
    @Profile("dev")
    public CommandLineRunner inicializarDatosPrueba(
            ProductoRepository repo) {
        return args -> {
            repo.save(new Producto("Producto Demo 1",
                new BigDecimal("99.99")));
            repo.save(new Producto("Producto Demo 2",
                new BigDecimal("149.99")));
            System.out.println("Datos de prueba cargados");
        };
    }

    @Bean
    @Profile("!dev")
    public CommandLineRunner verificarConexionBD(
            DataSource dataSource) {
        return args -> {
            try (Connection conn = dataSource.getConnection()) {
                System.out.println("Conexión a BD establecida: " +
                    conn.getMetaData().getURL());
            }
        };
    }
}

// Servicio con implementación diferente por entorno
public interface NotificacionService {
    void enviar(String mensaje);
}

@Service
@Profile("dev | test")
class NotificacionDevService implements NotificacionService {
    private static final Logger log =
        LoggerFactory.getLogger(NotificacionDevService.class);

    @Override
    public void enviar(String mensaje) {
        log.info("[DEV] Notificación simulada: {}", mensaje);
    }
}

@Service
@Profile("prod")
class NotificacionProdService implements NotificacionService {
    private final EmailSender emailSender;

    public NotificacionProdService(EmailSender emailSender) {
        this.emailSender = emailSender;
    }

    @Override
    public void enviar(String mensaje) {
        emailSender.enviarEmail("notificaciones@empresa.com",
            mensaje);
    }
}
```

## Ejemplo práctico

```yaml
# application.yml con profile groups
spring:
  profiles:
    group:
      desarrollo:
        - "dev"
        - "swagger"
        - "datos-prueba"
      produccion:
        - "prod"
        - "metrictas-prometheus"
        - "tracing-zipkin"
      staging:
        - "prod"      # Usa config de BD de prod
        - "sandbox"   # Pero APIs externas en sandbox

# Activar con: SPRING_PROFILES_ACTIVE=desarrollo
```

```java
// Acceso programático al profile activo
@RestController
@RequestMapping("/api/info")
public class InfoController {

    private final Environment environment;

    public InfoController(Environment environment) {
        this.environment = environment;
    }

    @GetMapping("/entorno")
    public Map<String, Object> infoEntorno() {
        return Map.of(
            "profilesActivos",
                environment.getActiveProfiles(),
            "entornoProduccion",
                environment.acceptsProfiles(
                    Profiles.of("prod")),
            "aplicacion",
                environment.getProperty(
                    "spring.application.name")
        );
    }
}
```

```bash
# Diferentes formas de activar profiles:
# 1. Variable de entorno (recomendado en producción)
export SPRING_PROFILES_ACTIVE=prod

# 2. Argumento JVM
java -Dspring.profiles.active=prod -jar app.jar

# 3. Argumento de línea de comandos
java -jar app.jar --spring.profiles.active=prod,metrics

# 4. En application.yml (base)
spring:
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}  # default: dev

# 5. En Docker Compose
services:
  app:
    environment:
      - SPRING_PROFILES_ACTIVE=prod
```

## Buenas prácticas

- Siempre define un profile por defecto con un valor sensato (`dev`) usando `${SPRING_PROFILES_ACTIVE:dev}`. Esto evita que un despliegue accidental sin variable de entorno termine corriendo con la configuración de producción en un lugar equivocado.
- Mantén las credenciales y URLs de producción en variables de entorno, no en `application-prod.yml` hardcodeado. El archivo de profile de producción debe referenciar variables (`${DATABASE_URL}`), no contener valores secretos. Esto permite que el mismo archivo funcione en staging y producción con diferentes valores de entorno.
- Usa `@Profile("!dev")` con moderación. La negación puede volverse confusa cuando tienes muchos profiles. Es más claro listar explícitamente los profiles donde un bean debe existir que excluir uno.

## Recursos
- [Baeldung - Spring Profiles](https://www.baeldung.com/spring-profiles)
- [Spring Docs - Profiles](https://docs.spring.io/spring-boot/reference/features/profiles.html)
