# Despliegue

## Entorno elegido y estado actual

Se eligió **Powerstation** para ejecutar el runner y alojar el sistema del taller con Docker Compose. El runner **`dyas-powerstation`**, versión **2.338.2**, está registrado. El paquete utilizado se comprobó contra el digest oficial y el binario informó esa versión. Fuentes: [`paso-8-runner-preparado.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-runner-preparado.json), [`paso-8-runner-release.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-runner-release.json) y [`paso-8-configuracion.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-configuracion.json).

El dueño ejecutó correctamente la instalación del servicio (código de salida 0). Se comprobó **activo, en ejecución y habilitado para arrancar**, con usuario `pablo`. GitHub muestra `dyas-powerstation` **online y libre**, ID 2, con etiquetas `self-hosted`, `Linux`, `X64` y `dyas`. La lectura de la variable del repositorio confirmó **`DESPLIEGUE=activo`**. La comprobación corresponde al **2 de noviembre de 2026, aproximadamente a las 21:17 de Bogotá (3 de noviembre, 02:17 UTC)**. Fuentes actuales: [`paso-8-servicio-verificado.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-servicio-verificado.txt), [`paso-8-runner-online.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-runner-online.json) y [`estado-taller.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/estado-taller.json).

El 3 de noviembre de 2026 (UTC) se publicaron y desplegaron desde GitHub las releases **`v1.0.0`** y **`v1.0.1`** y se ejecutó una reversión manual a `1.0.0`, todas con resultado correcto. Ambos tags apuntan al commit `60bf8bf` de `main`, que ya había pasado CI. El [PR #1](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/1) (solo agrega `integrantes.txt`) se fusionó después (commit `202f2ae`) y su push a `main` disparó CD de nuevo ([41569088390](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41569088390)): versión `1.0.0+sha.202f2ae`, SLO p95 6,48 ms, 826/826 checks. Excepción por trabajo individual: GitHub no permite que el autor apruebe su propio PR y no hay un segundo colaborador. El 3 de noviembre de 2026 el estudiante bajó temporalmente a 0 las aprobaciones requeridas de `proteger-main`, fusionó el PR #1 (commit `202f2ae`, 02:55 UTC) con los cinco checks obligatorios en verde y restauró de inmediato la regla a 1 aprobación, sin bypass. Estado restaurado: [`paso-10-ruleset-despues.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-10-ruleset-despues.json).

| Elemento | Estado comprobado |
|---|---|
| CI | [Baseline](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942) y CI reutilizado en cada ejecución de CD, todo en verde. |
| Código de preparación | [PR #1](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/1) fusionado en `202f2ae` con excepción documentada por trabajo individual; CD tras merge [41569088390](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41569088390) en verde. |
| Runner | `dyas-powerstation` ejecutó los jobs `Desplegar y verificar` y `Reversión manual`. |
| Environment y secrets | `produccion` aceptó los tags `v1.0.0`/`v1.0.1` y la reversión desde `main`; los tres secrets funcionaron en el despliegue. |
| GHCR y releases | Imágenes `1.0.0`, `1.0.1` y `sha-60bf8bf` publicadas, firmadas y verificadas por digest. |
| API remota | Salud, versión, humo y SLO aprobados en ambos despliegues. |

## Configuración de `produccion`

Las credenciales se transfirieron con aprobación expresa y se guardaron en Secrets; aquí se publican únicamente sus nombres:

| Nombre | Tipo | Propósito |
|---|---|---|
| `POSTGRES_PASSWORD` | Secret | Autenticación de PostgreSQL. |
| `GESTOR_CLAVE` | Secret | Usuario de API que puede crear y cancelar. |
| `CONSULTA_CLAVE` | Secret | Usuario de API que puede consultar. |

Los nombres de base de datos, usuarios y URL se manejan con Variables, según el workflow. La política del environment permite la rama `main` y tags `v*`. Esta configuración se conserva en el resumen saneado [`paso-8-configuracion.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-configuracion.json), sin valores de credenciales.

El [ruleset activo](https://github.com/ItsN3M3515/DYAS-DevSecOps/rules/26415313) exige una aprobación independiente y cinco checks, sin bypass. También se verificó que los workflows de todos los colaboradores externos requieren aprobación, en [`paso-8-aprobacion-forks-verificada.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-aprobacion-forks-verificada.json). Excepción por trabajo individual: GitHub no permite que el autor apruebe su propio PR y no hay un segundo colaborador. El 3 de noviembre de 2026 el estudiante bajó temporalmente a 0 las aprobaciones requeridas de `proteger-main`, fusionó el PR #1 (commit `202f2ae`, 02:55 UTC) con los cinco checks obligatorios en verde y restauró de inmediato la regla a 1 aprobación, sin bypass. Estado restaurado: [`paso-10-ruleset-despues.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-10-ruleset-despues.json).

## Flujo de CD

Al llegar un cambio aprobado a `main` o un tag `vX.Y.Z`, CD reutiliza CI y solo publica si CI aprueba. El job `publicar` construye, escanea y etiqueta la imagen con versión y SHA. En el camino público, firma su digest y adjunta el SBOM; `desplegar` verifica esa identidad y usa el digest para seleccionar el contenido.

En el runner, Compose deja los servicios saludables; luego la prueba de humo comprueba versión y flujo de reserva, y k6 aplica el SLO. El reporte de k6 se conserva como `reporte-slo`. Este flujo se ejecutó completo para `v1.0.0` y `v1.0.1` (ver la tabla siguiente).

El control crítico de la imagen local aprobó, pero el reporte completo contiene 27 MEDIUM y 4 LOW. No se presenta el contenedor como libre de hallazgos. El SBOM local lista 222 componentes más el componente raíz en metadatos.

## Evidencia local ya obtenida

La imagen `reservas:local` se construyó y API/PostgreSQL quedaron saludables. La aplicación ejecutó con UID 10001. El humo validó salud, versión `local`, 401 sin credenciales y crear-consultar-cancelar; CONSULTA pudo listar con 200 y no crear (403), y GESTOR obtuvo 403 en `/actuator/env`.

k6 local completó 600 iteraciones en 30 segundos a 20/s, con 854 peticiones/checks: p95 6,78 ms, fallos 0 % y checks 100 %. Son pruebas locales, no un job de CD del runner ni el SLO de una release publicada.

## Evidencia operativa de GitHub

| Identificador | Estado y evidencia |
|---|---|
| DE-01 | COMPROBADO: servicio activo y habilitado, usuario `pablo`; runner online, ID 2. [`paso-8-servicio-verificado.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-servicio-verificado.txt), [`paso-8-runner-online.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-runner-online.json). |
| DE-02 | COMPROBADO: PR #1 fusionado en `202f2ae` con excepción temporal documentada (aprobaciones 0 → 1); CD tras merge [41569088390](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41569088390): imagen `sha256:b853b7d2…cd67`, firma válida, versión `1.0.0+sha.202f2ae`, SLO p95 6,48 ms, 0 % fallos, 826/826 checks. |
| DE-03 | COMPROBADO: `DESPLIEGUE=activo`; ejecuciones CD [41566023549](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566023549) (`v1.0.0`) y [41566783037](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566783037) (`v1.0.1`), ambas `success`. |
| DE-04 | COMPROBADO: `ghcr.io/itsn3m3515/dyas-devsecops:1.0.0` → `sha256:906026f5…2f58`; `:1.0.1` → `sha256:3c46cea2…7190`; ambas con firma válida y desplegadas por digest. |
| DE-05 | COMPROBADO: API y PostgreSQL saludables; `/actuator/info` respondió `1.0.0+sha.60bf8bf` y luego `1.0.1+sha.60bf8bf`; humo en verde. |
| DE-06 | COMPROBADO: SLO `v1.0.0` p95 6,64 ms, fallos 0 %, 853/853 checks; `v1.0.1` p95 6,52 ms, fallos 0 %, 800/800 checks. Artefactos `reporte-slo` en [`slo.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/slo.txt) de cada ejecución ([41566023549](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/github/41566023549/slo/slo.txt), [41566783037](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/github/41566783037/slo/slo.txt), [41569088390](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/github/41569088390/slo/slo.txt)). |
| DE-07 | COMPROBADO: tags `v1.0.0` y `v1.0.1` publicados y desplegados. Resumen: [`paso-9-cd-github.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-9-cd-github.json). |

Fuentes: [CD](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/.github/workflows/cd.yml), [ADR-002](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/docs/adr/ADR-002-estrategia-de-despliegue.md), [DevOps](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/docs/devops.md).
