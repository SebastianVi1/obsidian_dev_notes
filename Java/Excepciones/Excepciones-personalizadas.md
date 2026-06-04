---
title: "Excepciones Personalizadas"
categoria: Java
subcategoria: Excepciones
nivel: intermedio
fecha: 2026-06-03
tags: [java, excepciones, personalizadas, custom-exceptions, checked, unchecked]
---

# Excepciones Personalizadas

## ¿Qué es?

Crear excepciones personalizadas en Java permite modelar errores específicos del dominio de la aplicación, haciendo el código más expresivo y facilitando el manejo de errores contextualizado. En lugar de usar excepciones genéricas como `RuntimeException("algo falló")`, se define una jerarquía de excepciones propias que comunican con precisión qué falló y por qué.

Para crear una checked exception personalizada, se extiende `Exception` (directa o indirectamente). Para una unchecked, se extiende `RuntimeException`. La convención es proporcionar al menos dos constructores: uno que recibe un mensaje (`String message`) y otro que recibe mensaje y causa (`String message, Throwable cause`). Esto sigue el patrón de las excepciones estándar de Java.

Las buenas prácticas al diseñar excepciones personalizadas incluyen: (1) usar nombres que terminen en "Exception" y describan claramente el problema; (2) incluir información contextual relevante como campos (ej. `SaldoInsuficienteException` podría incluir el saldo actual y el monto solicitado); (3) serializar correctamente (definir `serialVersionUID` si es checked, ya que `Exception` implementa `Serializable`); (4) decidir si debe ser checked o unchecked según si el caller puede razonablemente recuperarse del error (checked) o si es un error de programación (unchecked). En aplicaciones modernas hay una tendencia a preferir unchecked exceptions para evitar el ruido de `throws` y capturas forzadas.

## Sintaxis

```java
// Checked exception personalizada
public class SaldoInsuficienteException extends Exception {
    private final double saldoActual;
    private final double montoSolicitado;

    public SaldoInsuficienteException(double saldoActual, double montoSolicitado) {
        super(String.format(
            "Saldo insuficiente: actual=%.2f, solicitado=%.2f, faltante=%.2f",
            saldoActual, montoSolicitado, montoSolicitado - saldoActual));
        this.saldoActual = saldoActual;
        this.montoSolicitado = montoSolicitado;
    }

    public double getSaldoActual() { return saldoActual; }
    public double getMontoSolicitado() { return montoSolicitado; }
}

// Unchecked exception personalizada
public class ValidacionNegocioException extends RuntimeException {
    private final String codigoError;

    public ValidacionNegocioException(String codigoError, String mensaje) {
        super(String.format("[%s] %s", codigoError, mensaje));
        this.codigoError = codigoError;
    }

    public ValidacionNegocioException(String codigoError, String mensaje, Throwable cause) {
        super(String.format("[%s] %s", codigoError, mensaje), cause);
        this.codigoError = codigoError;
    }

    public String getCodigoError() { return codigoError; }
}
```

## Ejemplo práctico

```java
// Jerarquía de excepciones de dominio
public abstract class AplicacionException extends RuntimeException {
    private final String modulo;
    private final String operacion;

    public AplicacionException(String modulo, String operacion, String mensaje) {
        super(String.format("[%s.%s] %s", modulo, operacion, mensaje));
        this.modulo = modulo;
        this.operacion = operacion;
    }

    public String getModulo() { return modulo; }
    public String getOperacion() { return operacion; }
}

public class RecursoNoEncontradoException extends AplicacionException {
    private final String idRecurso;

    public RecursoNoEncontradoException(String modulo, String recurso, String id) {
        super(modulo, "buscar", String.format("%s con ID '%s' no encontrado", recurso, id));
        this.idRecurso = id;
    }

    public RecursoNoEncontradoException(String modulo, String recurso, String id, Throwable cause) {
        super(modulo, "buscar", String.format("%s con ID '%s' no encontrado", recurso, id));
        this.idRecurso = id;
        initCause(cause);
    }

    public String getIdRecurso() { return idRecurso; }
}

public class ServicioPago {
    public void procesarPago(double monto) {
        if (monto <= 0) {
            throw new ValidacionNegocioException(
                "PAG-001", "El monto debe ser mayor a cero");
        }
        // lógica de pago...
    }
}

public class App {
    public static void main(String[] args) {
        ServicioPago servicio = new ServicioPago();
        try {
            servicio.procesarPago(-100);
        } catch (ValidacionNegocioException e) {
            System.out.println("Error de negocio: " + e.getMessage());
            System.out.println("Código: " + e.getCodigoError());
        } catch (AplicacionException e) {
            System.out.printf("Error en módulo %s: %s%n", e.getModulo(), e.getMessage());
        }
    }
}
```

## Errores comunes

- Crear excepciones personalizadas sin añadir valor semántico (sin campos adicionales ni mensajes descriptivos), cuando `IllegalArgumentException` o `IllegalStateException` serían suficientes.
- Usar checked exceptions para validaciones de entrada del usuario. Esto obliga a cada caller a envolver en try-catch un error que debería ser responsabilidad del que recibe la entrada.
- Olvidar que las excepciones checked deben declararse en `throws` o manejarse localmente.
- No sobreescribir constructores estándar con mensaje y causa, limitando la capacidad de encadenar excepciones.

## Recursos
- [Baeldung - Java Custom Exceptions](https://www.baeldung.com/java-new-custom-exception)
- [Oracle Java Docs - Creating Exception Classes](https://docs.oracle.com/javase/tutorial/essential/exceptions/creating.html)
- [Baeldung - When to Use Checked vs Unchecked](https://www.baeldung.com/java-exceptions-checked-vs-unchecked)
