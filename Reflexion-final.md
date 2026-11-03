# Reflexión final

> Borrador técnico de la entrega individual de Pablo Andres Tamayo Gonzalez. Las respuestas se apoyan en el código, resultados locales y demostraciones de GitHub ya obtenidas. Las reflexiones personales están en borrador y el estudiante las reescribirá con sus propias palabras.

## 1. ¿Qué diferencia hay entre SAST, SCA y el escaneo de imagen?

SAST busca problemas en el código propio, sin necesitar ejecutar el servicio. En este proyecto, CodeQL confirmó en el [baseline](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942/job/125673245355) que `SeguridadConfig` desactiva CSRF, hallazgo H-01 ya documentado. El [PR #5](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/5) retiró su excepción y el [umbral falló](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562195007/job/125675158485) con severidad 8.8. No se agregaron excepciones nuevas para obtener verde.

SCA examina componentes de terceros y versiones. La base local terminó sin hallazgos en `pom.xml`; al añadir `commons-text:1.9` en el [PR #2](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/2), el [job SCA](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562169384/job/125675074610) detectó CVE-2022-42889 CRITICAL con corrección en 1.10.0 y bloqueó el cambio. El material también registra correcciones previas de Tomcat y Jackson en H-03/H-04.

El escaneo de imagen mira el artefacto que se ejecutará: paquetes de la base Linux y librerías Java del JAR. El mismo PR #2 falló en [imagen](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562169384/job/125675472303) porque `commons-text` quedó dentro de `app.jar`. Además, el reporte local de `reservas:local` encontró 31 hallazgos de base Ubuntu 24.04: 27 MEDIUM y 4 LOW; por ejemplo, el paquete `dash` con severidad MEDIUM. Su objetivo Java tuvo cero y el control crítico aprobó. Esto distingue el cumplimiento del umbral de una imagen sin hallazgos.

**Reflexión personal (BORRADOR, pendiente de reescribir por el estudiante):** Lo que más me sirvió fue ver el PR #2 fallar dos veces por la misma librería: SCA la detectó en el `pom.xml` y el escaneo de imagen la volvió a encontrar dentro de `app.jar`. Eso me hizo entender que no son controles redundantes: uno revisa lo que declaro y el otro lo que realmente se va a ejecutar. El hallazgo de CodeQL sobre CSRF, en cambio, no lo habría encontrado ninguna de las otras dos herramientas, porque está en mi propio código y no en una dependencia. Si tuviera que quedarme con uno solo, elegiría el escaneo de imagen por estar más cerca de producción, pero el ejercicio mostró que cada uno cubre un punto ciego de los otros.

## 2. ¿Por qué Gitleaks revisa todo el historial?

Git conserva contenido de commits anteriores aunque un archivo actual ya no lo contenga. Quien acceda al historial podría recuperar una clave borrada. Por eso el job descarga el historial completo y Gitleaks examina los commits, no solo el árbol de trabajo.

El análisis local inicial informó ocho commits y ninguna filtración; la recuperación de `main` tenía cinco commits y las referencias adicionales explicaban la diferencia. Después, el [PR #3](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/3) introdujo una clave ficticia y el [job de secretos](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562177633/job/125675101563) detectó `generic-api-key`. En un ensayo complementario local aislado se borró la propiedad mediante otro commit y Gitleaks siguió devolviendo código 1 por el commit original. El segundo commit no se publicó ni recreó la rama remota.

La rama ficticia había provocado además fallos de secretos en otras ramas por las referencias disponibles al escaneo. Se conservó la evidencia redactada y se eliminó solo esa rama remota con autorización expresa; las repeticiones de los checks afectados quedaron en verde y los fallos intencionales de otros controles se conservaron. El PR cerrado y el commit siguen existiendo. Si se tratara de una credencial real, borrar texto o una referencia no la invalida: sería necesario revocarla o rotarla, además de resolver su exposición histórica.

La evidencia del segundo commit **local** está en `reportes/paso-7-secreto-historial.json`: archivo actual sin propiedad ficticia, commit de retirada `861770ccd466da90d6e91095bc3ab452be6f99da`, un hallazgo histórico del commit `806c1518d562be84cfd77309a7c4980bda93d6be`, y código 1. **Reflexión personal (BORRADOR, pendiente de reescribir por el estudiante):** Antes del taller pensaba que borrar la línea con la clave en un nuevo commit era suficiente. Ver que Gitleaks seguía fallando por el commit original me dejó claro que el historial de Git es parte del código publicado. También aprendí que eliminar la rama solo limpia el escaneo de las demás ramas, pero el commit sigue accesible en GitHub. La única acción que realmente protege una credencial filtrada es revocarla y emitir otra; borrar texto o referencias es limpieza, no mitigación.

## 3. ¿Por qué la imagen tiene un umbral menos estricto? ¿Lo endurecería?

SCA bloquea HIGH y CRITICAL con corrección; la imagen bloquea CRITICAL con corrección. El material adopta esta diferencia como priorización académica entre dependencias y componentes de la base del contenedor, y mantiene el reporte completo para revisar las demás severidades.

Ambos scripts usan `--ignore-unfixed`: la falta de corrección disponible no explica por sí sola la diferencia entre sus severidades. El umbral de imagen deja fuera también hallazgos HIGH corregibles, por lo que no debe interpretarse como ausencia de riesgo. Un endurecimiento posible sería exigir HIGH y CRITICAL también en la imagen, después de analizar resultados, exposición y capacidad de actualización, manteniendo justificaciones revisadas por una persona.

La medición local obtuvo 27 MEDIUM y 4 LOW, sin HIGH ni CRITICAL; es evidencia para discutir la prioridad de corrección, no una decisión nueva de aceptación de riesgos. **Reflexión personal (BORRADOR, pendiente de reescribir por el estudiante):** Sí lo endurecería a HIGH y CRITICAL corregibles en el proyecto del curso. El reporte local no tiene ningún HIGH ni CRITICAL, así que el cambio no rompería el pipeline hoy, y en adelante evitaría que una vulnerabilidad alta con parche disponible llegue al contenedor sin que nadie la revise. Los 27 MEDIUM y 4 LOW vienen de la base Ubuntu y no dependen de nosotros, por lo que no tendría sentido bloquearlos; basta con revisarlos al actualizar la imagen base. No cambié el umbral en este repositorio porque bajar o subir umbrales es una decisión que debe quedar registrada aparte.

## 4. ¿Qué riesgo introduce el runner propio y cómo se mitigó?

El runner ejecuta los comandos del workflow en una máquina controlada por el estudiante. Si un cambio no confiable pudiera llegar a ese runner, podría ejecutar órdenes allí y alcanzar sus recursos, incluidos los accesibles por Docker. Por eso la separación entre PR y despliegue importa tanto como la seguridad de la aplicación.

La configuración usa runners de GitHub para PR y reserva `[self-hosted, linux, dyas]` para despliegue y reversión. Se verificó el [ruleset activo de `main`](https://github.com/ItsN3M3515/DYAS-DevSecOps/rules/26415313), con una aprobación, cinco checks, bloqueo de force pushes y borrado y sin bypass. También se verificaron la aprobación de todos los colaboradores externos y las restricciones de `produccion` a `main` y tags `v*`.

El estudiante eligió Powerstation y se registró `dyas-powerstation`, versión 2.338.2 con digest de descarga verificado. El dueño completó la instalación: el servicio está activo y habilitado bajo `pablo`; el runner figura online y libre, y se comprobó `DESPLIEGUE=activo`. Fuentes actuales: `reportes/paso-8-servicio-verificado.txt`, `paso-8-runner-online.json` y `estado-taller.json`. El runner ejecutó los despliegues de `v1.0.0` y `v1.0.1` y la reversión manual ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41567504485)). Excepción por trabajo individual: GitHub no permite que el autor apruebe su propio PR y no hay un segundo colaborador. El 3 de noviembre de 2026 el estudiante bajó temporalmente a 0 las aprobaciones requeridas de `proteger-main`, fusionó el PR #1 (commit `202f2ae`, 02:55 UTC) con los cinco checks obligatorios en verde y restauró de inmediato la regla a 1 aprobación, sin bypass. Estado restaurado: `reportes/paso-10-ruleset-despues.json`. CD tras la fusión: [41569088390](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41569088390).

## 5. ¿Qué habría que cambiar para pasar a entrega continua?

Con despliegue continuo, una versión que supera el pipeline llega al entorno automáticamente. Para entrega continua se conserva la preparación y verificación automática, pero se agrega una decisión humana antes de desplegar. El mecanismo sugerido por la guía es configurar revisores requeridos en el environment `produccion`, de modo que el job espere aprobación.

Esta aprobación del despliegue es distinta de la revisión del PR: revisar código antes de fusionar no crea por sí mismo una aprobación adicional para desplegar. Tampoco requiere bajar controles ni cambiar los permisos del workflow.

**Reflexión personal (BORRADOR, pendiente de reescribir por el estudiante):** Para el proyecto del curso prefiero entrega continua. Somos un equipo pequeño y el sistema lo usan otras personas, así que tiene sentido que alguien decida cuándo sale una versión, por ejemplo antes de una demo. Con revisores requeridos en `produccion`, el pipeline sigue haciendo todo el trabajo automático y la persona solo aprueba el último paso. Despliegue continuo tendría sentido más adelante, cuando haya más pruebas automáticas y confianza en la reversión. No configuré esa aprobación en este repositorio.

## 6. ¿Qué ataque evita la firma que no evita el escaneo?

Un atacante con permiso de escritura en el registro podría subir una imagen que no construyó el pipeline. Esa imagen podría pasar un escaneo de vulnerabilidades conocidas: el escaneo no demuestra quién la produjo.

El camino público de CD firma el digest con la identidad del workflow. Antes de desplegar, se exige una firma del `cd.yml` de este repositorio desde `main` o un tag de versión, y se usa el digest verificado. Así se rechaza una imagen sin esa identidad de firma y se evita que mover una etiqueta después de verificarla cambie el contenido desplegado. La firma acredita origen e integridad bajo esa política; no garantiza ausencia de vulnerabilidades ni protege de código malicioso que lograra entrar al propio pipeline autorizado.

Evidencia propia: el repositorio es público, así que el camino de firma se ejecutó. En las ejecuciones [41566023549](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566023549) y [41566783037](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566783037) el job de despliegue informó `Firma válida` para `sha256:906026f5…2f58` y `sha256:3c46cea2…7190`, y desplegó por digest. La [reversión manual](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41567504485) también verificó la firma de `1.0.0` antes de desplegarla. No se ejecutó una prueba negativa con una imagen sin firmar.

## Resultados locales que ya sostienen el análisis

- 60 casos unitarios/arquitectura y 4 de integración, sin fallos, errores u omitidos; dominio con 100 % de cobertura de líneas (71/71).
- API y PostgreSQL saludables, proceso UID 10001 y humo correcto; CONSULTA lista con 200 y no crea (403), `/actuator/env` bloqueado para GESTOR (403).
- k6: 600 iteraciones a 20/s en 30 segundos, 854 peticiones y 854 checks; p95 6,78 ms, peticiones fallidas 0 %, checks correctos 100 %.
- SCA sin hallazgos en `pom.xml`; Gitleaks sin filtraciones detectadas en los ocho commits analizados.
- Imagen con control crítico aprobado, pero 31 hallazgos totales inferiores al umbral: 27 MEDIUM y 4 LOW. SBOM con 222 elementos listados y un componente raíz adicional en metadatos.
- Despliegue local de v1 y v2, retorno a `1.0.0-v1` comprobado y humo correcto; pedir la versión esperada `9.9.9` produjo el fallo previsto.

Además de estas mediciones locales, el [baseline de CI](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942) aprobó sus cinco jobs y los PR #2 a #5 demostraron los bloqueos de dependencia/imagen, secreto, arquitectura y SAST, cerrándose sin fusionar. Esto no prueba capacidad sostenida de producción, ausencia de defectos ni finalización de toda la rúbrica. Desde GitHub se completaron dos releases con SLO aprobado (p95 ≈ 6,6 ms, 0 % de fallos) y una reversión verificada. 

**Reflexión personal (BORRADOR, pendiente de reescribir por el estudiante):** Lo más valioso del taller fue ver los controles fallar a propósito: hasta que el PR del secreto ficticio no se bloqueó, el pipeline era solo una lista de jobs en verde. También me llevo que la seguridad del pipeline no está solo en las herramientas sino en la configuración alrededor: el ruleset, el environment y no usar el runner propio en PR importan tanto como CodeQL o Trivy. Para el proyecto del curso quiero reutilizar la arquitectura hexagonal con ArchUnit, los escaneos de SCA, secretos e imagen como checks obligatorios y la reversión por digest. Lo que me costó más fue el runner propio y la diferencia entre aprobar un PR y aprobar un despliegue, y es lo que más tendría que cuidar si lo llevo a un equipo real.

Fuentes: [preguntas de la guía](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/README.md#8-reflexión-final-en-el-wiki), [riesgos documentados](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/docs/seguridad.md), [ADR-003](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/docs/adr/ADR-003-seguridad-del-pipeline.md), [CI/CD](https://github.com/ItsN3M3515/DYAS-DevSecOps/tree/main/.github/workflows).
