# Monitoreo y Observabilidad con Docker

**Docker Avanzado y DevOps — Grupo 3**
Universidad Cristiana Evangélica Nuevo Milenio (UCENM)
Asignatura: Sistemas Operativos II

---

## Descripción del proyecto

Este proyecto implementa un ambiente Docker completo para el monitoreo y observabilidad en tiempo real de aplicaciones contenerizadas. Se despliega una aplicación web de ejemplo (Nginx) y se monitorea su consumo de CPU, memoria y red utilizando cAdvisor, Prometheus y Grafana, incluyendo una alerta real configurada para uso alto de CPU.

## Objetivo

Implementar herramientas de monitoreo para supervisar el estado y rendimiento de aplicaciones contenerizadas mediante métricas, registros y paneles de visualización.

## Arquitectura

```
                    Navegador
                        |
        --------------------------------------
        |                |                    |
    app (Nginx)       Grafana <----------  Prometheus
     :8082             :3000                 :9090
        |                                     |
        |                              scrapea métricas
        |                                     |
         -------- monitoreado por -------> cAdvisor
                                              :8083
                                               |
                                    lee estadísticas del
                                    Docker Engine / host
```

**Flujo de datos:**
1. cAdvisor recolecta métricas de CPU, memoria, red y disco de todos los contenedores Docker del host.
2. Prometheus consulta ("scrapea") esas métricas de cAdvisor cada 5 segundos y las almacena como series de tiempo.
3. Grafana consulta a Prometheus y las visualiza en dashboards interactivos, y evalúa la regla de alerta cada 1 minuto.
4. La app Nginx es el servicio de ejemplo que se está monitoreando.

## Tecnologías utilizadas

| Herramienta | Función | Puerto |
|---|---|---|
| Docker / Docker Compose | Orquestación de contenedores | — |
| Nginx (alpine) | Aplicación web monitoreada | 8082 |
| cAdvisor | Recolección de métricas por contenedor | 8083 |
| Prometheus | Almacenamiento y consulta de métricas | 9090 |
| Grafana | Visualización en dashboards y alertas | 3000 |

## Estructura del repositorio

```
docker-monitoreo-grupo3/
├── app/
│   ├── Dockerfile              # Imagen personalizada de Nginx
│   └── html/
│       └── index.html          # Página web de ejemplo
├── prometheus/
│   └── prometheus.yml          # Configuración de scraping
├── grafana/
│   └── provisioning/
│       ├── datasources/
│       │   └── datasource.yml       # Conexión automática a Prometheus (uid: prometheus-ds)
│       ├── dashboards/
│       │   ├── dashboard-provider.yml
│       │   └── docker-monitoreo-dashboard.json  # Dashboard con 4 paneles
│       └── alerting/
│           └── rules.yml            # Regla de alerta: CPU alto por contenedor
├── docker-compose.yml          # Orquestación de los 4 servicios
└── README.md
```

## Instalación y ejecución

### Requisitos previos
- Docker Desktop instalado y en ejecución
- Puertos libres: 8082, 8083, 9090, 3000 (si alguno está ocupado, edita el docker-compose.yml y cambia el primer número del mapeo de puertos)

### Pasos

1. Clona este repositorio:
   ```bash
   git clone <url-del-repositorio>
   cd docker-monitoreo-grupo3
   ```

2. Levanta el stack completo:
   ```bash
   docker compose up -d --build
   ```

3. Verifica que los 4 contenedores estén corriendo:
   ```bash
   docker ps
   ```

4. Accede a los servicios:
   - App monitoreada: http://localhost:8082
   - cAdvisor: http://localhost:8083
   - Prometheus (targets): http://localhost:9090/targets
   - Grafana: http://localhost:3000 (usuario: admin, contraseña: admin)

5. En Grafana, ve a Dashboards → "Grupo 3 - Monitoreo de Contenedores" para ver las 4 gráficas en tiempo real (CPU, memoria, red recibida, red enviada).

6. En Grafana, ve a Alerting → Alert rules → carpeta "Alertas Grupo 3" para ver la regla "CPU alto por contenedor", provisionada automáticamente.

### Detener el ambiente

```bash
docker compose down
```

