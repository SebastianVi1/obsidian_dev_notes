---
title: "Transacciones ACID"
categoria: SpringBoot
subcategoria: JPA-y-Bases-de-datos
nivel: intermedio
fecha: 2026-06-03
tags: [springboot, java, transacciones, transactional, acid, propagation, isolation]
---

# Transacciones ACID

## ¿Qué es?

Una transacción es una unidad de trabajo atómica en una base de datos que agrupa múltiples operaciones bajo las propiedades ACID: Atomicidad (todo o nada), Consistencia (el sistema pasa de un estado válido a otro), Aislamiento (transacciones concurrentes no se interfieren) y Durabilidad (datos confirmados sobreviven a caídas del sistema). Spring abstrae la gestión de transacciones mediante `@Transactional`, que delega en un `PlatformTransactionManager` (generalmente `JpaTransactionManager`).

`@Transactional` puede aplicarse a nivel de clase (afecta todos los métodos públicos) o a nivel de método individual. Internamente, Spring crea un proxy AOP alrededor del bean que abre la transacción antes del método, la confirma (commit) si el método retorna exitosamente, o la revierte (rollback) si se lanza una excepción no chequeada (`RuntimeException`) o un `Error`. Las excepciones chequeadas (`Exception`) no disparan rollback por defecto, pero puedes configurarlo con `rollbackFor`.

El nivel de **propagación** define cómo se comporta una transacción cuando es invocada desde otra transacción existente. `REQUIRED` (por defecto) se une a la transacción existente o crea una nueva. `REQUIRES_NEW` siempre crea una nueva transacción suspendiendo la actual, útil para operaciones de auditoría que deben confirmarse incluso si la transacción principal falla. `MANDATORY` exige una transacción existente (lanza excepción si no hay). `NESTED` crea un savepoint dentro de la transacción actual.

El nivel de **aislamiento** controla qué tanto una transacción ve los cambios de otras transacciones concurrentes. Los niveles estándar son: `READ_UNCOMMITTED` (permite lecturas sucias), `READ_COMMITTED` (por defecto en PostgreSQL y SQL Server, evita lecturas sucias), `REPEATABLE_READ` (por defecto en MySQL, evita lecturas sucias y no repetibles), `SERIALIZABLE` (máximo aislamiento, menor concurrencia).

## Sintaxis / Configuración

```java
@Service
@Transactional  // Todos los métodos públicos heredan esta configuración
public class PedidoService {

    private final PedidoRepository pedidoRepo;
    private final ProductoRepository productoRepo;
    private final AuditoriaService auditoriaService;

    // @Transactional con configuración específica
    @Transactional(
        propagation = Propagation.REQUIRED,
        isolation = Isolation.READ_COMMITTED,
        timeout = 30,
        readOnly = false,
        rollbackFor = {NegocioException.class, SQLException.class},
        noRollbackFor = {OptimisticLockException.class}
    )
    public Pedido crearPedido(CrearPedidoDTO dto) {

        // 1. Validar stock (puede lanzar NegocioException -> rollback)
        for (ItemDTO item : dto.items()) {
            Producto producto = productoRepo
                .findByIdWithLock(item.productoId());
            if (producto.getStock() < item.cantidad()) {
                throw new NegocioException(
                    "Stock insuficiente: " + producto.getNombre());
            }
            producto.reducirStock(item.cantidad());
            productoRepo.save(producto);
        }

        // 2. Crear pedido
        Pedido pedido = Pedido.from(dto);
        Pedido guardado = pedidoRepo.save(pedido);

        // 3. Auditoría en transacción separada
        // Se confirma aunque falle el paso 2 (hipotéticamente)
        auditoriaService.registrar("PEDIDO_CREADO", guardado.getId());

        return guardado;
    }
}
```

```java
@Service
public class AuditoriaService {

    // REQUIRES_NEW: siempre nueva transacción,
    // se confirma independientemente
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void registrar(String accion, Long entidadId) {
        AuditoriaLog log = new AuditoriaLog();
        log.setAccion(accion);
        log.setEntidadId(entidadId);
        log.setTimestamp(LocalDateTime.now());
        auditoriaRepo.save(log);
    }

    // readOnly = true: optimización, deshabilita dirty checking
    @Transactional(readOnly = true)
    public List<AuditoriaLog> consultarUltimas(int n) {
        return auditoriaRepo.findTopN(n);
    }
}
```

## Ejemplo práctico

```java
@Service
public class TransferenciaService {

    private final CuentaRepository cuentaRepo;

    // Transacción con bloqueo pesimista para evitar race conditions
    @Transactional(isolation = Isolation.REPEATABLE_READ)
    public void transferir(String origen, String destino,
                           BigDecimal monto) {

        // Bloqueo pesimista: SELECT ... FOR UPDATE
        Cuenta ctaOrigen = cuentaRepo
            .findByNumeroWithLock(origen)
            .orElseThrow(() -> new NegocioException(
                "Cuenta origen no encontrada"));

        Cuenta ctaDestino = cuentaRepo
            .findByNumeroWithLock(destino)
            .orElseThrow(() -> new NegocioException(
                "Cuenta destino no encontrada"));

        if (ctaOrigen.getSaldo().compareTo(monto) < 0) {
            throw new NegocioException("Saldo insuficiente");
        }

        ctaOrigen.setSaldo(ctaOrigen.getSaldo().subtract(monto));
        ctaDestino.setSaldo(ctaDestino.getSaldo().add(monto));

        cuentaRepo.save(ctaOrigen);
        cuentaRepo.save(ctaDestino);
        // Ambas operaciones se confirman o ninguna: atomicidad
    }
}

// Repositorio con bloqueo pesimista
public interface CuentaRepository
        extends JpaRepository<Cuenta, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT c FROM Cuenta c WHERE c.numero = :numero")
    Optional<Cuenta> findByNumeroWithLock(@Param("numero") String numero);
}
```

## Buenas prácticas

- Anota con `@Transactional` solo las clases de la capa de servicio, nunca los controladores ni repositorios. Los controladores no deben gestionar transacciones y los repositorios ya operan dentro de la transacción iniciada por el servicio.
- Marca los métodos de solo lectura con `@Transactional(readOnly = true)`. Hibernate optimiza la sesión omitiendo el dirty checking (no compara snapshots de estado) y los drivers JDBC pueden optimizar las conexiones de solo lectura.
- Evita llamar a un método `@Transactional` desde otro método de la misma clase. Como Spring usa proxies AOP, las llamadas internas no pasan por el proxy y la anotación es ignorada. Si necesitas reusar lógica transaccional, extráela a otro bean.

## Recursos
- [Baeldung - Spring @Transactional](https://www.baeldung.com/transaction-configuration-with-jpa-and-spring)
- [Vlad Mihalcea - Transaction propagation levels](https://vladmihalcea.com/spring-transaction-propagation/)
- [Spring Docs - Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html)
