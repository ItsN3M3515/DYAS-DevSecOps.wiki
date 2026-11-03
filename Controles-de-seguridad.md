# Controles de seguridad

> Borrador de la entrega individual de Pablo Andres Tamayo Gonzalez. Se distinguen resultados locales, CI de GitHub y demostraciones realizadas. Los pendientes de publicación y despliegue se indican sin presentar resultados históricos como nuevos.

## Cuatro controles que detienen cambios

| Control | Alcance y umbral del repositorio | Estado de esta ejecución |
|---|---|---|
| SAST, CodeQL | Analiza el código propio. `umbral-sast.sh` falla por severidad de seguridad ≥7.0 sin excepción registrada. Cada excepción exige justificación en `docs/seguridad.md`. | COMPROBADO EN GITHUB: [baseline SAST aprobado](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942/job/125673245355). El SARIF contiene H-01 CSRF, ya documentado; no se añadieron excepciones nuevas. |
| SCA, Trivy | Analiza dependencias de Maven. Bloquea HIGH o CRITICAL con corrección disponible. | COMPROBADO EN LOCAL: `scripts/sca.sh`, código 0; `pom.xml` con cero hallazgos en el reporte generado. |
| Secretos, Gitleaks | Revisa el historial Git completo disponible. Bloquea cualquier secreto detectado; los valores se redactan en la salida. | COMPROBADO EN LOCAL: `scripts/secretos.sh`, código 0, ocho commits analizados y ninguna filtración detectada; JSON vacío `[]`. |
| Imagen, Trivy | Analiza paquetes del sistema base y librerías dentro de la imagen final. Bloquea CRITICAL con corrección disponible. | COMPROBADO EN LOCAL: control aprobado, código 0. Reporte completo de `reservas:local`: 31 hallazgos, 27 MEDIUM y 4 LOW, sin HIGH ni CRITICAL. |

Fuentes locales: `reportes/paso-4-sca.log`, `reportes/trivy-dependencias.json`, `reportes/paso-4-secretos.log`, `reportes/gitleaks.json`, `reportes/paso-4-escaneo-imagen.log`, `reportes/trivy-imagen.json` y `reportes/paso-4-resumen.json`. Los cinco jobs de CI también aprobaron en el [baseline de GitHub](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942), con sus artefactos conservados. El SARIF descargado está en `reportes/github/41561590942/sast/java.sarif`. **PENDIENTE:** adjuntar al Wiki copias de los archivos locales que se quieran conservar junto a los enlaces de Actions. Cero hallazgos detectados en SCA o secretos no garantiza ausencia de problemas fuera del alcance del análisis. En imagen, aprobar el filtro crítico no significa que el reporte completo esté vacío; las 31 incidencias indicadas corresponden al reporte local.

El SBOM generado lista 222 elementos en `components`: 221 de tipo `library` y uno `operating-system`. El componente raíz de `metadata` explica que el script cuente 223 apariciones de `bom-ref`; el total del arreglo no es 223. Fuente: `reportes/sbom-imagen.cdx.json`. El SBOM aporta un inventario de componentes; no prueba por sí solo ausencia de vulnerabilidades ni una firma verificada.

El análisis local inicial de Gitleaks informó ocho commits porque la copia contenía referencias adicionales a otras ramas o checkpoints. En la recuperación, `main` tenía cinco commits originales; no se deben equiparar esos recuentos ni presentarlos como el total después de crear las ramas de ejercicios.

## Demostraciones de bloqueo

Los cuatro ejercicios se realizaron en ramas separadas. Los PR quedaron bloqueados por los problemas previstos y se cerraron sin fusionar. El ejercicio de secretos utilizó un valor ficticio, sin credenciales reales.

