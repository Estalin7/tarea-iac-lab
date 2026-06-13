# Entrega del Laboratorio de Observabilidad

**Curso:** Infraestructura como Código  
**Laboratorio:** Grafana, Prometheus y Loki — Semana 10  
**Alumno:** Rabanal Ocampo, Harley Estalin  
**Docente:** Ing. Leturia Rodriguez, Walter Ivan  
**Universidad:** Universidad Privada Antenor Orrego — Trujillo, Perú 2026  

---

## 1. Descripción general

En este laboratorio se implementó un stack de observabilidad usando Docker Compose. El entorno incluye una aplicación frontend, un backend, Prometheus para métricas, Loki para logs, Grafana para visualización y alertas, Alloy como recolector de logs, cAdvisor para métricas de contenedores y node-exporter para métricas del host.

El objetivo principal fue levantar el stack, validar los servicios, construir un dashboard con métricas y logs, configurar una alerta de CPU mayor al 50% y cerrar el ciclo de observabilidad mediante un webhook que registra la alerta como log en Loki.

---

## 2. Arquitectura del laboratorio

```mermaid
flowchart LR
    subgraph apps["Aplicaciones"]
        FE["Frontend (Hello World)"]
        BE["Backend / API"]
    end

    subgraph infra["Exporters de infraestructura"]
        NE["node-exporter (CPU host)"]
        CA["cAdvisor (CPU contenedores)"]
    end

    PROM["Prometheus (métricas)"]
    LOKI["Loki (logs)"]
    ALLOY["Alloy (recolector de logs)"]
    GRAF["Grafana (dashboards + alarmas)"]

    FE -->|/metrics| PROM
    BE -->|/metrics| PROM
    NE --> PROM
    CA --> PROM

    FE -.stdout.-> ALLOY
    BE -.stdout.-> ALLOY
    infra -.stdout.-> ALLOY
    ALLOY --> LOKI

    PROM --> GRAF
    LOKI --> GRAF
```

Las aplicaciones (un frontend y un backend "Hello World") **ya están desplegadas** por el stack: emiten métricas en `/metrics` y escriben logs en formato JSON que Alloy recoge y envía a Loki.

## 3. Comandos utilizados

Levantar el stack:

```bash
docker compose up -d --build
```

Verificar el estado de los contenedores:

```bash
docker compose ps
```

Revisar logs de un servicio específico:

```bash
docker compose logs <nombre-servicio>

docker compose logs grafana
```

Detener el stack conservando datos:

```bash
docker compose down
```

Reiniciar completamente y borrar todos los datos:

```bash
docker compose down -v
```

---

## 4. Servicios validados

| Servicio | URL | Validación |
|---|---|---|
| Frontend | http://localhost:8080 | Página Hello World + botones de tráfico y carga |
| Backend métricas | http://localhost:3001/metrics | Métricas expuestas en formato Prometheus |
| Grafana | http://localhost:3000 | Dashboard, logs y alertas — admin/admin |
| Prometheus | http://localhost:9090/targets | Todos los targets en estado UP |
| Alloy | http://localhost:12345 | Todos los componentes en estado Healthy |

En Prometheus se revisó la sección **Target health** y todos los servicios (backend, cadvisor, frontend, node-exporter, prometheus) aparecieron en estado UP.

En Alloy se verificó que sus componentes estén en estado Healthy, confirmando que el recolector está enviando logs correctamente hacia Loki.

En Grafana se validó que las fuentes de datos Prometheus y Loki estén configuradas y activas (aprovisionadas automáticamente como código al iniciar el stack).

---




## 5. Dashboard construido en Grafana

Se creó el dashboard **Observabilidad — Harley Rabanal**, con los siguientes paneles:

