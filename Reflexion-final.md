# Reflexión final

## 1. ¿Qué diferencia hay entre SAST, SCA y el escaneo de imagen?

SAST analiza la calidad y seguridad de nuestro código fuente sin necesidad de compilar o ejecutar el servicio. En el proyecto, CodeQL confirmó en el [baseline](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942/job/125673245355) que la clase `SeguridadConfig` desactivaba la protección CSRF (hallazgo H-01). Cuando retiré esa excepción en el [PR #5](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/5), el [umbral del pipeline falló](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562195007/job/125675158485) adecuadamente con una severidad de 8.8. Mantuve la disciplina de no agregar excepciones falsas para forzar un estado verde artificial.

SCA evalúa las dependencias de terceros declaradas en los archivos de construcción (como `pom.xml`). El estado inicial de mi proyecto no registraba vulnerabilidades en sus librerías; sin embargo, al incluir voluntariamente `commons-text:1.9` en el [PR #2](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/2), el [job de SCA](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562169384/job/125675074610) detectó la vulnerabilidad crítica CVE-2022-42889 (corregible en la versión 1.10.0) y bloqueó la integración. Esto complementa las correcciones previas documentadas en H-03 y H-04 sobre Tomcat y Jackson.

El escaneo de imagen evalúa el artefacto final listo para ejecución: tanto los paquetes del sistema operativo base (Linux) como los JARs empaquetados. El mismo PR #2 también falló en el [job de imagen](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562169384/job/125675472303) porque la librería insegura `commons-text` ya había sido empaquetada dentro de `app.jar`. En el análisis local de `reservas:local`, Trivy identificó 31 hallazgos pertenecientes a la base Ubuntu 24.04 (27 MEDIUM y 4 LOW, como el paquete `dash`), mientras que el target de Java registró cero vulnerabilidades. El control crítico aprobó al no superar los umbrales de severidad, lo que evidencia que cumplir la política del pipeline es diferente a desplegar un contenedor totalmente libre de hallazgos.

**Reflexión personal:** Lo que me resultó más revelador fue ver al PR #2 fallar consecutivamente en dos controles distintos por la misma librería: SCA la capturó al analizar la declaración en `pom.xml`, y el escaneo de imagen la volvió a señalar dentro del compilado `app.jar`. Esto me demostró que no son capas redundantes, sino complementarias: una valida las declaraciones del proyecto y la otra examina el artefacto real que correrá en producción. A su vez, el hallazgo de CodeQL sobre CSRF hubiese sido invisible para las herramientas de dependencias o contenedor, pues pertenecía al diseño de mi propio código. Aunque el escaneo de imagen se siente más cercano al entorno real, el ejercicio me enseñó que la seguridad requiere la superposición de las tres herramientas para cubrir los puntos ciegos individuales.

---

## 2. ¿Por qué Gitleaks revisa todo el historial?

Git guarda un registro inmutable de todas las modificaciones históricas. Aunque eliminemos una credencial o un archivo en el commit actual, la información permanece accesible en los commits anteriores para cualquier persona con acceso al repositorio. Por este motivo, el workflow realiza una descarga completa del historial (`fetch-depth: 0`) para que Gitleaks inspeccione la totalidad de la cadena de commits y no únicamente el estado actual.

En la inspección local inicial se revisaron ocho commits sin encontrar filtraciones; posteriormente, la sincronización de `main` contenía cinco commits debido a diferencias en las referencias analizadas. Durante el ejercicio, el [PR #3](https://github.com/ItsN3M3515/DYAS-DevSecOps/pull/3) introdujo deliberadamente una clave ficticia, la cual fue detectada inmediatamente por el [job de secretos](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41562177633/job/125675101563) bajo el identificador `generic-api-key`. En un experimento local en un entorno aislado, removí la propiedad mediante un commit posterior; no obstante, Gitleaks continuó devolviendo código de salida 1 debido al commit inicial donde se introdujo el secreto.

Adicionalmente, comprobé que la presencia de esa rama ficticia causaba fallos colaterales en el escaneo de otras ramas debido a las referencias Git compartidas en el servidor. Tras solicitar autorización explícita y conservar la evidencia enmascarada, procedí a eliminar únicamente la rama remota afectada, lo que permitió que las comprobaciones subsiguientes volvieran a verde sin alterar el registro histórico del PR cerrado ni del commit original. La evidencia de este comportamiento quedó registrada en [`paso-7-secreto-historial.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-7-secreto-historial.json): el archivo actual ya no contenía la clave, pero el commit de eliminación `861770ccd466da90d6e91095bc3ab452be6f99da` mantuvo el reporte del commit expuesto `806c1518d562be84cfd77309a7c4980bda93d6be`.

**Reflexión personal:** Antes de realizar esta práctica, asumía erróneamente que eliminar una línea sensible mediante un nuevo commit bastaba para resolver una exposición. Confirmar que Gitleaks sigue marcando el error por el commit de origen me dejó claro que el historial es tan público y crítico como el código presente. Entendí también que borrar una rama limpia la ejecución del pipeline para el resto del equipo, pero no elimina el commit del objeto Git. Si una credencial real llega a ser subida, la única remediación efectiva es su inmediata revocación y rotación; modificar la historia o eliminar texto es puramente un trabajo de orden y limpieza, no de mitigación del riesgo.

---

## 3. ¿Por qué la imagen tiene un umbral menos estricto? ¿Lo endurecería?

El análisis de dependencias (SCA) bloquea hallazgos de severidad HIGH y CRITICAL que cuenten con parche de corrección disponible, mientras que el escaneo de la imagen de contenedor limita el bloqueo únicamente a vulnerabilidades CRITICAL con corrección. Esta diferencia responde a una priorización en el diseño pedagógico del taller: se busca distinguir la gestión de librerías bajo el control directo del desarrollador frente a los componentes y librerías del sistema operativo base del contenedor.

Dado que ambas herramientas emplean la marca `--ignore-unfixed`, la ausencia de parches no es el factor determinante en la diferencia de rigurosidad. El umbral actual del contenedor omite fallos HIGH corregibles, lo que implica que el paso del pipeline no debe ser interpretado como una ausencia total de vulnerabilidades en la imagen. Un endurecimiento apropiado consistiría en elevar la exigencia del escaneo de imagen a HIGH y CRITICAL corregibles, respaldado por un análisis de exposición del servicio, actualización constante de la imagen base y un proceso de revisión humana para excepciones justificadas.

En el caso de mi contenedor, la medición local arrojó 27 vulnerabilidades MEDIUM y 4 LOW, sin registrar ninguna en HIGH o CRITICAL. Esto demuestra que existe un margen para discutir la tolerancia al riesgo sin bloquear el trabajo del equipo.

**Reflexión personal:** Para el entorno de este proyecto, sí considero acertado endurecer el umbral a HIGH y CRITICAL corregibles. La evaluación de mi imagen local demostró que no contiene hallazgos en esas severidades, por lo que ajustar la regla no habría fallado mi pipeline actual y prevendría que vulnerabilidades altas con solución entren inadvertidamente a producción. Por otra parte, las 27 vulnerabilidades MEDIUM y 4 LOW provienen directamente de la distribución Ubuntu 24.04 y no dependen de nuestro código, por lo que bloquear el despliegue por ellas no aportaría valor real; basta con monitorearlas y actualizar periódicamente la imagen base. Decidí mantener la configuración acordada en el repositorio para respetar la trazabilidad de las decisiones tomadas.

---

## 4. ¿Qué riesgo introduce el runner propio y cómo se mitigó?

Un runner *self-hosted* ejecuta workflows en una infraestructura administrada localmente. Si una solicitud de extracción (PR) maliciosa o no verificada lograra ejecutarse sobre esa máquina, un atacante podría ejecutar comandos arbitrarios, acceder a credenciales en memoria o comprometer el socket de Docker del entorno. Por este motivo, la segregación entre las fases de integración y despliegue es una medida de seguridad fundamental.

Para mitigar este riesgo, las comprobaciones de los PRs se asignaron a los runners administrados por GitHub, reservando la etiqueta `[self-hosted, linux, dyas]` de manera exclusiva para las etapas de despliegue y reversión en la rama principal. Se validó la protección de la rama `main` mediante el [ruleset activo](https://github.com/ItsN3M3515/DYAS-DevSecOps/rules/26415313), garantizando la restricción de *force push*, la prohibición de borrado de rama y la exigencia de comprobaciones de estado. Asimismo, el entorno de `produccion` quedó limitado a despliegues provenientes de `main` y etiquetas de versión `v*`.

Para la infraestructura local configuré la máquina Powerstation, registrando el runner `dyas-powerstation` (versión 2.338.2) previa verificación del digest del binario. El servicio quedó configurado y activo bajo el usuario de sistema `pablo`, verificándose su estado mediante [`paso-8-servicio-verificado.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-servicio-verificado.txt), [`paso-8-runner-online.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-8-runner-online.json) y [`estado-taller.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/estado-taller.json). Este runner procesó satisfactoriamente las publicaciones de las versiones `v1.0.0` y `v1.0.1`, así como la reversión manual ([run 41567504485](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41567504485)).

Debido a la limitación de GitHub que impide a un autor aprobar sus propias solicitudes de extracción en proyectos individuales, el 3 de noviembre de 2026 ajusté temporalmente la regla `proteger-main` a 0 aprobaciones requeridas para fusionar el PR #1 (commit `202f2ae`) con todos sus checks en verde, restableciendo inmediatamente la exigencia a 1 aprobación sin permitir ningún bypass, tal como consta en [`paso-10-ruleset-despues.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-10-ruleset-despues.json). El pipeline de CD tras la fusión culminó de manera exitosa en la ejecución [41569088390](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41569088390).

---

## 5. ¿Qué habría que cambiar para pasar a entrega continua?

En un modelo de Despliegue Continuo (*Continuous Deployment*), cualquier cambio que supere exitosamente las etapas del pipeline se publica automáticamente en producción. En cambio, la Entrega Continua (*Continuous Delivery*) mantiene automatizada toda la fase de construcción y verificación, pero introduce un punto de decisión de negocio antes de liberar el servicio a los usuarios.

Para adaptar el proyecto hacia Entrega Continua, el cambio clave consiste en configurar la exigencia de revisores requeridos dentro de las políticas de protección del entorno (*environment*) `produccion` en GitHub. De esta manera, el workflow procesa la compilación, pruebas y análisis de seguridad, y se detiene automáticamente a la espera de la aprobación manual de un perfil autorizado antes de ejecutar las tareas de despliegue en el runner.

Esta aprobación de despliegue opera de forma independiente a la revisión del código en el PR; no requiere modificar los permisos de los flujos de trabajo ni relajar los controles de seguridad del repositorio.

**Reflexión personal:** En el contexto de este proyecto, considero que la Entrega Continua es el esquema ideal. Al trabajar en equipos reducidos y con ventanas de lanzamiento definidas (por ejemplo, previas a una presentación o demo), es conveniente mantener la potestad de decidir el momento preciso en que el artefacto entra en producción. Con los revisores requeridos en el entorno de `produccion`, el sistema efectúa la preparación pesada automáticamente y deja la decisión final a un clic. Reservaría el Despliegue Continuo para una etapa posterior, cuando la cobertura de pruebas automatizadas y la capacidad de reversión ante fallos estén completamente consolidadas.

---

## 6. ¿Qué ataque evita la firma que no evita el escaneo?

Un escaneo de vulnerabilidades analiza los componentes internos de una imagen en busca de fallos conocidos, pero no puede corroborar la procedencia o autoría del artefacto. Si un atacante con acceso de escritura al registro de contenedores alterara una imagen o subiera un artefacto malicioso construido fuera del pipeline, dicha imagen podría superar las pruebas de escaneo si no contiene paquetes con vulnerabilidades indexadas en bases de datos de CVE.

La firma digital de imágenes (implementada con Cosign) resuelve esta amenaza al vincular el digest inmutable del contenedor con la identidad del flujo de trabajo autorizado (`cd.yml`) ejecutado desde las ramas o etiquetas permitidas. Durante el despliegue, el runner valida la firma digital antes de proceder a la ejecución. Si la imagen no fue generada por el workflow oficial o si la etiqueta fue movida hacia un artefacto distinto, la verificación falla y el despliegue se detiene de inmediato. La firma autentica el origen y garantiza la integridad del paquete; no reemplaza la búsqueda de vulnerabilidades ni evita el código malicioso si este llegara a comprometer el código fuente original.

En el proyecto, la validación de firma se verificó en las ejecuciones públicas [41566023549](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566023549) y [41566783037](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566783037), donde el job de despliegue confirmó el mensaje `Firma válida` para los hashes `sha256:906026f5…2f58` y `sha256:3c46cea2…7190`, desplegando estrictamente por digest. De igual manera, el proceso de reversión manual ([run 41567504485](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41567504485)) auditó la firma de la versión `1.0.0` antes de reinstalarla.

---

## Síntesis de resultados y conclusión

Los análisis y pruebas ejecutados localmente sustentan la solidez del sistema analizado:

* **Pruebas y Cobertura:** 60 casos de prueba unitarios/arquitectura y 4 de integración completados sin fallos ni omisiones. La capa de dominio alcanzó un 100% de cobertura de líneas (71/71).
* **Salud del Servicio:** Verificación correcta de API y PostgreSQL bajo el usuario no privilegiado UID 10001. Endpoint `/actuator/env` bloqueado (403) para el rol GESTOR y perfil CONSULTA restringido según requerimientos.
* **Pruebas de Carga (k6):** 600 iteraciones a 20 req/s durante 30 segundos; 854 peticiones completadas con 0% de fallos, 100% de checks exitosos y un percentil 95 (p95) de tiempo de respuesta de 6,78 ms.
* **Escaneos de Seguridad Local:** SCA en `pom.xml` sin hallazgos; Gitleaks en el historial local de 8 commits sin filtraciones detectadas. Escaneo de imagen con control crítico aprobado, registrando 31 hallazgos menores de la distribución base Ubuntu (27 MEDIUM, 4 LOW) y un SBOM compuesto por 222 elementos.
* **Despliegues y Reversión:** Validación del ciclo de vida con versiones `v1.0.0` y `v1.0.1`, confirmando la reversión controlada a la versión `1.0.0-v1` y la respuesta esperada ante solicitudes de versiones inexistentes.

Adicionalmente, el [baseline de CI](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41561590942) ratificó la aprobación de sus cinco jobs, mientras que los PRs del #2 al #5 demostraron la efectividad de las barreras automatizadas ante violaciones de SCA, exposición de secretos, arquitectura y SAST.

**Reflexión final:** El aspecto más valioso de esta experiencia fue presenciar el fallo controlado de las salvaguardas: un pipeline de seguridad solo demuestra su utilidad cuando bloquea de forma efectiva un intento de integración riesgoso. Asimismo, comprendí que la seguridad de un proyecto no depende únicamente de la instalación de escáneres, sino de la articulación con las reglas del entorno (rulesets de ramas, aislamiento de runners y verificación de firmas). Para futuros desarrollos me llevo como práctica fundamental la arquitectura hexagonal respaldada por ArchUnit, los escaneos automatizados obligatorios en los PRs y los despliegues referenciados por digest firmado.