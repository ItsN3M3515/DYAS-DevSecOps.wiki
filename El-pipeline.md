# El pipeline

## Cuándo se ejecuta

`ci.yml` se activa con pushes a ramas distintas de `main`, con PR dirigidos a `main`, mediante una llamada desde otro workflow o manualmente. Para un push a `main` o un tag con patrón `v*.*.*`, `cd.yml` llama primero a CI. Así, publicar y desplegar exige que termine correctamente el conjunto de controles.

El despacho manual de CD recibe el tag de una imagen ya publicada para revertir; no construye otra versión. Los jobs que usan el runner propio requieren la variable de repositorio `DESPLIEGUE=activo`.

```mermaid
flowchart TD
    cambio[Push o PR] --> ci[CI: pruebas y controles]
    ci -->|main o tag; CI correcta| publicar[Construir, escanear y publicar en GHCR]
    publicar -->|DESPLIEGUE activo| verificar[Verificar firma y desplegar]
    verificar --> humo[Prueba de humo]
    humo --> slo[k6: SLO]
    verificar -->|falla el despliegue| rollback[Intentar reversión a la imagen anterior]
    humo -->|falla| rollback
    slo -->|falla| rollback
    manual[Despacho manual: tag anterior] --> revertir[Reversión manual y prueba de humo]
```

## Los cinco jobs de CI

| Job | Qué hace y cuándo bloquea | Artefacto configurado |
|---|---|---|
| `build-pruebas` | Compila con Java 21, ejecuta las cuatro reglas ArchUnit y `mvn verify`. Falla por errores de construcción, pruebas o cobertura de líneas del dominio menor del 80 %. La integración usa PostgreSQL con Testcontainers. | `reportes-pruebas`: Surefire, Failsafe y JaCoCo |
| `sast` | CodeQL analiza el código. `umbral-sast.sh` aplica el umbral: falla con hallazgos de severidad de seguridad ≥7.0 que no estén registrados en la lista de excepciones. Cada excepción debe tener justificación en `docs/seguridad.md`; el script no reemplaza esa revisión documental. | `reporte-sast`: resultados SARIF |
| `sca` | Resuelve dependencias con Maven y las analiza con Trivy. Bloquea vulnerabilidades HIGH o CRITICAL con corrección disponible. | `reporte-sca`: [`trivy-dependencias.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/trivy-dependencias.json) |
| `secretos` | Descarga todo el historial y ejecuta Gitleaks. Bloquea cualquier secreto detectado; borrar una línea en otro commit no elimina el hallazgo histórico. Los valores se ocultan en el reporte. | `reporte-secretos`: [`gitleaks.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/gitleaks.json) |
| `imagen` | Espera el build, valida Compose, construye la imagen y la analiza con Trivy. Bloquea vulnerabilidades CRITICAL con corrección disponible y genera un inventario CycloneDX de componentes. | `reporte-imagen`: análisis e inventario SBOM |

Los reportes se intentan publicar aunque falle el job; su existencia efectiva debe comprobarse en cada ejecución. El SBOM es un inventario, no un umbral adicional de vulnerabilidades, aunque un error técnico de generación puede hacer fallar ese paso.

## Publicación y despliegue en CD

| Job | Función y condiciones |
|---|---|
| `ci` | Reutiliza `ci.yml` en eventos push. Si falla, no permite avanzar a publicación. |
| `publicar` | Construye y vuelve a escanear la imagen que publicará. La etiqueta con la versión del proyecto o del tag y con `sha-<commit>`, genera el SBOM y publica en GHCR. En repositorios públicos firma su digest con cosign y adjunta el SBOM como atestación. |
| `desplegar` | Tras publicación y con `DESPLIEGUE=activo`, utiliza el runner `[self-hosted, linux, dyas]` y el environment `produccion`. En un repositorio público verifica la firma esperada y despliega la referencia por digest. Luego ejecuta prueba de humo y k6. |
| `revertir` | Con despacho manual y despliegue activo, valida el tag recibido, verifica su firma en repositorios públicos y llama a `rollback.sh` para desplegar esa imagen y repetir la prueba de humo. |

El digest identifica el contenido de una imagen. En el camino público, desplegarlo evita depender solo de que una etiqueta siga apuntando al mismo contenido. El camino privado omite firma y verificación; el riesgo aceptado del material está documentado como H-08. No se presenta como una verificación de firma realizada.