| Panel | Fuente | Query |
|---|---|---|
| CPU contenedor backend (%) | Prometheus | `sum(rate(container_cpu_usage_seconds_total[1m])) * 100` |
| CPU del host (%) | Prometheus | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)` |
| Logs de aplicación (API + frontend) | Loki | `{tier="application"} \| json` |
| Logs de infraestructura | Loki | `{tier="infrastructure"}` |

### Nota técnica sobre la query de CPU del contenedor

La guía propone usar `sum(rate(container_cpu_usage_seconds_total{name="lab-backend"}[1m])) * 100`. Sin embargo, en Docker Desktop sobre Windows, cAdvisor no expuso los contenedores individuales con la etiqueta `name="lab-backend"`. Solo aparecieron identificadores generales como `/`, `/docker`, `/docker/buildkit` y `/restricted`.

Por ese motivo se usó la query sin el filtro `name`:

```promql
sum(rate(container_cpu_usage_seconds_total[1m])) * 100
```

Esta métrica es recolectada por Prometheus desde el servicio backend y permite visualizar el consumo de CPU del backend, así como configurar la alerta cuando supera el 50%.

El panel de CPU del host incluye datos reales ya que node-exporter sí levantó correctamente en la ejecución final del laboratorio.

---

## 6. Logs de aplicación

Se configuró el panel con fuente Loki y tipo Logs usando la query:

```logql
{tier="application"} | json
```

Se aplicó también el filtro por nivel para mostrar únicamente errores:

```logql
{tier="application"} | json | level="ERROR"
```

---

## 7. Logs de infraestructura

Panel con fuente Loki, tipo Logs, query:

```logql
{tier="infrastructure"}
```

Este panel muestra los eventos internos (informativos y errores controlados) de los servicios base del stack: Prometheus, Loki, Grafana, Alloy y exporters.

Con ambos paneles de logs se cumple el objetivo de diferenciar métricas de aplicación, métricas de infraestructura, logs de aplicación y logs de infraestructura dentro de Grafana.

---

## 8. Alarma configurada

Se configuró en **Alerting → Alert rules** la regla llamada **CPU backend > 50%**:

| Parámetro | Valor |
|---|---|
| Nombre | CPU backend > 50% |
| Query | `sum(rate(container_cpu_usage_seconds_total[1m])) * 100` |
| Condición | IS ABOVE 50 |
| Evaluation interval | 10s |
| Pending period | 30s |
| Etiqueta | severity = warning |
| Carpeta | alertas |

---

## 9. Prueba de la alarma — estado Firing

Para probar la alarma, desde el frontend en `http://localhost:8080` se presionó el botón **Generar carga de CPU (30s)**. El frontend respondió con:

```json
{
  "status": "carga de CPU iniciada",
  "seconds": 30
}
```

La alerta pasó correctamente por los estados **Normal → Pending → Firing**, confirmando que la regla fue configurada correctamente y que Grafana detectó el consumo de CPU por encima del umbral establecido.

---

## 10. Ciclo cerrado: alarma → log

Se configuró un contact point de tipo **Webhook** apuntando a:

```
http://backend:3001/alerts
```

Cuando la alerta se disparó, Grafana envió la notificación al backend. El backend registró el evento como log visible en el panel de logs de aplicación mediante el filtro:

```logql
{tier="application"} | json | msg="grafana_alert_received"
```

El sistema registró dos eventos:

- `ERROR` — `grafana_alert_received` con `alert_status: "firing"` — cuando la CPU superó el umbral
- `INFO` — `grafana_alert_received` con `alert_status: "resolved"` — cuando el consumo volvió a la normalidad

Esto valida la comunicación bidireccional continua y el ciclo completo de observabilidad:

```
métrica supera umbral → Grafana genera alerta (Firing)
→ webhook notifica al backend → backend registra log
→ Loki indexa el log → Grafana muestra el log en el dashboard
→ métrica baja → alerta se resuelve (Resolved) → nuevo log registrado
```

---

## 11. Respuestas a las preguntas del laboratorio

### 11.1 ¿Por qué necesitamos Loki además de Prometheus si ya tenemos /metrics?

Prometheus está diseñado exclusivamente para recolectar y almacenar métricas numéricas en el tiempo: CPU, memoria, peticiones por segundo, duración de solicitudes. No está pensado para almacenar ni consultar texto libre.

Loki complementa a Prometheus porque permite guardar y buscar los logs generados por los contenedores: errores, advertencias, eventos del backend, registros del frontend y mensajes de infraestructura. Ambas herramientas responden preguntas distintas: Prometheus ayuda a saber **qué está pasando** mediante números, mientras que Loki ayuda a entender **por qué está pasando** mediante el texto de los logs.

### 11.2 ¿Qué ventaja aporta que las fuentes de datos de Grafana estén aprovisionadas como código y no creadas a mano?

La principal ventaja es que la configuración se vuelve reproducible, versionable y libre de errores humanos. Al definir Prometheus y Loki como datasources en archivos de configuración, Grafana los carga automáticamente al iniciar sin que nadie tenga que hacer clic en la interfaz. Esto garantiza que cualquier persona que clone el repositorio y ejecute `docker compose up` obtenga exactamente el mismo entorno, alineándose con el principio fundamental de Infraestructura como Código.

### 11.3 El panel "CPU contenedor" y el panel "CPU host" pueden mostrar valores muy distintos. ¿Por qué? ¿Cuál usarías para alertar sobre una aplicación concreta?

