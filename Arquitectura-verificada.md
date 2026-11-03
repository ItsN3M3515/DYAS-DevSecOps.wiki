# Arquitectura verificada

## Separación de responsabilidades

La arquitectura hexagonal separa las reglas de reserva de HTTP y PostgreSQL. Una petición llega al controlador, que usa el puerto `GestionarReservas`. `ServicioReservas` aplica los casos de uso con el dominio y obtiene o guarda información mediante `RepositorioReservas`. El adaptador JPA implementa ese puerto. La configuración conecta estas piezas e inyecta el reloj usado para decidir la fecha actual.

```mermaid
flowchart LR
    web[Controlador REST] --> entrada[GestionarReservas]
    entrada --> servicio[ServicioReservas]
    servicio --> dominio[Reserva: reglas de negocio]
    servicio --> salida[RepositorioReservas]
    jpa[Adaptador JPA] -. implementa .-> salida
    jpa --> db[(PostgreSQL)]
```

Cambiar la persistencia debe requerir otro adaptador, preservando las reglas del dominio. Esa separación permite probar el negocio sin arrancar Spring ni una base de datos.

## Cuatro reglas automáticas

`ArquitecturaTest` importa las clases de producción y aplica estas reglas con ArchUnit:

| Regla del código | Condición que comprueba |
|---|---|
| `dominioNoDependeDeCapasExternas` | El dominio no depende de aplicación, adaptadores ni configuración. |
| `dominioNoDependeDeFrameworks` | El dominio no depende de Spring, JPA, Hibernate, Bean Validation ni Jackson. |
| `aplicacionSoloDependeDelDominioYDeSusPuertos` | La aplicación usa únicamente clases del dominio, de su propio paquete y de Java estándar. |
| `adaptadoresAisladosEntreSi` | Los adaptadores no se conocen entre sí y las dependencias respetan las capas; configuración queda como raíz de composición. |

La comprobación dedicada utiliza:

```sh
mvn -B -ntp test -Dtest=ArquitecturaTest -Dsurefire.failIfNoSpecifiedTests=false
```

