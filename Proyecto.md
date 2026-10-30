# Proyecto

En esta parte se contenerizó una aplicación **Java / Spring Boot** con un Dockerfile *multi-stage* y se levantó junto con su base de datos usando Docker Compose.

> **Aclaración sobre el proyecto:** el equipo tiene un solo integrante y todavía no cuenta con el proyecto del curso, así que se usó un **proyecto de ejemplo** generado en start.spring.io (Maven, Java 21, Spring Boot 4.1.2, con Spring Web, Actuator, Spring Data JPA y PostgreSQL Driver). Está en la carpeta `proyecto/` del repositorio. El Dockerfile y el Compose están pensados para copiarse tal cual a la raíz del proyecto real.

## Dockerfile multi-stage

```dockerfile
# syntax=docker/dockerfile:1

# Etapa 1: compilar el .jar con Maven (las pruebas ya corrieron en el pipeline de CI)
FROM maven:3.9.16-eclipse-temurin-21-noble AS build
WORKDIR /src
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q dependency:go-offline
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q package -DskipTests \
 && cp target/*.jar /app.jar

# Etapa 2: imagen final solo con el JRE y el .jar
FROM eclipse-temurin:21.0.12.1_1-jre-noble
RUN groupadd --system app && useradd --system --gid app --no-create-home app
WORKDIR /app
COPY --from=build --chown=app:app /app.jar app.jar
USER app
EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=60s --retries=5 \
  CMD curl -fsS http://localhost:8080/actuator/health/readiness || exit 1

ENTRYPOINT ["java", "-XX:MaxRAMPerc entage=75", "-jar", "/app/app.jar"]
```

(El archivo completo, con comentarios, está en `proyecto/Dockerfile`.)

| Elemento | Decisión | Razón |
|----------|----------|-------|
| Dos etapas (`AS build` y la imagen final) | La primera tiene JDK y Maven; la final solo el JRE y el `.jar` | Maven, el código fuente y las dependencias de compilación no llegan a la imagen que se ejecuta: es más pequeña y tiene menos superficie de ataque. |
| `COPY pom.xml` antes de `COPY src` | Las dependencias se descargan en su propia capa | Mientras el `pom.xml` no cambie, esa capa se reutiliza al modificar el código (el mismo principio de la página *Caché de capas*). |
| `--mount=type=cache,target=/root/.m2` | Caché de BuildKit para Maven | Los paquetes descargados se conservan entre construcciones. |
| Imágenes con versión completa | `maven:3.9.16-eclipse-temurin-21-noble` y `eclipse-temurin:21.0.12.1_1-jre-noble` | Una etiqueta como `21-jre` cambia con cada parche; con la versión completa la imagen se construye igual siempre. |
| `groupadd`/`useradd` + `USER app` | Usuario sin privilegios | Si la aplicación se compromete, el atacante no es `root` dentro del contenedor. |
| `HEALTHCHECK` sobre `/actuator/health/readiness` | Indica si la aplicación está lista para recibir peticiones | No incluye la base de datos: si esta falla, Docker no reinicia la aplicación sin necesidad. Las imágenes `-noble` traen `curl`. |
| `-XX:MaxRAMPercentage=75` | La JVM respeta el límite de memoria del contenedor | Sin esta opción calcula su memoria como si fuera un servidor completo. |
| `-DskipTests` | Las pruebas no se repiten en la construcción de la imagen | Las pruebas corren en el pipeline de CI; además, la prueba de arranque generada necesita una base de datos. |

### `.dockerignore`

```text
target/
.git/
.github/
.idea/
.vscode/
*.md
.env
.env.*
docker-compose*.yml
```

Evita que `target/`, el historial de Git y, sobre todo, el archivo `.env` con las claves terminen en el *build context* y en la imagen.

### Construcción

`docker build --check .` terminó sin advertencias. La construcción tardó unos minutos la primera vez: el paso `mvn dependency:go-offline` demoró **88.1 s** y `mvn package`, **11.9 s**. La caché de Maven y la capa propia del `pom.xml` hacen que las siguientes construcciones no repitan la descarga.


<img width="1243" height="335" alt="P1" src="https://github.com/user-attachments/assets/7829b0eb-f725-47a1-a9a2-1a9274a21e06" />


<img width="1235" height="160" alt="P2-a" src="https://github.com/user-attachments/assets/23505694-d68a-4188-8fb9-ccdfae2f88be" />
<img width="836" height="313" alt="P2-b" src="https://github.com/user-attachments/assets/bd5702a7-1ad9-4ff8-b48e-e94df607dc7c" />

### Ejecución sin base de datos

Al ejecutar `docker run --rm -p 8080:8080 proyecto:dev` la aplicación **no arranca**: no tiene configurada ninguna base de datos y Spring falla al crear el `dataSource`. Es el comportamiento esperado: la aplicación necesita sus servicios, que se levantan con Compose.