`deploy.sh` espera hasta 180 segundos a que los servicios queden saludables. La prueba de humo comprueba salud, versión esperada en el despliegue normal, rechazo de peticiones sin credenciales y el flujo crear-consultar-cancelar. k6 exige p95 <500 ms, fallos <1 % y checks correctos >99 %.

Si se intentó desplegar y falla el despliegue o la verificación posterior, el workflow intenta volver a la imagen anterior registrada. Esto requiere que exista una versión anterior utilizable; no garantiza recuperar un primer despliegue sin historial. La ejecución queda en rojo aunque la reversión funcione, porque la nueva versión no aprobó. En la evidencia de reversión se debe comprobar explícitamente la versión restaurada: `rollback.sh` llama a la prueba de humo sin pasar una versión esperada.

## Protección y permisos

El [ruleset `proteger-main`](https://github.com/ItsN3M3515/DYAS-DevSecOps/rules/26415313) está activo: exige PR, una aprobación independiente y los cinco checks; bloquea force pushes y borrado y no define actores de bypass. Su lectura está conservada en [`paso-6-ruleset.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-6-ruleset.json). El [PR #1](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/1) se fusionó con una excepción temporal documentada en el párrafo de trabajo individual.

Los controles de PR usan runners de GitHub. El runner propio se reserva para los jobs de despliegue y reversión del workflow CD. El permiso por defecto es lectura del contenido; SAST añade los necesarios para resultados de seguridad; publicación añade escritura de paquetes y OIDC; despliegue y reversión solo lectura de paquetes. Las claves de aplicación y base de datos se reciben desde Secrets de `produccion`, sin incluir sus valores en esta documentación.

Dependabot tiene revisión semanal configurada para Maven, Docker, Compose y GitHub Actions. Además de ese archivo, se verificaron activas las alertas y las actualizaciones de seguridad en GitHub. La aprobación de workflows está configurada para **todos los colaboradores externos**, según la lectura actual guardada en [`paso-8-aprobacion-forks-verificada.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-aprobacion-forks-verificada.json); la captura anterior [`paso-6-aprobacion-forks.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-6-aprobacion-forks.json) reflejaba una política previa y no acredita el estado actual.

La entrega es individual. Excepción por trabajo individual: GitHub no permite que el autor apruebe su propio PR y no hay un segundo colaborador. El 3 de noviembre de 2026 el estudiante bajó temporalmente a 0 las aprobaciones requeridas de `proteger-main`, fusionó el PR #1 (commit `202f2ae`, 02:55 UTC) con los cinco checks obligatorios en verde y restauró de inmediato la regla a 1 aprobación, sin bypass. Estado restaurado: [`paso-10-ruleset-despues.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-10-ruleset-despues.json).

## Comprobaciones locales completadas

Se ejecutaron por separado las pruebas locales de construcción/arquitectura (60 casos y 4 de integración; dominio con 100 % de cobertura de líneas), Compose y humo (API y PostgreSQL saludables, proceso UID 10001 y flujo de reserva aprobado), SCA (código 0, sin hallazgos en `pom.xml`) y el análisis inicial de Gitleaks (código 0, sin filtraciones en ocho commits analizados). En la recuperación, `main` tenía cinco commits; el recuento inicial local de ocho incluía referencias adicionales y no implicaba ocho commits en `main`.

k6 local completó 600 iteraciones a 20/s en 30 segundos, con 854 peticiones y 854 checks: p95 6,78 ms, fallos 0 % y checks 100 %. El control crítico de imagen aprobó (código 0); el reporte completo contiene 27 MEDIUM y 4 LOW, sin HIGH ni CRITICAL. La tabla de consola filtrada del control no significa cero hallazgos totales. El JSON de CycloneDX lista 222 componentes (221 de tipo `library` y uno `operating-system`), más el componente raíz de metadatos: contar 223 apariciones de `bom-ref` no equivale a 223 elementos del arreglo `components`.

La reversión local v1 → v2 → v1 terminó con versión `1.0.0-v1` comprobada y humo aprobado; una expectativa deliberadamente errónea `9.9.9` falló como correspondía (código 1). En Powerstation, el runner `dyas-powerstation` 2.338.2 está registrado, online y libre; su servicio está activo y habilitado bajo el usuario `pablo`. `produccion` está configurado y se comprobó `DESPLIEGUE=activo`. El 3 de noviembre (UTC) se desplegaron desde GitHub `v1.0.0` ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566023549)) y `v1.0.1` ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566783037)) y se revirtió manualmente a `1.0.0` ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41567504485)), todo con éxito; ver [[Despliegue]] y [[Reversión|Reversion]]. Las releases se lanzaron por tag antes de fusionar el PR #1; el [PR #1](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/1) se fusionó en `202f2ae` y su push a `main` desplegó `1.0.0+sha.202f2ae` ([41569088390](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41569088390)). Evidencia actual: [`paso-8-servicio-verificado.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-servicio-verificado.txt), [`paso-8-runner-online.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-runner-online.json) y [`estado-taller.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/estado-taller.json).