**Nota sobre reinicios:** si necesitas reiniciar solo Grafana después de cambiar algún archivo de provisioning, usa `docker compose stop grafana && docker compose rm -f grafana && docker compose up -d` en vez de `docker compose restart grafana`. Grafana guarda el estado del datasource en su base de datos interna del contenedor, y un simple restart puede generar un conflicto ("data source not found") si el archivo de configuración cambió. Recrear el contenedor evita ese problema.

## Métricas monitoreadas

- Uso de CPU por contenedor (%) — basado en `container_cpu_usage_seconds_total`
- Uso de memoria por contenedor (MB) — basado en `container_memory_usage_bytes`
- Tráfico de red recibido (bytes/s) — basado en `container_network_receive_bytes_total`
- Tráfico de red enviado (bytes/s) — basado en `container_network_transmit_bytes_total`

## Alertas

Se configuró una alerta real en Grafana (no solo el dashboard), usando el mismo enfoque de provisioning automático:

- **Regla:** `cpu-alto-contenedor`, dentro de la carpeta "Alertas Grupo 3"
- **Condición:** el uso de CPU de un contenedor supera 80% durante más de 1 minuto (`for: 1m`)
- **Consulta base:** `sum(rate(container_cpu_usage_seconds_total{name!=""}[1m])) by (name) * 100`
- **Evaluación:** cada 1 minuto (`interval: 1m`)
- **Probada en vivo:** se generó carga artificial de CPU con un contenedor de prueba y se confirmaron los 3 estados: `Normal` → `Pending` → `Firing`

El archivo de la regla está en `grafana/provisioning/alerting/rules.yml` y se carga automáticamente al levantar el stack, sin configuración manual.

## Generación de carga de prueba

Para ver picos de consumo en las gráficas y activar la alerta durante la demo:

```bash
# Carga de red
docker run -d --name load-red --network docker-monitoreo-grupo3_monitoreo alpine sh -c "while true; do wget -q -O- http://app-nginx:80 > /dev/null; done"

# Carga de CPU (esto es lo que dispara la alerta después de 1 minuto)
docker run -d --name load-cpu --network docker-monitoreo-grupo3_monitoreo alpine sh -c "while true; do :; done"
```

Para detenerla:
```bash
docker stop load-red load-cpu
docker rm load-red load-cpu
```

## Diagnóstico y comandos útiles

| Comando | Uso |
|---|---|
| `docker ps` | Ver contenedores activos |
| `docker stats` | Ver consumo de recursos en tiempo real desde la terminal |
| `docker logs <nombre>` | Ver los logs de un contenedor |
| `docker logs -f <nombre>` | Seguir los logs en tiempo real |
| `docker exec -it <nombre> sh` | Entrar a la terminal de un contenedor |

## Buenas prácticas aplicadas

- **Infrastructure as Code (IaC):** Grafana se configura automáticamente mediante provisioning (datasource, dashboard y alerta precargados), evitando configuración manual propensa a errores.
- **Principio de menor privilegio:** los volúmenes que cAdvisor monta del sistema host son de solo lectura (`:ro`).
- **Imágenes ligeras:** se usa `nginx:alpine`, una variante minimalista, para reducir el tamaño de la imagen y la superficie de ataque.
- **Red aislada:** todos los servicios comparten una red Docker privada (`monitoreo`), en vez de exponerse innecesariamente entre sí.
- **Separación de responsabilidades:** cada herramienta cumple un rol específico (recolección, almacenamiento, visualización, alertamiento), siguiendo el principio de responsabilidad única.
- **Monitoreo proactivo:** la alerta de CPU permite detectar problemas sin depender de que alguien esté viendo el dashboard en todo momento.

## Datos generales

- **Universidad:** Universidad Cristiana Evangélica Nuevo Milenio (UCENM)
- **Asignatura:** Sistemas Operativos II
- **Docente:** Ricardo Enrique Lagos Mendoza
- **Grupo:** Grupo 3
- **Tema:** Monitoreo y Observabilidad

## Bibliografía

- Documentación oficial de Docker: https://docs.docker.com
- Documentación oficial de Prometheus: https://prometheus.io/docs
- Documentación oficial de Grafana: https://grafana.com/docs
- Documentación oficial de cAdvisor: https://github.com/google/cadvisor
