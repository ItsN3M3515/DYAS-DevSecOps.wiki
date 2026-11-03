# Inicio

> Entrega individual de Pablo Andres Tamayo Gonzalez. Cada sección enlaza las ejecuciones de GitHub Actions y los archivos de evidencia guardados en este Wiki (carpeta `evidencia/`).

Este taller aplica DevSecOps a una API de reservas de salas de estudio: cada cambio debe compilar, pasar las pruebas y los controles de seguridad, respetar la arquitectura y, después del despliegue, superar una prueba funcional y de rendimiento. El propósito es explicar y demostrar esas condiciones con ejecuciones del repositorio del trabajo.

Repositorio del trabajo: [ItsN3M3515/DYAS-DevSecOps](https://github.com/ItsN3M3515/DYAS-DevSecOps).

## Integrantes

| Nombre completo | Correo institucional |
|---|---|
| Pablo Andres Tamayo Gonzalez | pablotago@unisabana.edu.co |

La entrega es individual. El [PR #1 de preparación](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/1) se fusionó en `202f2ae` y desplegó por CD ([41569088390](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41569088390)). Excepción por trabajo individual: GitHub no permite que el autor apruebe su propio PR y no hay un segundo colaborador. El 3 de noviembre de 2026 el estudiante bajó temporalmente a 0 las aprobaciones requeridas de `proteger-main`, fusionó el PR #1 (commit `202f2ae`, 02:55 UTC) con los cinco checks obligatorios en verde y restauró de inmediato la regla a 1 aprobación, sin bypass. Estado restaurado: [`paso-10-ruleset-despues.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-10-ruleset-despues.json).

## Sistema estudiado

El código configura Java 21 y Spring Boot 4.1.1, con PostgreSQL como persistencia y Maven para la construcción. La API permite crear, consultar y cancelar reservas. El rol CONSULTA puede consultar; el rol GESTOR también puede crear y cancelar. Las reglas del dominio validan formato de sala, correo institucional, fecha, horario, duración y cruces de reservas activas.

Las tecnologías y comportamientos anteriores están descritos en el código. Su funcionamiento en el entorno de trabajo se acredita mediante las evidencias siguientes.

## Preparación comprobada

En el paso 1 se creó el fork del trabajo y se confirmó su repositorio padre: `CesarAVegaF312/DYAS-DevSecOps`. Se recuperaron los cinco commits de la rama `main` original y el archivo original `.env.example`. La copia local contiene además referencias de otras ramas o checkpoints: el recuento de todas las referencias alcanza ocho commits y no debe confundirse con los cinco de `main`. Los 59 archivos que ya estaban presentes conservaron su contenido durante esa recuperación.

Se instalaron Java **21.0.12.1** y Apache Maven **3.9.16** de forma nativa. Java 27 continúa como versión predeterminada del sistema; para este proyecto se selecciona Java 21 en el entorno de ejecución.

En el paso 3 se construyó correctamente `reservas:local`, y tanto la API como PostgreSQL quedaron saludables en Compose. El proceso de aplicación ejecuta con UID 10001. La prueba de humo verificó salud, versión `local`, rechazo 401 sin credenciales y creación, consulta y cancelación de una reserva. Las pruebas HTTP adicionales confirmaron que CONSULTA puede listar (200), no puede crear (403), y que GESTOR tampoco puede acceder a `/actuator/env` (403).

En el paso 4 la prueba local de k6 completó 600 iteraciones a 20 por segundo durante 30 segundos: 854 peticiones y 854 checks, p95 de 6,78 ms, 0 % de peticiones fallidas y 100 % de checks correctos. SCA finalizó con código 0 y sin hallazgos en `pom.xml`; el análisis inicial de Gitleaks finalizó con código 0, ocho commits analizados y sin filtraciones detectadas. El control crítico de imagen aprobó con código 0, pero su reporte completo contiene **31 hallazgos: 27 MEDIUM y 4 LOW**, sin HIGH ni CRITICAL. El SBOM contiene **222 componentes en su arreglo `components` y un componente raíz en `metadata`**. Son resultados locales; la evidencia de GitHub se registra por separado.

En el paso 5 se desplegaron y verificaron localmente `1.0.0-v1` y `1.0.0-v2`; después se volvió a `1.0.0-v1`, con versión comprobada y humo aprobado. Pedir deliberadamente la versión esperada `9.9.9` produjo el fallo previsto, con código de salida 1.

En GitHub, la [ejecución base de CI](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942) terminó con los cinco jobs aprobados y sus cinco artefactos. El ruleset de `main` está activo: exige una aprobación independiente y cinco checks, bloquea force pushes y borrado, y no tiene bypass. Dependabot tiene alertas y actualizaciones de seguridad activas; los workflows de colaboradores externos requieren aprobación. Los [PR #2](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/2), [#3](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/3), [#4](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/4) y [#5](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/5) demostraron los bloqueos previstos y quedaron cerrados sin fusionar.

Powerstation fue elegido para el despliegue. El runner `dyas-powerstation` 2.338.2 está registrado y el environment `produccion` configurado. El dueño completó la instalación del servicio: está **activo y habilitado**, ejecuta como `pablo`, y GitHub muestra el runner **online y libre** (ID 2; etiquetas `self-hosted`, `Linux`, `X64`, `dyas`). La variable de repositorio se comprobó como **`DESPLIEGUE=activo`**. Evidencia actual: [`paso-8-servicio-verificado.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-servicio-verificado.txt), [`paso-8-runner-online.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-runner-online.json) y [`estado-taller.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/estado-taller.json). El 3 de noviembre (UTC) se desplegaron desde GitHub `v1.0.0` ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566023549)) y `v1.0.1` ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566783037)) y se revirtió manualmente a `1.0.0` ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41567504485)), todo con éxito; ver [[Despliegue]] y [[Reversión|Reversion]]. Las releases se lanzaron por tag antes de fusionar el PR #1; el [PR #1](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/1) se fusionó en `202f2ae` y su push a `main` desplegó `1.0.0+sha.202f2ae` ([41569088390](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41569088390)).

## Páginas de la entrega

- [[El pipeline|El-pipeline]]: funcionamiento de CI/CD, umbrales y artefactos.
- [[Arquitectura verificada|Arquitectura-verificada]]: dependencias permitidas, ArchUnit, cobertura y SLO.
- [[Controles de seguridad|Controles-de-seguridad]]: cuatro PR bloqueados, evidencias y explicación de los hallazgos.
- [[Despliegue]]: runner online, servicio activo/habilitado y despliegue habilitado; `v1.0.0` y `v1.0.1` desplegados desde GitHub con humo y SLO aprobados.
- [[Reversión|Reversion]]: ensayo local aprobado y reversión manual de GitHub `1.0.1` → `1.0.0` aprobada.
- [[Reflexión final|Reflexion-final]]: respuestas técnicas y resultados observados; valoración personal en borrador, pendiente de reescritura.

## Índice de evidencias

| Identificador | Evidencia requerida | Resultado y enlace |
|---|---|---|
| IN-01 | Construcción y pruebas locales con `mvn -B -ntp verify` | COMPROBADO EN LOCAL: `BUILD SUCCESS`, 60 casos unitarios/arquitectura y 4 de integración; cero fallos, errores u omitidos. Cobertura de líneas del dominio: 100 % (71/71). Log: [`paso-2-maven-verify.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-2-maven-verify.log); resumen: [`paso-2-resumen.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-2-resumen.json). |
| IN-02 | API y PostgreSQL sanos tras iniciar con Compose | COMPROBADO EN LOCAL: ambos saludables, UID 10001, humo aprobado y autorización 200/403 comprobada. Evidencia: [`paso-3-servicios.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-3-servicios.txt), [`paso-3-usuario-contenedor.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-3-usuario-contenedor.txt), [`paso-3-humo.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-3-humo.log) y [`paso-3-roles.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-3-roles.json). |
| IN-03 | Cinco jobs de CI y reportes | COMPROBADO EN GITHUB: [ejecución 41561590942](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942), cinco jobs aprobados; artefactos `reportes-pruebas`, `reporte-sast`, `reporte-sca`, `reporte-secretos`, `reporte-imagen`. |
| IN-04 | Protección de `main` y Dependabot | COMPROBADO: [ruleset activo](https://github.com/ItsN3M3515/DYAS-DevSecOps/rules/26415313), una aprobación, cinco checks y sin bypass; alertas y actualizaciones de seguridad activas. Lectura actual de aprobación externa: [`paso-8-aprobacion-forks-verificada.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-aprobacion-forks-verificada.json). |
| IN-05 | Cuatro PR bloqueados y cerrados sin fusionar | COMPROBADO: [#2 dependencia](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/2), [#3 secreto ficticio](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/3), [#4 arquitectura](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/4), [#5 SAST](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/5). Jobs y explicación en [[Controles de seguridad|Controles-de-seguridad]]. |
| IN-06 | CD en verde e imagen con versión y SHA | COMPROBADO: [CD 41566023549](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566023549) en verde; imagen `ghcr.io/itsn3m3515/dyas-devsecops:1.0.0` y `sha-60bf8bf` (`sha256:906026f5…2f58`); versión observada `1.0.0+sha.60bf8bf`. CD tras la fusión del PR #1: [41569088390](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41569088390), versión `1.0.0+sha.202f2ae`. |
| IN-07 | Tag `vX.Y.Z` publicado y desplegado | COMPROBADO: `v1.0.0` ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566023549)) y `v1.0.1` ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566783037)); versiones observadas `1.0.0+sha.60bf8bf` y `1.0.1+sha.60bf8bf`. |
| IN-08 | Reversión en GitHub y prueba de humo de la versión anterior | COMPROBADO: [reversión manual](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41567504485) de `1.0.1+sha.60bf8bf` a `1.0.0+sha.60bf8bf`; firma válida y humo aprobado. |
| IN-09 | SLO local | COMPROBADO EN LOCAL: 600 iteraciones, 854 peticiones/checks; p95 6,78 ms, fallos 0 %, checks 100 %. Logs: [`paso-4-slo-local.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-4-slo-local.log) y [`slo.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/slo.txt). El SLO de CD está en [[Despliegue]]. |
| IN-10 | SCA, secretos e imagen locales | COMPROBADO EN LOCAL: SCA sin hallazgos; análisis inicial de Gitleaks sin filtraciones en ocho commits; imagen con control crítico aprobado y 31 hallazgos inferiores (27 MEDIUM, 4 LOW). Logs y JSON en `evidencia/paso-4-*`, [`trivy-dependencias.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/trivy-dependencias.json), [`gitleaks.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/gitleaks.json), [`trivy-imagen.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/trivy-imagen.json) y [`paso-4-resumen.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-4-resumen.json). |
| IN-11 | Reversión local ensayada | COMPROBADO EN LOCAL: v1 → v2 → v1, versión restaurada `1.0.0-v1` y humo aprobado; expectativa `9.9.9` rechazada correctamente. Evidencia: [`paso-5-rollback.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-rollback.log), [`paso-5-version-restaurada.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-version-restaurada.json), [`paso-5-humo-restaurada.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-humo-restaurada.log) y [`paso-5-version-incorrecta.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-version-incorrecta.log). La reversión de GitHub está en IN-08. |

La ejecución local IN-01 terminó el **2 de noviembre de 2026 a las 20:31:15 de Bogotá (3 de noviembre, 01:31:15 UTC)**. Es evidencia local de esta entrega individual; no equivale a una ejecución de GitHub Actions.

## Alcance y créditos

Esta entrega sigue la sección **Para entregar con este taller** y su rúbrica. La adaptación al Proyecto 3 y los retos opcionales se documentarán solo si se realizan; no se presentan como completados.

Material académico original de **César Augusto Vega Fernández**, Universidad de La Sabana, curso Diseño y Arquitectura de Software, 2026. [Repositorio original](https://github.com/CesarAVegaF312/DYAS-DevSecOps). Licencia [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es); esta adaptación conserva la atribución y la misma licencia.

Fuentes del borrador: [guía y rúbrica](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/README.md), [configuración Maven](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/pom.xml).
