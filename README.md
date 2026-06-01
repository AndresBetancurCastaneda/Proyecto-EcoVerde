# Proyecto EcoVerde Antioquia

## Descripción

Proyecto realizado para el componente DevOps y Contenedores ADSO SENA.

Consiste en una página institucional dockerizada usando Docker, Dockerfile y Docker Compose.

---

## Tecnologías usadas

- HTML
- Docker
- Docker Compose
- Git
- Nginx

---

## Servicios

- Página institucional
- Servicio de respaldo

---

## Comandos usados

### Construir imagen

docker build -t ecoverde-app .

### Ejecutar contenedor

docker run -d -p 8080:80 --name ecoverde-contenedor ecoverde-app

### Levantar compose

docker compose up -d

### Ver contenedores

docker ps

### Ver imágenes

docker images

### Ver volúmenes

docker volume ls

### Ver redes

docker network ls

---

## Enfoque DevOps

Se automatizó el despliegue mediante Docker Compose y se organizó el proyecto usando control de versiones Git.

---

## Cómo reduce deuda técnica

- Configuración estandarizada
- Menos errores manuales
- Entorno reproducible