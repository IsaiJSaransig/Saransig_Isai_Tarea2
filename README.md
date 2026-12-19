# S2- Tarea: Pipeline de integración y entrega continua verificable

El proyecto implementa un pipeline de integración y entrega continua para Comercial Andina. El flujo valida la infraestructura definida con Bicep, comprueba la aplicación Python, verifica su disponibilidad y prepara un artefacto final que reúne los componentes validados.

---

## 1. Comportamiento de la aplicación

La aplicación utiliza la variable de entorno `MAINTENANCE_MODE` para controlar su disponibilidad mediante el endpoint `GET /salud`.

| Configuración | Respuesta HTTP | Estado |
|---|---:|---|
| `MAINTENANCE_MODE=false` | 200 | `activo` |
| Variable no definida | 200 | `activo` |
| `MAINTENANCE_MODE=true` | 503 | `mantenimiento` |

El modo de mantenimiento permite comprobar que el pipeline identifica correctamente cuándo la aplicación no está disponible para su entrega.

## 2. Pipeline CI/CD en GitHub Actions

El pipeline está compuesto por cuatro jobs:

### 2.1. `validar_iac` — Validación de infraestructura Bicep

Comprueba que la infraestructura y sus parámetros sean válidos antes de preparar la entrega.

Actividades principales:

- Descarga el repositorio e instala la versión de Bicep definida en `.bicep-version`.
- Comprueba la versión instalada.
- Compila `main.bicep` y ejecuta el linter.
- Compila los archivos de parámetros de los entornos `dev` y `test`.
- Ejecuta la validación de Snapshot para ambos entornos.
- Registra el commit e identifica la integridad de los archivos generados mediante SHA-256.
- Publica el artefacto `infraestructura-validada`.

### 2.2. `probar_app` — Pruebas de la aplicación Python

Comprueba la sintaxis y el funcionamiento de la aplicación.

Actividades principales:

- Configura Python 3.12.
- Comprueba la sintaxis del código mediante `compileall`.
- Ejecuta las pruebas automatizadas con `unittest`.
- Conserva el registro de pruebas en el artefacto `evidencia-pruebas`, incluso si el job falla.
- Empaqueta la aplicación en `portal-pedidos.tgz`.
- Registra el commit y genera el archivo `SHA256SUMS`.
- Publica el artefacto `aplicacion-validada`.

### 2.3. `verificar_entrega` — Verificación de disponibilidad

Depende de `probar_app` y comprueba el mismo paquete generado por ese job, sin volver a construirlo.

Actividades principales:

- Descarga `aplicacion-validada`.
- Verifica la integridad del paquete mediante SHA-256.
- Extrae y ejecuta la aplicación.
- Configura `MAINTENANCE_MODE` según la opción seleccionada en la ejecución manual; para los demás eventos utiliza `false`.
- Consulta el endpoint `/salud`.
- Acepta la entrega únicamente cuando obtiene HTTP 200 y el estado `activo`.

### 2.4. `preparar_artefacto` — Preparación de la entrega final

Depende de que `validar_iac`, `probar_app` y `verificar_entrega` finalicen correctamente.

Actividades principales:

- Descarga los artefactos `infraestructura-validada` y `aplicacion-validada`.
- Comprueba que ambos correspondan al mismo commit de GitHub.
- Verifica nuevamente sus archivos SHA-256.
- Genera `registro-entrega.txt` con el commit y el identificador de ejecución.
- Publica el artefacto final `entrega-${{ github.sha }}`, que contiene la infraestructura y la aplicación verificadas.

Los artefactos intermedios y finales tienen una retención de 7 días.

---

## 3. Resultado de las ejecuciones

El comportamiento esperado depende del modo de mantenimiento seleccionado:

| Escenario | Pruebas de aplicación | Verificación de entrega | Artefacto final |
|---|---|---|---|
| `maintenance_mode=false` | Correctas | Correcta: HTTP 200 | Se genera |
| `maintenance_mode=true` | Correctas | Rechazada: HTTP 503 | No se genera |

Las pruebas unitarias y la verificación de disponibilidad cumplen objetivos distintos. Las primeras comprueban el comportamiento de la aplicación, incluidos sus escenarios de mantenimiento. La segunda comprueba que la aplicación esté disponible para su entrega. Por eso, activar el mantenimiento no implica que las pruebas unitarias deban fallar, pero sí impide completar el pipeline.

---

## 4. Evidencias de ejecución

Agregar los enlaces a las ejecuciones realizadas desde GitHub Actions:

| Ejecución | Modo | Resultado esperado | Enlace |
|---|---|---|---|
| Ejecución normal | `false` | Pipeline completado y artefacto final generado | https://github.com/IsaiJSaransig/Saransig_Isai_Tarea2/actions/runs/49893919479 |
| Ejecución de mantenimiento | `true` | Pruebas correctas, entrega rechazada por HTTP 503 | https://github.com/IsaiJSaransig/Saransig_Isai_Tarea2/actions/runs/49894519491 |

---

## 5. Estado final

La configuración final de entrega utiliza `MAINTENANCE_MODE=false`, de modo que la aplicación responde con HTTP 200 y estado `activo`.

El pipeline permite validar por separado la infraestructura y la aplicación, verificar la integridad y trazabilidad de los artefactos, y generar una entrega final únicamente cuando todas las comprobaciones requeridas son satisfactorias.