Miden niveles diferentes del sistema. El panel de CPU del contenedor mide el consumo de un proceso específico (el backend) aislado del resto. El panel de CPU del host mide el uso total de la máquina, incluyendo todos los contenedores, el sistema operativo y cualquier otro proceso en ejecución.

Para alertar sobre una aplicación concreta se debe usar la métrica de CPU del contenedor, porque permite identificar si ese servicio específico está consumiendo recursos en exceso sin que el consumo general del sistema distorsione la señal. La métrica del host es más útil para detectar saturación general de la infraestructura.

### 11.4 ¿Qué diferencia hay entre el evaluation interval y el pending period de una alarma?

- **Evaluation interval:** indica cada cuánto tiempo Grafana evalúa la condición de la alerta. Con 10 segundos configurados, Grafana revisa la métrica cada 10 segundos.
- **Pending period:** indica cuánto tiempo debe mantenerse la condición verdadera antes de que la alerta pase al estado Firing. Con 30 segundos, la CPU debe permanecer por encima del 50% durante ese tiempo de forma continua antes de disparar, evitando falsas alarmas por picos momentáneos muy cortos.

---

## 12. Explicación de cada componente del stack

Este stack de observabilidad integra herramientas especializadas para un monitoreo completo:

- **Prometheus** — motor central que recolecta y almacena métricas en series de tiempo. Consulta periódicamente los endpoints `/metrics` de las aplicaciones y exporters.
- **cAdvisor** — exporter que expone métricas de uso de recursos por cada contenedor Docker (CPU, memoria, red, disco).
- **node-exporter** — exporter que expone métricas del servidor host (CPU del sistema, memoria RAM, discos, interfaces de red).
- **Grafana Alloy** — agente recolector de logs que captura la salida stdout/stderr de cada contenedor y la envía etiquetada hacia Loki.
- **Loki** — sistema de almacenamiento e indexación de logs diseñado para ser ligero y eficiente, complemento directo de Prometheus.
- **Grafana** — plataforma visual que unifica Prometheus y Loki como fuentes de datos, permite construir dashboards interactivos y gestiona el motor de alertas que notifica al backend ante anomalías.

---

## 13. Instrucciones para validar el trabajo

### Clonar el repositorio

```bash
git clone https://github.com/Estalin7/tarea-iac-lab.git
cd tarea-iac-lab
```

### Levantar el stack

```bash
docker compose up -d --build
```

> **Usuarios de Windows con WSL2:** si `lab-node-exporter` falla, ver sección 5. El resto del stack funciona correctamente sin él.

### Verificar contenedores activos

```bash
docker compose ps
```

### Abrir los servicios principales

- Frontend: http://localhost:8080
- Backend: http://localhost:3001/metrics
- Grafana: http://localhost:3000 (admin / admin)
- Prometheus: http://localhost:9090/targets
- Alloy: http://localhost:12345

### Abrir el dashboard

Navegar a: **Dashboards → Observabilidad — Harley Rabanal**

Paneles a validar:
- CPU contenedor backend (%)
- CPU del host (%)
- Logs de aplicación (API + frontend)
- Logs de infraestructura

### Probar la alarma

Desde el frontend presionar **Generar carga de CPU (30s)** y en **Alerting → Alert rules** verificar que la alerta pase a estado **Firing**.

### Validar el ciclo alarma → log

En el panel de logs de aplicación verificar que aparezca el mensaje `grafana_alert_received` con `alert_status: "firing"` y luego `alert_status: "resolved"`.

---

## 15. Conclusión

El laboratorio permitió implementar un stack completo de observabilidad usando herramientas modernas como Grafana, Prometheus, Loki y Alloy. Se logró:

- ✓ Levantar el stack completo con un único comando `docker compose up -d --build`
- ✓ Monitorear métricas del backend y del host mediante Prometheus
- ✓ Consultar logs de aplicación e infraestructura mediante Loki y Alloy
- ✓ Construir un dashboard con 4 paneles que diferencian métricas y logs por nivel
- ✓ Configurar una alerta de CPU mayor al 50% con pending period de 30s
- ✓ Comprobar el ciclo completo: métrica → alerta Firing → webhook → log → resolución


Con ello se demuestra la importancia de la observabilidad dentro de Infraestructura como Código: permite desplegar, monitorear y validar el comportamiento del sistema de forma reproducible, garantizando entornos confiables y trazables en producción.

---

*Laboratorio completado  — Rabanal Ocampo, Harley Estalin — UPAO 2026*