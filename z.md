# Proyecto: Minecraft 2 en un contenedor
 
> Aclaración: Minecraft 2 es el proyecto del curso, desarrollado por un equipo de tres estudiantes. Este taller lo realizo yo solo. El código con el Dockerfile, el Compose y el pipeline está en https://github.com/jasub-sastre/mc2Docker (público). La página [Proyecto](Proyecto) conserva una prueba anterior con un proyecto de ejemplo de Spring Boot y PostgreSQL.
 
## Qué es el proyecto y qué se puede contenerizar
 
Minecraft 2 es una réplica simplificada de Minecraft pensada para practicar arquitectura de software. Sus características técnicas, según el `pom.xml` y el código:
 
- Java 17 y Maven; el plugin *shade* empaqueta un único `.jar` ejecutable (`minecraft2-0.1.0-SNAPSHOT.jar`).
- libGDX con LWJGL3: abre una **ventana OpenGL**. No usa Spring Boot, no tiene servidor web ni base de datos; los mundos se guardan como archivos JSON en la carpeta `worlds/`.
- Tiene un **modo consola** (`-Dmc2.console=true`): un menú para crear, listar, cargar, guardar y eliminar mundos.
Un contenedor no tiene pantalla ni GPU, así que la imagen ejecuta el **modo consola**. La opción 6 del menú ("Jugar") abre la ventana gráfica y no puede funcionar dentro del contenedor (ver más abajo).
 
## Dockerfile multi-stage
 
> 📋 Confirmar antes de publicar: la línea `HEALTHCHECK` solo debe aparecer si el comando `Select-String -Pattern 'USER|HEALTHCHECK'` sobre el Dockerfile la mostró y la captura M16 muestra `healthy`. Si no, quitar la línea y el apartado "Healthcheck en la imagen".
 
```dockerfile
# syntax=docker/dockerfile:1
 
# Etapa 1: compilar el .jar con Maven (las pruebas se ejecutan aparte, en CI)
FROM maven:3.9.16-eclipse-temurin-17-noble AS build
WORKDIR /src
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q dependency:go-offline
# El código y los recursos (texturas en src/main/resources) están bajo src/
COPY src ./src
# El plugin shade deja dos .jar en target/; se copia el ejecutable por su nombre exacto
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q package -DskipTests \
 && cp target/minecraft2-0.1.0-SNAPSHOT.jar /app.jar
 
# Etapa 2: imagen final solo con el JRE y el .jar
FROM eclipse-temurin:17.0.20.1_1-jre-noble
# Usuario sin privilegios y carpeta de mundos con sus permisos (se monta como volumen)
RUN groupadd --system app && useradd --system --gid app --no-create-home app \
 && mkdir /data && chown app:app /data
WORKDIR /app
COPY --from=build --chown=app:app /app.jar app.jar
USER app
 
# No hay endpoint HTTP en modo consola: se comprueba que /data sea escribible
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 CMD test -w /data || exit 1
 
# Modo consola (no hay pantalla ni GPU en un contenedor) y mundos en /data/worlds
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-Dfile.encoding=UTF-8", "-Dmc2.console=true", "-Dmc2.worlds.dir=/data/worlds", "-jar", "/app/app.jar"]
```
 
Decisiones:
 
- **Versiones fijas:** la imagen de compilación (`maven:3.9.16-eclipse-temurin-17-noble`) y la de ejecución (`eclipse-temurin:17.0.20.1_1-jre-noble`) tienen etiqueta exacta; el `pom.xml` fija las dependencias (libGDX 1.12.1, LWJGL 3.3.3).
- **Orden de capas:** primero `pom.xml` y las dependencias, después el código.
- **Multi-stage:** Maven y el JDK se quedan en la etapa `build`; la imagen final solo tiene el JRE y el `.jar`.
- **Nombre exacto del `.jar`:** el plugin *shade* deja dos archivos en `target/`, así que `cp target/*.jar` fallaría.
- **Mundos en `/data/worlds`:** el programa acepta `-Dmc2.worlds.dir`; la carpeta `/data` pertenece al usuario `app` para poder montarla como volumen.
`.dockerignore` (15 líneas): `target/`, `worlds/`, `graphics.properties`, `.git/`, `.github/`, `.idea/`, `.vscode/`, `docs/`, `test/`, `*.md`, `jugar.sh`, `.env`, `.env.*`, `docker-compose*.yml`, `docker-compose*.yaml`.
 
## Construcción
 
`docker build --check .` termina sin advertencias. La primera construcción tardó 159.3 s (`dependency:go-offline` 88.9 s, `package` 22.6 s); la reconstrucción con Compose, con caché, 35.8 s.
 