<img width="1248" height="544" alt="P3" src="https://github.com/user-attachments/assets/1502dfa3-3d67-4fd8-84dd-4c3e79b68dda" />

## Docker Compose

```yaml
name: proyecto

services:
  app:
    build: .
    image: proyecto:dev
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/${POSTGRES_DB:-proyecto}
      SPRING_DATASOURCE_USERNAME: ${POSTGRES_USER:?Defina POSTGRES_USER (ver .env.example)}
      SPRING_DATASOURCE_PASSWORD: ${POSTGRES_PASSWORD:?Defina POSTGRES_PASSWORD (ver .env.example)}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:18.6-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-proyecto}
      POSTGRES_USER: ${POSTGRES_USER:?Defina POSTGRES_USER (ver .env.example)}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Defina POSTGRES_PASSWORD (ver .env.example)}
    volumes:
      - datos-db:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

volumes:
  datos-db:
```

| Elemento | Qué hace |
|----------|----------|
| `SPRING_DATASOURCE_*` | Spring Boot convierte estas variables en `spring.datasource.*`, así que no se cambió `application.properties` para la base de datos. |
| `db:5432` | Dentro de la red de Compose cada servicio se encuentra por su nombre; `localhost` sería el propio contenedor de la aplicación. |
| `depends_on` con `service_healthy` | La aplicación arranca cuando PostgreSQL responde a `pg_isready`, no solo cuando existe su contenedor. |
| `${POSTGRES_USER:?mensaje}` | Variable obligatoria: si falta, Compose se detiene con un mensaje en lugar de arrancar con un valor vacío. |
| `postgres:18.6-alpine` | Versión fija. |
| `$${POSTGRES_USER}` | El `$$` evita que Compose reemplace la variable; la expande el contenedor de PostgreSQL. |

### Variables de entorno

Las claves no están en el código ni en la imagen. El repositorio incluye `.env.example` con valores de ejemplo:

```text
POSTGRES_DB=proyecto
POSTGRES_USER=proyecto
POSTGRES_PASSWORD=cambie-esta-clave
```

Quien clone el repositorio ejecuta `Copy-Item .env.example .env` (o `cp .env.example .env`), cambia los valores y levanta todo con `docker compose up -d --build`. El `.env` real está excluido con `.gitignore`.

## Evidencia: la aplicación funcionando

`docker compose up -d --build` levanta la base de datos y, cuando está `healthy`, la aplicación.


<img width="1240" height="83" alt="P4" src="https://github.com/user-attachments/assets/d1abc922-f7f5-416f-bf24-33af922aa4ad" />

El endpoint de salud responde `UP`:


<img width="1163" height="119" alt="P5" src="https://github.com/user-attachments/assets/1953a3f5-cd0a-445a-babf-6dfb07b079a1" />

La aplicación **no corre como root**:

```text
uid=999(app) gid=999(app) groups=999(app)
```


<img width="889" height="48" alt="P6" src="https://github.com/user-attachments/assets/8e3b720d-c6e6-4b02-9831-23bad54b4d9b" />

### Persistencia de los datos

Se creó una tabla `prueba` con una fila directamente en PostgreSQL:


<img width="1243" height="116" alt="P7" src="https://github.com/user-attachments/assets/6e221f53-d37c-4f3d-855b-4cac958fe950" />


Después de `docker compose down` y `docker compose up -d`, la fila **sigue ahí**: los datos viven en el volumen `datos-db`, no en el contenedor, que se eliminó.


<img width="1246" height="407" alt="P8" src="https://github.com/user-attachments/assets/b25dd422-58c1-45bd-af84-726e035bfa11" />

Con `docker compose down -v` se elimina también el volumen; al volver a levantar, la base de datos está vacía y la consulta falla con `relation "prueba" does not exist`.


<img width="1244" height="485" alt="P9" src="https://github.com/user-attachments/assets/75ecd540-2344-4579-b4ff-9740f9364351" />

## Problemas y adaptaciones

- **`/actuator/health/readiness` fuera de Kubernetes:** Spring Boot solo activa los *probes* de *liveness* y *readiness* automáticamente cuando detecta Kubernetes. En Docker hay que activarlos, así que se agregó `management.endpoint.health.probes.enabled=true` en `application.properties`. Sin esto, el *healthcheck* del Dockerfile recibiría un 404 y el contenedor quedaría `unhealthy`.
- **Error de arranque sin base de datos:** al ejecutar solo la imagen, el error no es una conexión rechazada a `localhost:5432`, sino que Spring ni siquiera tiene una URL de base de datos configurada. En Compose llega por las variables `SPRING_DATASOURCE_*`.
- **Pruebas:** la prueba de arranque generada por Spring necesita una base de datos, por eso la construcción de la imagen usa `-DskipTests` y las pruebas se dejan para el pipeline de CI.