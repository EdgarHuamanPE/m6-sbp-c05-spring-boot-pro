# 🧩 Trabajo Práctico – Arquitectura de Microservicios
## User Service • Product Service • Order Service

Proyecto que implementa una **arquitectura de microservicios completa** usando **Spring Boot, PostgreSQL, Docker, Jenkins y pruebas automatizadas**.

---

# 🎯 Objetivo General

Desarrollar una arquitectura de microservicios que incluya:

- ✅ Pruebas unitarias
- ✅ Pruebas de integración
- ✅ Configuración por perfiles (local / dev)
- ✅ Integración continua (Jenkins)
- ✅ Dockerización
- ✅ Publicación en Docker Hub
- ✅ Orquestación con Docker Compose

---

# 🏗️ Arquitectura

```
                ┌──────────────┐
                │   User DB    │
                └──────┬───────┘
                       │
                ┌──────▼───────┐
                │ User Service │ :8080
                └──────┬───────┘
                       │
        ┌──────────────┼──────────────┐
        │                              │
┌───────▼────────┐              ┌──────▼────────┐
│ Product Service │ :8081        │ Order Service │ :8082
└───────┬────────┘              └──────┬────────┘
        │                              │
┌───────▼────────┐              ┌──────▼────────┐
│ Product DB     │              │ Order DB      │
└────────────────┘              └───────────────┘
```

Cada microservicio tiene su **propia base de datos (Database per Service pattern)**.

---

# ⚙️ Tecnologías

- Java 17
- Spring Boot 3
- Spring Data JPA
- PostgreSQL
- H2 (tests / local)
- Maven
- JUnit 5
- Mockito
- Docker
- Docker Compose
- Jenkins

---

# 📦 Microservicios

| Servicio | Puerto externo | Puerto interno | Base de datos |
|----------|---------------|----------------|--------------|
| user-service | 8080 | 8080 | userdb |
| product-service | 8081 | 8080 | productdb |
| order-service | 8082 | 8080 | orderdb |

👉 **Nota importante:**  
Todos los contenedores corren internamente en **8080**.  
Docker solo cambia el puerto **externo** para acceder desde el host.

---

# 📂 Estructura de proyecto (por servicio)

```
src
 ├── controller
 ├── service
 ├── repository
 ├── entity
 ├── dto
 ├── mapper
 ├── config
 └── test
```

---

# 🧪 Pruebas Automatizadas

Cada microservicio incluye:

## Unitarias
- Services
- Controllers
- Mappers

## Integración
- @SpringBootTest
- @AutoConfigureMockMvc
- Base H2 en memoria

### Ejecutar tests

```bash
mvn test
```

---

# 🔧 Perfiles de configuración

Cada microservicio contiene:

```
application.yml
application-local.yml
application-dev.yml
```

## local
- H2 in-memory

## dev
- PostgreSQL (Docker)

### Activar perfil

```bash
SPRING_PROFILES_ACTIVE=dev
```

o

```bash
-Dspring.profiles.active=dev
```

---

# 🐳 Dockerización

Cada microservicio tiene su propio:

```
Dockerfile
```

Ejemplo:

```dockerfile
FROM eclipse-temurin:17-jre-alpine
RUN apk add --no-cache curl

WORKDIR /app
COPY target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java","-jar","app.jar"]
```

---

# 🐙 Orquestación con Docker Compose

El archivo `docker-compose.yml` levanta:

- 3 microservicios
- 3 bases PostgreSQL
- red interna bridge
- healthchecks
- depends_on

---

# 🚀 Cómo ejecutar el proyecto

## 1. Compilar jars

```bash
mvn clean package -DskipTests
```

## 2. Construir imágenes

```bash
docker compose build
```

## 3. Levantar todo

```bash
docker compose up -d
```

## 4. Ver estado

```bash
docker ps
```

## 5. Ver logs

```bash
docker compose logs -f
```

---

# 🌐 Endpoints de prueba

User
```
http://localhost:8080/actuator/health
```

Product
```
http://localhost:8081/actuator/health
```

Order
```
http://localhost:8082/actuator/health
```

---

# 🐳 Comandos útiles

Entrar a contenedor:

```bash
docker exec -it <container> sh
```

Logs:

```bash
docker logs <container>
```

Detener:

```bash
docker compose down
```

---

# 🔁 Integración Continua (Jenkins)

Cada microservicio incluye su propio:

```
Jenkinsfile
```

Pipeline:

1. Checkout
2. Build
3. Test
4. Package
5. Docker Build
6. Docker Push

---

# ☁️ Publicación Docker Hub

Imágenes publicadas:

```
<usuario>/user-service
<usuario>/product-service
<usuario>/order-service
```

Pull ejemplo:

```bash
docker pull <usuario>/user-service:latest
```

---

# ✅ Entregables

- Código fuente de los 3 microservicios
- Pruebas unitarias
- Pruebas de integración
- application-local.yml
- application-dev.yml
- Jenkinsfile
- Dockerfile
- docker-compose.yml
- README.md
- Imágenes en Docker Hub

---

# 👨‍💻 Autor

Edgar Huamán  
Arquitectura de Microservicios – Proyecto Académico
