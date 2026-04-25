# Monitoreo con Prometheus y Grafana usando Docker

Practica de configuracion de un sistema de monitoreo basico con Prometheus, Grafana y Node Exporter usando Docker Compose.

## Tecnologias utilizadas

- Docker y Docker Compose
- Prometheus
- Grafana
- Node Exporter

## Estructura del proyecto

    monitoring-practica/
    ├── img/
    │   ├── image.png
    │   ├── image1.png
    │   └── image2.png
    ├── docker-compose.yml
    ├── prometheus.yml
    └── README.md

## Pasos para ejecutar

### 1. Clonar el repositorio

    git clone <url-del-repo>
    cd monitoring-practica

### 2. Levantar los contenedores

    docker-compose up -d

### 3. Verificar los servicios

| Servicio      | URL                           |
|---------------|-------------------------------|
| Prometheus    | http://localhost:9090         |
| Grafana       | http://localhost:3000         |
| Node Exporter | http://localhost:9100/metrics |

## Configurar Grafana

1. Accede a http://localhost:3000 con usuario admin y contrasena admin
2. Ve a Connections > Data Sources > Add new
3. Selecciona Prometheus y en URL escribe http://prometheus:9090
4. Clic en Save & Test
5. Crea un nuevo Dashboard con la query node_memory_Active_bytes

## Detener los contenedores

    docker-compose down

## Evidencias

### Contenedores corriendo
![Contenedores](img/image1.png)

### Prometheus recolectando metricas
![Prometheus](img/image2.png)

### Dashboard en Grafana
![Grafana](img/image.png)