<img width="1275" height="245" alt="pp1" src="https://github.com/user-attachments/assets/41df0b7c-dcd7-4a9c-837f-c7b7fc2799f5" />
<img width="1281" height="573" alt="pp2a" src="https://github.com/user-attachments/assets/ee681ad3-e954-4eb8-9314-676a329388ed" />
<img width="1274" height="201" alt="pp2b" src="https://github.com/user-attachments/assets/bb7c0b34-311d-4de8-9667-226a5bd5dbaf" />


## Usuario sin privilegios
 
`docker run --rm --entrypoint id minecraft2:dev` muestra `uid=999(app) gid=999(app)`.
 

<img width="691" height="46" alt="pp3" src="https://github.com/user-attachments/assets/3201e484-5d3e-4174-b579-f79c97298170" />

## Docker Compose
 
No hay base de datos ni otros servicios, así que Compose tiene un solo servicio y un volumen con nombre. `stdin_open` y `tty` mantienen vivo el menú de consola (sin ellos, el menú termina al leer fin de entrada). No hay `restart` a propósito: elegir `0` en el menú debe detener el contenedor.
 
```yaml
name: minecraft2
 
services:
  game:
    build: .
    image: minecraft2:dev
    stdin_open: true
    tty: true
    volumes:
      - mundos:/data
    healthcheck:
      test: ["CMD-SHELL", "test -w /data"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s
 
volumes:
  mundos:
```
 
El *healthcheck* es modesto a propósito: un juego de consola no tiene un endpoint de salud, así que solo comprueba que la carpeta de mundos sea escribible por el usuario `app`. Si el volumen tuviera permisos incorrectos, guardar fallaría y el contenedor dejaría de aparecer como `healthy`.
 
`docker compose up -d --build` y `docker compose ps` muestran el contenedor `healthy`.
 

<img width="655" height="49" alt="pp7" src="https://github.com/user-attachments/assets/fe8ce3f0-07ef-4567-aee8-d3f61f82cb3d" />

## Persistencia de los mundos
 
1. Con `docker compose attach game` se abre el menú, se crea el mundo `compose`, se guarda (opción 4) y se lista (opción 2). Se sale con Ctrl+P, Ctrl+Q para no detener el contenedor.
2. Tras `docker compose down` y `docker compose up -d`, el mundo sigue en la lista: vive en el volumen, no en el contenedor.
3. Tras `docker compose down -v` (que borra el volumen), el menú responde "No hay mundos guardados".

<img width="374" height="342" alt="pp4" src="https://github.com/user-attachments/assets/d7cfe378-f424-4773-89f8-1bf2fce0eda3" />
<img width="510" height="421" alt="pp5" src="https://github.com/user-attachments/assets/0b380277-91fd-416c-9e32-16d0bc44a31d" />
<img width="378" height="348" alt="pp8" src="https://github.com/user-attachments/assets/67b21b09-40c0-4d89-8e64-1c7533c333b2" />
<img width="402" height="527" alt="pp9" src="https://github.com/user-attachments/assets/680eb15d-c064-4ebf-be7c-2c7bc2f11627" />
<img width="392" height="553" alt="pp10" src="https://github.com/user-attachments/assets/68d0b3c1-37c9-4899-beaf-acc585f8161a" />

## Limitación: la opción "Jugar"
 
Al elegir la opción 6 dentro del contenedor, LWJGL informa `GLFW_PLATFORM_UNAVAILABLE` (no hay plataforma gráfica). El juego captura el error ("El juego se cerró por un error: Unable to initialize GLFW") y vuelve al menú; el mundo sigue en memoria. Por eso la evidencia de "aplicación funcionando" es el modo consola con persistencia, y no la ventana gráfica.
 

<img width="562" height="577" alt="pp6" src="https://github.com/user-attachments/assets/cb592ecb-2bb8-438e-9ccc-92f4b1ca3ec5" />

## Healthcheck en la imagen
 
El mismo comando está en el Dockerfile, para que un `docker run` simple también reporte la salud. Con `docker run -d -it --name hc minecraft2:dev`, después de unos segundos `docker ps` muestra `(healthy)`.
 

<img width="586" height="53" alt="pp16" src="https://github.com/user-attachments/assets/5d456262-a28e-48cf-8718-015e6bccb9e0" />

## Checklist del Proyecto 3
 
| Elemento | Estado |
|---|---|
| Dockerfile multi-stage, base de versión fija, usuario sin privilegios | Hecho |
| `.dockerignore` | Hecho |
| `docker-compose.yml` que deja el sistema funcionando | Hecho (sin dependencias externas) |
| Configuración por variables de entorno | El proyecto no usa contraseñas, tokens ni cadenas de conexión; no hay secretos en el código ni en la imagen |
| Healthcheck usado por Compose y por el despliegue | Hecho (comprueba que `/data` sea escribible) |
| Imagen construida en el pipeline de CI | Hecho; ver [CI y Seguridad](CI-y-Seguridad) |
 