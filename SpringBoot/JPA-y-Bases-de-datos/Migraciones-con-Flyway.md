---
title: "Migraciones con Flyway"
categoria: SpringBoot
subcategoria: JPA-y-Bases-de-datos
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, flyway, migraciones, base-de-datos, versionado, sql]
---

# Migraciones con Flyway

## ¿Qué es?

Flyway es una herramienta de migración de bases de datos que versiona y aplica cambios incrementales al esquema mediante scripts SQL ordenados. En lugar de depender de `spring.jpa.hibernate.ddl-auto=update` (que es impredecible y no apto para producción), Flyway te da control total sobre cada cambio estructural: creación de tablas, alteración de columnas, índices, datos semilla, y cualquier operación DDL/DML.

El funcionamiento es simple: Flyway mantiene una tabla de metadatos (`flyway_schema_history`) donde registra cada migración ejecutada. Al arrancar la aplicación, compara los scripts en `src/main/resources/db/migration/` contra esa tabla y ejecuta solo los pendientes, en orden. La convención de nombres es `V<version>__<descripcion>.sql` (doble guion bajo). Las versiones pueden ser números secuenciales (`V1`, `V2`) o timestamps (`V2024.01.15.10.30`).

Spring Boot integra Flyway automáticamente con solo agregar la dependencia `flyway-core` (incluida en `spring-boot-starter-data-jpa`, pero puedes agregarla explícitamente). La auto-configuración detecta el `DataSource` configurado y ejecuta las migraciones al iniciar. Si alguna migración falla, la aplicación no arranca, aplicando el principio de fail-fast.

## Sintaxis / Configuración

```xml
<!-- pom.xml: dependencia explícita de Flyway -->
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
<!-- Para PostgreSQL, MySQL, etc., agrega el driver JDBC de la BD -->
```

```sql
-- src/main/resources/db/migration/V1__crear_tabla_usuarios.sql
CREATE TABLE usuarios (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(150) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    fecha_creacion TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_usuarios_email ON usuarios(email);
```

```sql
-- V2__crear_tabla_roles.sql
CREATE TABLE roles (
    id BIGSERIAL PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE usuario_roles (
    usuario_id BIGINT NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,
    rol_id BIGINT NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    PRIMARY KEY (usuario_id, rol_id)
);
```

```sql
-- V3__datos_semilla.sql (migración de datos, no solo DDL)
INSERT INTO roles (nombre) VALUES
    ('ROLE_ADMIN'),
    ('ROLE_USER'),
    ('ROLE_MODERATOR');

INSERT INTO usuarios (username, email, password_hash)
VALUES ('admin', 'admin@empresa.com',
    '$2a$10$...'); -- hash bcrypt
```

```yaml
# application.yml: configuración de Flyway
spring:
  flyway:
    enabled: true
    baseline-on-migrate: true  # Útil en BD existentes
    locations: classpath:db/migration
    clean-disabled: true  # NUNCA permitir clean en producción
    validate-on-migrate: true
  jpa:
    hibernate:
      ddl-auto: validate  # Solo valida, no modifica esquema
```

## Ejemplo práctico

```sql
-- V1__estructura_base.sql
CREATE TABLE clientes (
    id BIGSERIAL PRIMARY KEY,
    nombre VARCHAR(150) NOT NULL,
    email VARCHAR(150) NOT NULL,
    telefono VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE productos (
    id BIGSERIAL PRIMARY KEY,
    codigo VARCHAR(20) NOT NULL UNIQUE,
    nombre VARCHAR(200) NOT NULL,
    precio DECIMAL(10,2) NOT NULL CHECK (precio > 0),
    stock INT NOT NULL DEFAULT 0
);
```

```sql
-- V2__agregar_columna_estado.sql
ALTER TABLE clientes ADD COLUMN IF NOT EXISTS
    estado VARCHAR(20) NOT NULL DEFAULT 'ACTIVO';

ALTER TABLE clientes ADD CONSTRAINT chk_cliente_estado
    CHECK (estado IN ('ACTIVO', 'INACTIVO', 'SUSPENDIDO'));
```

```sql
-- V3__tabla_auditoria_con_triggers.sql
CREATE TABLE auditoria (
    id BIGSERIAL PRIMARY KEY,
    tabla_afectada VARCHAR(100) NOT NULL,
    operacion VARCHAR(10) NOT NULL,
    datos JSONB,
    fecha TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Función trigger para auditoría automática
CREATE OR REPLACE FUNCTION auditar_cambios()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO auditoria (tabla_afectada, operacion, datos)
    VALUES (TG_TABLE_NAME, TG_OP, row_to_json(NEW));
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

## Buenas prácticas

- **Nunca modifiques una migración ya ejecutada en producción.** Flyway compara checksums; si modificas un archivo ya aplicado, la validación fallará. Siempre crea una nueva migración (`V4`, `V5`, etc.) que altere lo necesario.
- Activa `spring.flyway.clean-disabled=true` en todos los entornos, especialmente producción. El comando `clean` de Flyway borra TODO el esquema; un error de configuración no debería poder destruir tu base de datos.
- Mantén `spring.jpa.hibernate.ddl-auto=validate` cuando uses Flyway. Hibernate verificará que el mapeo de entidades coincida con el esquema real, pero nunca intentará modificarlo. La responsabilidad del DDL es exclusiva de Flyway.

## Recursos
- [Baeldung - Spring Boot with Flyway](https://www.baeldung.com/spring-boot-flyway)
- [Flyway Documentation](https://flywaydb.org/documentation/)
- [Spring Docs - Database Migration with Flyway](https://docs.spring.io/spring-boot/reference/data/migration.html#data.sql.datasource.migration.flyway)