| Ejercicio | Cambio realizado | Resultado observado | Evidencia propia |
|---|---|---|---|
| 1: dependencia vulnerable | Se añadió temporalmente `org.apache.commons:commons-text:1.9`. | SCA e imagen detectaron CVE-2022-42889 CRITICAL, con corrección en 1.10.0, y fallaron. | [PR #2](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/2), commit `5cdc250b1c18ff57bc2fd644a38a78a4d6993aca`; [fallo SCA](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562169384/job/125675074610) y [fallo de imagen](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562169384/job/125675472303). Cerrado sin merge. |
| 2: secreto inventado | Se añadió una clave ficticia al archivo de propiedades. La retirada en un segundo commit se ensayó después en una copia local aislada. | GitHub detectó `generic-api-key`; el ensayo local siguió fallando tras borrar la propiedad, por el commit histórico. | [PR #3](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/3), commit `806c1518d562be84cfd77309a7c4980bda93d6be`; [fallo de secretos](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562177633/job/125675101563). Cerrado sin merge; detalle local abajo. |
| 3: arquitectura | Se introdujo `StringUtils.hasText`, de Spring, en `Reserva`. | Falló `dominioNoDependeDeFrameworks` por la llamada desde `Reserva.nueva`. Es una prueba de arquitectura, no un quinto control de seguridad. | [PR #4](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/4), commit `28096c29ded0d4105ce67f0b4ef4ba8046f718b2`; [fallo ArchUnit](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562185776/job/125675128201). Cerrado sin merge. |
| 4: SAST | Se quitó temporalmente H-01 de la lista de excepciones sin corregir el código. | El umbral rechazó `java/spring-disabled-csrf-protection`, severidad 8.8, sin tratar. | [PR #5](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/5), commit `3ece005433e467fb3187cf8e7bcb1f6016c72921`; [fallo SAST](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562195007/job/125675158485). Cerrado sin merge. |

El [ruleset de `main`](https://github.com/ItsN3M3515/DYAS-DevSecOps/rules/26415313) está activo, con cinco checks obligatorios, una aprobación independiente y sin bypass. Excepción por trabajo individual: GitHub no permite que el autor apruebe su propio PR y no hay un segundo colaborador. El 3 de noviembre de 2026 el estudiante bajó temporalmente a 0 las aprobaciones requeridas de `proteger-main`, fusionó el PR #1 (commit `202f2ae`, 02:55 UTC) con los cinco checks obligatorios en verde y restauró de inmediato la regla a 1 aprobación, sin bypass. Estado restaurado: `reportes/paso-10-ruleset-despues.json`.

## Alcance del historial y limpieza de la demostración

El análisis de referencias disponibles también hizo que la rama con la clave ficticia produjera fallos de secretos en ejecuciones de otras ramas. Después de conservar los logs redactados del PR #3, el estudiante autorizó eliminar únicamente la rama remota `evidencia/secreto-ficticio`. Se verificó su eliminación; el PR cerrado y su commit permanecen disponibles. No se fusionó la clave en `main` ni se añadió una excepción a Gitleaks.

Se repitieron los checks de secretos afectados en las otras ramas y quedaron en verde, manteniéndose los fallos intencionales de dependencia, arquitectura y SAST. La eliminación de esa referencia no demuestra que borrar una línea invalide una credencial real ni que desaparezcan todos los commits conservados por GitHub; aquí se retiró una rama de prueba con contenido ficticio para aislar ejercicios independientes.

El ensayo complementario se hizo en una copia temporal aislada: el commit local `861770ccd466da90d6e91095bc3ab452be6f99da` retiró la propiedad ficticia del archivo actual, pero Gitleaks devolvió código **1** y conservó un hallazgo del commit original `806c1518d562be84cfd77309a7c4980bda93d6be`. No se recreó la rama remota y no se utilizaron credenciales reales. Fuentes: `reportes/paso-7-secreto-historial.json`, `paso-7-secreto-retirado-historial.log`, `paso-7-secreto-cierre.json` y `paso-7-reintentos-secretos.json`. El segundo commit es evidencia **local**, no otro commit publicado del PR.

## Riesgos ya documentados en el material

| Registro | Qué significa y estado documental |
|---|---|
| H-01 | CSRF desactivado en una API sin sesiones que acepta JSON. El material acepta un riesgo residual con credenciales Basic guardadas por un navegador y propone tokens como corrección futura. El SARIF propio del baseline confirmó el hallazgo existente; el PR #5 demostró el rechazo al retirar su excepción. No se añadieron excepciones nuevas. |
| H-02 | BCrypt de costo 4 evita pagar un costo alto por cada petición Basic. Es un compromiso documentado; la prueba local del SLO pasó, pero no valida el diseño completo de autenticación. |
| H-03 y H-04 | El material registra correcciones de Tomcat y Jackson mediante versiones fijadas en Maven. El resultado nuevo comprobado es que el SCA local generado no encontró vulnerabilidades en `pom.xml`. |
| H-05 | El nuevo reporte completo muestra 31 hallazgos en la base Ubuntu 24.04: 27 MEDIUM y 4 LOW. El objetivo Java figura sin hallazgos. Los hallazgos de base están bajo el umbral crítico; aprobar el control no los elimina. No se añaden excepciones ni se cambia el umbral. |
| H-06 y H-07 | Auditoría en logs de contenedor y ausencia de limitación de tasa por cliente. La lectura del código/documentación no equivale a haber corregido esos límites. |
| H-08 | El workflow omite firma y verificación en repositorios privados para no publicar su nombre en Rekor. El camino firmado y su verificación requieren evidencia propia; no están acreditados aquí. |
| H-09 | No existe borrado periódico de reservas y correos. Definir retención y anonimización queda como mejora documentada, no implementada. |

## Controles funcionales locales complementarios

Se observaron API y PostgreSQL saludables, usuario UID 10001, rechazo 401 sin credenciales y el flujo crear-consultar-cancelar correcto. CONSULTA obtuvo 200 al listar y 403 al crear; GESTOR obtuvo 403 en `/actuator/env`. Evidencia: `reportes/paso-3-servicios.txt`, `reportes/paso-3-usuario-contenedor.txt`, `reportes/paso-3-humo.log` y `reportes/paso-3-roles.json`.

Estas comprobaciones verifican casos concretos de operación y autorización y se complementan con CodeQL y las cuatro demostraciones de PR ya obtenidas. La reversión local se ensayó con versiones v1/v2 y retorno a `1.0.0-v1`; desde GitHub se revirtió `1.0.1` → `1.0.0` verificando la firma de la imagen antes de desplegar ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41567504485)).

Fuentes: [seguridad y hallazgos](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/docs/seguridad.md), [ejercicios de la guía](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/README.md#demostrar-que-los-controles-funcionan), [scripts](https://github.com/ItsN3M3515/DYAS-DevSecOps/tree/main/scripts), [CI](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/.github/workflows/ci.yml).