Evidencia local: [`paso-4-slo-local.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-4-slo-local.log), [`slo.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/slo.txt), [`paso-4-sca.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-4-sca.log), [`paso-4-secretos.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-4-secretos.log), [`trivy-imagen.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/trivy-imagen.json), [`sbom-imagen.cdx.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/sbom-imagen.cdx.json) y logs de `evidencia/paso-5-*`.

## Evidencia de GitHub ya obtenida

La [ejecución base 41561590942](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942) terminó correctamente con los cinco jobs y artefactos de CI. Su SARIF contiene el hallazgo CSRF H-01 ya documentado, sin agregar excepciones nuevas. Las demostraciones se realizaron en los PR #2 a #5, cerrados sin fusionar; [[Controles de seguridad|Controles-de-seguridad]] enlaza cada fallo real y explica el efecto del análisis de referencias de otras ramas durante la prueba del secreto ficticio.

## Workflow adicional: métricas DORA

`dora.yml` calcula las cuatro métricas desde el historial del job **Desplegar y verificar** y guarda `metricas-dora`. Se programa los lunes a las **7:00 de Bogotá (12:00 UTC)** y también puede lanzarse manualmente. Se explica como parte del repositorio; su ejecución e interpretación son opcionales para la rúbrica del taller.

## Evidencia propia

| Identificador | Evidencia | Resultado y enlace |
|---|---|---|
| PI-01 | CI completo y PR de preparación | [Baseline con cinco jobs aprobados](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942). [PR #1](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/1), commit `7d002aef0f362fe34bc5dadddd88191384da696d`: checks en verde; fusionado en `202f2ae` con la excepción documentada. |
| PI-02 | Reportes efectivamente publicados | Cinco artefactos en la [ejecución base](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942): `reportes-pruebas`, `reporte-sast`, `reporte-sca`, `reporte-secretos`, `reporte-imagen`. Lectura: [`paso-6-artefactos-baseline.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-6-artefactos-baseline.json). |
| PI-03 | Ruleset activo de `main` | [Ruleset 26415313](https://github.com/ItsN3M3515/DYAS-DevSecOps/rules/26415313): PR, una aprobación, cinco checks y sin bypass; bloquea force pushes y borrado. |
| PI-04 | Dependabot y colaboradores externos | Alertas y actualizaciones de seguridad activas; aprobación para todos los colaboradores externos comprobada en [`paso-8-aprobacion-forks-verificada.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-aprobacion-forks-verificada.json). |
| PI-05 | CD automático | CD por tag sobre `60bf8bf`: [41566023549](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566023549) y [41566783037](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566783037), CI reutilizado + publicar + desplegar en verde. CD tras la fusión del PR #1: [41569088390](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41569088390), versión `1.0.0+sha.202f2ae`, en verde. |
| PI-06 | Release e imagen GHCR | `v1.0.0` → `:1.0.0`/`sha-60bf8bf`, `sha256:906026f5…2f58`, versión `1.0.0+sha.60bf8bf`; `v1.0.1` → `:1.0.1`, `sha256:3c46cea2…7190`, versión `1.0.1+sha.60bf8bf`. Firmas válidas. |
| PI-07 | Humo y SLO en el despliegue | Humo en verde en ambos; SLO p95 6,64 ms / 6,52 ms, fallos 0 %, checks 100 %. `reporte-slo` en [`slo.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/slo.txt) de cada ejecución ([41566023549](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/github/41566023549/slo/slo.txt), [41566783037](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/github/41566783037/slo/slo.txt), [41569088390](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/github/41569088390/slo/slo.txt)). |
| PI-08 | Reversión desde GitHub | [Manual 41567504485](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41567504485): `1.0.1+sha.60bf8bf` → `1.0.0+sha.60bf8bf`, firma válida y humo aprobado. |

Fuentes: [CI](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/.github/workflows/ci.yml), [CD](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/.github/workflows/cd.yml), [documentación DevOps](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/docs/devops.md), [scripts](https://github.com/ItsN3M3515/DYAS-DevSecOps/tree/main/scripts), [seguridad](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/docs/seguridad.md).
