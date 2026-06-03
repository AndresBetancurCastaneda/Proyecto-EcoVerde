# Proyecto EcoVerde Antioquia

## Descripción

Este proyecto fue desarrollado para el componente DevOps y Contenedores del programa ADSO SENA.

La solución consiste en la implementación de una página web institucional para la empresa EcoVerde Antioquia S.A.S., utilizando Docker para la contenerización de la aplicación y Docker Compose para la administración de servicios.

---

## Objetivo

Implementar un entorno Dockerizado que permita desplegar una página web institucional de forma organizada, reproducible y fácil de administrar, aplicando conceptos de DevOps, Git, Docker, Dockerfile, redes, volúmenes y Docker Compose.

---

## Estructura del proyecto

proyecto-ecoverde/

├── app/

│ └── index.html

├── evidencias/

├── Dockerfile

├── compose.yml

└── README.md

---

## Tecnologías utilizadas

* HTML5
* Docker
* Docker Compose
* Git
* GitHub
* Nginx

---

## Servicios implementados

### ecoverde-web

Servicio principal encargado de publicar la página web institucional mediante Nginx.

### servicio-respaldo

Servicio adicional conectado a la misma red Docker para demostrar la administración de múltiples servicios mediante Docker Compose.

---

## Dockerfile

El Dockerfile utiliza la imagen oficial de Nginx como base y copia los archivos de la aplicación web al directorio utilizado por el servidor web.

---

## Volumen Docker

Se implementó el volumen:

ecoverde-datos

Su finalidad es aplicar el concepto de persistencia de datos dentro de Docker.

---

## Red Docker

Se implementó la red personalizada:

ecoverde-network

Esta red permite la comunicación entre los servicios definidos en Docker Compose.

---

## Comandos utilizados

### Construir imagen

docker build -t ecoverde-app .

### Ejecutar contenedor manual

docker run -d -p 8080:80 --name ecoverde-contenedor ecoverde-app

### Levantar servicios con Docker Compose

docker compose up -d

### Detener servicios

docker compose down

### Ver contenedores

docker ps

### Ver imágenes

docker images

### Ver volúmenes

docker volume ls

### Ver redes

docker network ls

---

## Aplicación del enfoque DevOps

* Uso de control de versiones con Git y GitHub.
* Automatización del despliegue mediante Docker Compose.
* Estandarización del entorno de ejecución.
* Mayor facilidad para reproducir el proyecto en diferentes equipos.

---

## Reducción de deuda técnica

* Configuración centralizada.
* Menor dependencia de configuraciones manuales.
* Entorno reproducible.
* Mejor organización del proyecto.
* Mayor facilidad de mantenimiento.

---

## Autor

Andrés Betancur Castañeda
Samuel Rendon Loaiza
Programa ADSO – SENA
