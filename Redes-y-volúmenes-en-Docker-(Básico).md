## 4. Redes y Volúmenes en Docker (Básico)
*Contribución continuación del manual práctico*

### 4.1 Redes en Docker - Conceptos Esenciales

#### 🔗 4.1.1 Redes por defecto de Docker

```bash
# Ver las redes disponibles
docker network ls

# Salida típica:
# NETWORK ID     NAME      DRIVER    SCOPE
# abc123def456   bridge    bridge    local  <- Red por defecto
# 789ghi012jkl   host      host      local
# 345mno678pqr   none      null      local
```

### ¿Para qué sirven?

> * Bridge: Red por defecto para contenedores aislados

> * Host: El contenedor usa la red de tu computadora directamente

> * None: Sin conexión de red (totalmente aislado)
___________________________________________________________________________________________________________________________________________________

#### 🌐 4.1.2 Conectar contenedores a una red

```bash
# Crear una red simple
docker network create mi-red

# Ejecutar contenedores en la misma red
docker run -d --name web --network mi-red nginx
docker run -d --name app --network mi-red mi-aplicacion
```

Ejemplo práctico: Si quieres que tu aplicación web se comunique con tu base de datos, ambos deben estar en la misma red.

___________________________________________________________________________________________________________________________________________________

### 4.2 Volúmenes Básicos
#### 💾 4.2.1 Crear y usar volúmenes

```bash
# Crear un volumen
docker volume create mi-volumen

# Usar el volumen en un contenedor
docker run -d --name mi-contenedor -v mi-volumen:/app/data nginx

# Ver información del volumen
docker volume inspect mi-volumen
```

### ¿Por qué usar volúmenes?

> * Los datos persisten aunque borres el contenedor

> * Puedes compartir datos entre contenedores

> * Backup más fácil de la información

___________________________________________________________________________________________________________________________________________________

#### 💾 4.2.2 Volumen práctico para datos

```bash
# Ejemplo: Base de datos con volumen persistente
docker run -d --name mysql-db \
  -v datos-mysql:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=123456 \
  mysql:8.0
```

Explicación: Así, aunque borres el contenedor de MySQL, tus datos se mantienen seguros en el volumen "datos-mysql".

___________________________________________________________________________________________________________________________________________________

## 5. Docker Compose Básico
Gestión simplificada de múltiples contenedores

### 5.1 Introducción a Docker Compose

### ¿Qué es Docker Compose?
Es como un "manual de instrucciones" que le dice a Docker cómo trabajar con múltiples contenedores a la vez. En lugar de ejecutar cada contenedor por separado, defines todo en un archivo.

#### 📄 5.1.1 Archivo docker-compose.yml básico

```bash
version: '3.8'

services:
  web:
    image: nginx:latest
    ports:
      - "80:80"
    
  database:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: 123456
      MYSQL_DATABASE: mi_db
```

### Partes importantes:

> * services: Define cada contenedor de tu aplicación

> * image: Qué imagen de Docker usar

> * ports: Conecta puertos de tu PC con el contenedor

> * environment: Variables como contraseñas y configuraciones

___________________________________________________________________________________________________________________________________________________

## 📄 5.2 Comandos Esenciales de Docker Compose

```bash
# Iniciar todos los servicios
docker-compose up -d

# Ver estado de los servicios
docker-compose ps

# Ver logs (lo que está pasando)
docker-compose logs

# Detener servicios
docker-compose down

# Recargar después de cambios
docker-compose restart
```
___________________________________________________________________________________________________________________________________________________

## 5.3 Ejemplo Práctico Simple
### 🚀 5.3.1 Aplicación web + base de datos

```bash
version: '3.8'

services:
  frontend:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html

  backend:
    image: node:16-alpine
    ports:
      - "3000:3000"
    volumes:
      - ./app:/app
    working_dir: /app

  database:
    image: postgres:13
    environment:
      POSTGRES_PASSWORD: 123456
      POSTGRES_DB: mi_app
    volumes:
      - db_data:/var/lib/postgresql/data

volumes:
  db_data:
```

### Para usar este ejemplo:

> 1. Crea un archivo docker-compose.yml con este contenido

> 2. Ejecuta: docker-compose up -d

> 3. Listo! Tendrás 3 contenedores trabajando juntos

___________________________________________________________________________________________________________________________________________________

## 6. Buenas Prácticas Esenciales
Consejos prácticos para el día a día con Docker

### 6.1 Buenas Prácticas Básicas
### 🛡️ 6.1.1 Seguridad mínima

```bash
# Ejemplo de Dockerfile con buenas prácticas
FROM node:16-alpine

# Crear usuario no-root (más seguro)
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001

WORKDIR /app
COPY --chown=nextjs:nodejs . .

# Usar usuario no-root
USER nextjs

EXPOSE 3000
CMD ["node", "server.js"]
```

### ¿Por qué? Si alguien accede a tu contenedor, no tendrá permisos de administrador.

___________________________________________________________________________________________________________________________________________________

### ⚡ 6.1.2 Optimización de imágenes

```bash
# Usar imágenes pequeñas
FROM alpine:latest  # En lugar de ubuntu (más pesada)

# Limpiar cache en la misma línea
RUN apt-get update && apt-get install -y \
    package-name \
    && rm -rf /var/lib/apt/lists/*
```

Resultado: Imágenes más pequeñas = menos espacio y más velocidad.

___________________________________________________________________________________________________________________________________________________

## 6.2 Comandos de Mantenimiento Básicos

```bash
# Limpiar contenedores detenidos
docker container prune

# Limpiar imágenes no usadas  
docker image prune

# Limpiar todo (cuidado - borra todo lo no usado)
docker system prune

# Ver uso de recursos en tiempo real
docker stats

# Ver espacio en disco usado por Docker
docker system df
```
___________________________________________________________________________________________________________________________________________________
## 6.3 Flujo de Trabajo Básico
### 🔄 6.3.1 Desarrollo local

```bash
# 1. Construir imagen
docker build -t mi-app .

# 2. Ejecutar con compose
docker-compose up -d

# 3. Ver logs en tiempo real
docker-compose logs -f

# 4. Detener todo
docker-compose down
```
___________________________________________________________________________________________________________________________________________________

### 🛠️ 6.3.2 Comandos útiles diarios

```bash
# Conectar a contenedor en ejecución (como entrar a la consola)
docker exec -it nombre-contenedor bash

# Copiar archivos desde/hacia contenedor
docker cp mi-archivo.txt contenedor:/ruta/

# Ver variables de entorno del contenedor
docker exec contenedor env

# Reiniciar contenedor específico
docker restart nombre-contenedor
```

## 6.4 Solución de Problemas Básicos

```bash
# Si un contenedor no inicia - ver qué error tiene
docker logs nombre-contenedor

# Ver procesos dentro del contenedor
docker top nombre-contenedor

# Inspeccionar configuración completa
docker inspect nombre-contenedor

# Ver uso de recursos de un contenedor específico
docker stats nombre-contenedor
```