El ejercicio 3 cambió temporalmente la validación de `registradaPor` en `Reserva` para llamar a `StringUtils.hasText`, de Spring. El [PR #4](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/4) quedó bloqueado por `dominioNoDependeDeFrameworks`: el [job fallido](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562185776/job/125675128201) identifica la llamada desde `Reserva.nueva` a `StringUtils.hasText`. El PR se cerró sin fusionar, conservando el diseño válido en `main`.

## Pruebas y cobertura

Las pruebas del dominio validan las reglas de reserva; las de aplicación usan un repositorio en memoria; las del controlador comprueban HTTP, validación, autenticación y roles. `ReservasApiIT` combina la aplicación con PostgreSQL real mediante Testcontainers. Docker debe estar disponible para ejecutar esa integración.

`mvn -B verify` ejecuta las pruebas unitarias e integración, genera el reporte JaCoCo y exige **al menos 80 % de cobertura de líneas del dominio**. Esta cifra es el umbral configurado. La ejecución local obtuvo 100 % de cobertura de líneas del dominio: 71 cubiertas y ninguna sin cubrir, según el reporte propio citado abajo.

## Objetivo de nivel de servicio (SLO)

`perf/slo.js` genera por defecto **20 iteraciones por segundo durante 30 segundos**. Todas las iteraciones consultan reservas; aproximadamente el 20 % además intenta crear y, si tiene éxito, cancela la reserva. Una respuesta 409 se considera un conflicto de negocio previsto, no un fallo del servicio.

| Medida | Condición para aprobar |
|---|---|
| Latencia | Percentil 95 menor de 500 ms |
| Peticiones fallidas | Proporción menor del 1 % |
| Comprobaciones funcionales de k6 | Proporción correcta mayor del 99 % |

El percentil 95 indica que aproximadamente el 95 % de las mediciones queda por debajo de ese tiempo. `scripts/slo.sh` ejecuta k6 dentro de la red de Compose y conserva su salida en [`slo.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/slo.txt). En CD se publica como `reporte-slo`. Incumplir un umbral hace fallar la verificación; no se resuelve bajando la exigencia.

## Evidencia propia

| Identificador | Comprobación | Resultado y evidencia |
|---|---|---|
| AR-01 | `mvn -B -ntp verify` local | COMPROBADO EN LOCAL: `BUILD SUCCESS`; 60 casos unitarios/arquitectura y 4 de integración, todos sin fallos, errores u omitidos. Log: [`paso-2-maven-verify.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-2-maven-verify.log). |
| AR-02 | ArchUnit en verde | COMPROBADO EN LOCAL en ejecución dedicada: cuatro reglas, cero fallos, errores u omitidos; `BUILD SUCCESS`. Log: [`paso-2-arquitectura.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-2-arquitectura.log). También aprobó el [job base de GitHub](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942/job/125673245022). |
| AR-03 | Cobertura del dominio | COMPROBADO EN LOCAL: 71 líneas cubiertas y 0 sin cubrir, 100 % de cobertura de líneas; supera el umbral configurado de 80 %. Fuentes: [`jacoco.csv`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/jacoco.csv) y [`paso-2-resumen.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-2-resumen.json). |
| AR-04 | ArchUnit en rojo, ejercicio 3 | COMPROBADO EN GITHUB: [PR #4](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/4), commit `28096c29ded0d4105ce67f0b4ef4ba8046f718b2`; [fallo por la dependencia de Spring](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562185776/job/125675128201). |
| AR-05 | Conservación del estado válido | PR #4 cerrado sin fusionar: la violación no entró a `main`. El [baseline válido](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942/job/125673245022) está en verde. Se documenta rechazo del cambio, no una fusión seguida de corrección. |
| AR-06 | SLO del entorno desplegado por CD | COMPROBADO: commit `60bf8bf`; `v1.0.0` ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566023549)) p95 6,64 ms, fallos 0 %, 853/853 checks; `v1.0.1` ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566783037)) p95 6,52 ms, 0 %, 800/800. Artefactos en [`slo.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/slo.txt) de cada ejecución ([41566023549](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/github/41566023549/slo/slo.txt), [41566783037](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/github/41566783037/slo/slo.txt), [41569088390](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/github/41569088390/slo/slo.txt)). El resultado local se registra por separado en AR-08. |
| AR-07 | Demostración de SLO en rojo | OPCIONAL, no realizado. La rúbrica pide el SLO ejecutado contra el entorno desplegado (AR-06); la reversión automática del ejercicio 5 no se forzó y la reversión se acreditó de forma manual en [[Reversión|Reversion]]. |
| AR-08 | SLO local contra `reservas:local` | COMPROBADO EN LOCAL: 600 iteraciones a 20/s durante 30 s, 854 peticiones y 854 checks; p95 6,78 ms <500 ms, fallos 0 % <1 %, checks 100 % >99 %. Logs: [`paso-4-slo-local.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-4-slo-local.log) y [`slo.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/slo.txt). |

AR-01 finalizó el **2 de noviembre de 2026 a las 20:31:15 de Bogotá (3 de noviembre, 01:31:15 UTC)**. AR-02 local finalizó a las **20:31:37 de Bogotá (3 de noviembre, 01:31:37 UTC)**. El PR de arquitectura en rojo y el baseline de GitHub ya están acreditados; el SLO del despliegue mediante GitHub sigue pendiente. El 100 % de cobertura indicado corresponde a líneas del dominio y no implica cobertura total de ramas ni ausencia de defectos. El SLO local acredita esa carga y ese entorno durante 30 segundos, sin demostrar capacidad sostenida de producción.

## Límite conocido

ADR-001 advierte que consultar cruces y guardar no constituye una única operación transaccional: dos peticiones simultáneas podrían crear reservas cruzadas. La existencia de pruebas y de un SLO no demuestra que ese caso concurrente esté resuelto.

Fuentes: [ADR-001](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/docs/adr/ADR-001-arquitectura-hexagonal.md), [ArchUnit](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/src/test/java/edu/unisabana/dyas/reservas/ArquitecturaTest.java), [Maven](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/pom.xml), [SLO](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/perf/slo.js).
