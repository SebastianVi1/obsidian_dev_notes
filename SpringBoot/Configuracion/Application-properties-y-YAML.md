---
title: "Application Properties y YAML"
categoria: SpringBoot
subcategoria: Configuracion
nivel: basico
fecha: 2026-06-03
tags: [springboot, java, configuracion, properties, yaml, server-port, datasource, logging]
---

# Application Properties y YAML

## ¿Qué es?

Spring Boot externaliza la configuración de la aplicación en archivos como `application.properties` o `application.yml`, permitiendo modificar el comportamiento de la aplicación sin recompilar el código. Esta filosofía sigue el principio del "12-Factor App": la configuración debe estar separada del código. Spring detecta automáticamente estos archivos en `src/main/resources/` y los carga al iniciar.

El formato YAML (`application.yml`) es generalmente preferido sobre `.properties` para archivos de configuración más grandes porque su estructura jerárquica con indentación elimina la repetición de prefijos largos. Por ejemplo, `spring.datasource.url`, `spring.datasource.username`, `spring.datasource.password` se convierten en un bloque anidado bajo `spring.datasource:`. Además, YAML soporta listas, mapas y referencias internas con anclajes (`&` y `*`), lo que `.properties` no puede hacer.

Spring tiene un orden de prioridad bien definido para la configuración (de menor a mayor): valores por defecto, `application.properties`, `application-{profile}.properties`, variables de entorno (`SPRING_DATASOURCE_URL`), argumentos de línea de comandos (`--server.port=9090`), y propiedades de sistema Java (`-Dserver.port=9090`). Esta jerarquía permite anular cualquier propiedad en entornos específicos sin modificar el archivo base. Las propiedades más comunes que todo proyecto configura incluyen `server.port`, `spring.datasource.*`, `spring.jpa.*` y los niveles de `logging.level.*`.

## Sintaxis / Configuración

```properties
# application.properties tradicional
server.port=8080
server.servlet.context-path=/api

spring.datasource.url=jdbc:postgresql://localhost:5432/mi_db
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

logging.level.root=INFO
logging.level.com.miempresa=DEBUG
logging.file.name=logs/aplicacion.log
logging.pattern.console=%d{yyyy-MM-dd HH:mm:ss} %-5level %logger{36} - %msg%n
```

```yaml
# El equivalente en application.yml (recomendado)
server:
  port: 8080
  servlet:
    context-path: /api

spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/mi_db
    username: postgres
    password: ${DB_PASSWORD}
    driver-class-name: org.postgresql.Driver
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      idle-timeout: 300000
      connection-timeout: 20000
      max-lifetime: 1200000

  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.PostgreSQLDialect
        jdbc:
          batch_size: 25
        order_inserts: true
        order_updates: true

logging:
  level:
    root: INFO
    com.miempresa: DEBUG
    org.springframework.security: TRACE
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE
  file:
    name: logs/aplicacion.log
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss} %-5level %logger{36} - %msg%n"
```

## Ejemplo práctico

```java
// Clase tipada con @ConfigurationProperties
@Configuration
@ConfigurationProperties(prefix = "app")
@Validated
public class AppProperties {

    @NotBlank
    private String nombre;

    @Min(1)
    @Max(365)
    private int diasExpiracionToken = 7;

    private Seguridad seguridad = new Seguridad();
    private Email email = new Email();

    // Clases anidadas para agrupar propiedades relacionadas
    public static class Seguridad {
        private int maxIntentosLogin = 5;
        private int duracionBloqueoMinutos = 30;

        // getters y setters
        public int getMaxIntentosLogin() { return maxIntentosLogin; }
        public void setMaxIntentosLogin(int maxIntentosLogin) {
            this.maxIntentosLogin = maxIntentosLogin;
        }
        public int getDuracionBloqueoMinutos() {
            return duracionBloqueoMinutos;
        }
        public void setDuracionBloqueoMinutos(int duracion) {
            this.duracionBloqueoMinutos = duracion;
        }
    }

    public static class Email {
        private String host = "smtp.empresa.com";
        private int port = 587;
        private String username;

        // getters y setters...
    }

    // getters y setters...
}
```

```yaml
# application.yml con propiedades personalizadas
app:
  nombre: "Gestión de Pedidos v2"
  dias-expiracion-token: 14
  seguridad:
    max-intentos-login: 3
    duracion-bloqueo-minutos: 15
  email:
    host: smtp.mailgun.org
    port: 587
    username: ${MAIL_USERNAME}

---
# Uso de anclajes YAML (referencias internas)
defaults: &defaults
  timeout: 30
  retries: 3

servicio-uno:
  <<: *defaults
  url: https://api.uno.com

servicio-dos:
  <<: *defaults
  url: https://api.dos.com
  retries: 5  # Sobrescribe el valor del anclaje
```

## Buenas prácticas

- Usa `@ConfigurationProperties` con clases POJO tipadas en lugar de dispersar `@Value` por todo el código. Te da validación con Bean Validation, auto-completado en IDEs (con `spring-boot-configuration-processor`), y agrupa propiedades relacionadas en un solo lugar.
- Nunca hardcodees credenciales en `application.properties`. Usa variables de entorno (`${DB_PASSWORD}`), servicios de secretos (Vault, AWS Secrets Manager), o al menos archivos externos con `spring.config.import=optional:secrets.properties`.
- Configura HikariCP explícitamente con tamaños de pool adecuados para tu carga. La fórmula general es: `pool-size = (core-count * 2) + effective-disk-count`. Monitorea con `spring.datasource.hikari.metrics-tracker-factory` expuesto a Micrometer.

## Recursos
- [Baeldung - Properties with Spring Boot](https://www.baeldung.com/properties-with-spring)
- [Baeldung - @ConfigurationProperties](https://www.baeldung.com/configuration-properties-in-spring-boot)
- [Spring Docs - Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
