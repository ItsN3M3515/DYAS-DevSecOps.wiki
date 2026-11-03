# Reversión

## Qué se recupera

Revertir consiste en desplegar una imagen anterior conocida y verificar que vuelve a funcionar. No consiste únicamente en que un comando termine o en que un contenedor se cree. El procedimiento conserva los datos de PostgreSQL; por ello el esquema debe seguir siendo compatible con la versión anterior.

`deploy.sh` registra imagen actual y anterior en el directorio de estado. `rollback.sh` acepta una imagen explícita o usa la anterior registrada y vuelve a ejecutar la prueba de humo. Como esta llamada del script no pasa una versión esperada, la verificación explícita de `/actuator/info` o un humo con la versión prevista es necesaria para acreditar qué versión volvió.

## Ensayo local realizado

| Etapa | Resultado | Evidencia local |
|---|---|---|
| Construir y desplegar v1 | Salud y humo correctos para `1.0.0-v1`. | [`paso-5-build-v1.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-build-v1.log), [`paso-5-deploy-v1.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-deploy-v1.log), [`paso-5-humo-v1.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-humo-v1.log). |
| Construir y desplegar v2 | Salud y humo correctos para `1.0.0-v2`. | [`paso-5-build-v2.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-build-v2.log), [`paso-5-deploy-v2.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-deploy-v2.log), [`paso-5-humo-v2.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-humo-v2.log). |
| Volver de v2 a v1 | Reversión correcta; la versión observada fue `1.0.0-v1` y el humo con esa expectativa aprobó. | [`paso-5-rollback.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-rollback.log), [`paso-5-version-restaurada.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-version-restaurada.json), [`paso-5-humo-restaurada.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-humo-restaurada.log). |
| Prueba negativa | Esperar deliberadamente `9.9.9` hizo fallar el humo con código 1 porque el servicio respondía `1.0.0-v1`. | [`paso-5-version-incorrecta.log`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-5-version-incorrecta.log). |

El JSON leído después de revertir fue `{"app":{"version":"1.0.0-v1"}}`. La prueba negativa demuestra que la comparación de versión detecta una expectativa incorrecta; no fue un fallo de despliegue ni una demostración de rollback automático del pipeline.

## Reversión desde GitHub

El workflow CD permite una reversión manual mediante *Run workflow*, indicando el tag de una imagen publicada. El job valida el tag, verifica la firma, despliega la imagen indicada por digest y ejecuta humo. También existe una reversión automática si falla el despliegue, el humo o el SLO; no se forzó un fallo para demostrarla.

Se ejecutó la modalidad **manual** con `tag=1.0.0` en la [ejecución 41567504485](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41567504485), con resultado `success`.

| Identificador | Evidencia |
|---|---|
| RE-01 | `v1.0.0` ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566023549), `sha256:906026f5…2f58`) y `v1.0.1` ([run](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41566783037), `sha256:3c46cea2…7190`), ambas desplegadas y verificadas en Powerstation. |
| RE-02 | [Reversión manual 41567504485](https://github.com/ItsN3M3515/DYAS-DevSecOps/actions/runs/41567504485). |
| RE-03 | Antes: `1.0.1+sha.60bf8bf`. Objetivo: `ghcr.io/itsn3m3515/dyas-devsecops:1.0.0@sha256:906026f502885e4b588a08aea28c4cfa6af6377b6330dbd3792e96a8d5072f58` (firma válida). Después: `{"app":{"version":"1.0.0+sha.60bf8bf"}}` ([`paso-9-version-tras-reversion.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-9-version-tras-reversion.json)). |
| RE-04 | El humo del job aprobó e informó `versión desplegada: {"app":{"version":"1.0.0+sha.60bf8bf"}}`; la lectura posterior de `/actuator/info` coincide. |
| RE-05 | Servicio restaurado y saludable. El contenedor de PostgreSQL no se recreó durante los tres despliegues ([`paso-9-contenedores-tras-reversion.txt`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-9-contenedores-tras-reversion.txt)), por lo que el volumen de datos se conservó. Las dos releases comparten commit y solo difieren en la versión incrustada, así que la reversión demuestra el mecanismo, no la compatibilidad entre esquemas distintos. |

Resumen: [`paso-9-cd-github.json`](https://raw.githubusercontent.com/wiki/ItsN3M3515/DYAS-DevSecOps/evidencia/paso-9-cd-github.json).

Fuentes: [rollback.sh](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/scripts/rollback.sh), [deploy.sh](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/scripts/deploy.sh), [smoke-test.sh](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/scripts/smoke-test.sh), [CD](https://github.com/ItsN3M3515/DYAS-DevSecOps/blob/main/.github/workflows/cd.yml).
