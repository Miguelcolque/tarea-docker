# Tarea Docker - Redes, Volúmenes y Orquestación

## Datos del estudiante
- **Nombre**: Miguel Angel Colque Calizaya
- **Curso**: Tecnología Web 1

## Estructura del proyecto
tarea-docker/
├── postgres/
│   └── Dockerfile
├── nginx/
│   ├── Dockerfile
│   └── html/
│       └── index.html
├── compose-dockerfile/
│   └── docker-compose.yml
├── compose-directo/
│   └── docker-compose.yml
└── README.md

## Docker Hub
- **Usuario Docker Hub**: miguel123456
- **Imágenes publicadas**:
  - `miguel123456/postgres-tarea:latest`
  - `miguel123456/nginx-tarea:latest`

## Comando necesario para ejecutar el proyecto

Preparación inicial:
docker network create redtarea
docker volume create vol-pgdata
docker volume create vol-nginxhtml

Para usar con Dockerfile:
cd compose-dockerfile
docker compose up -d
Acceso: http://localhost:8080

Para usar imágenes oficiales (sin Dockerfile):
cd compose-directo
docker compose up -d
Acceso: http://localhost:8081
