# CI y Seguridad
 
Esta página documenta el pipeline de integración continua de Minecraft 2 y el análisis de vulnerabilidades de su imagen. El código está en https://github.com/jasub-sastre/mc2Docker.
 
## Pipeline de CI (GitHub Actions)
 
El repositorio no tenía pipeline: las pruebas existían pero nadie las ejecutaba de forma automática. El archivo `.github/workflows/ci.yml` tiene dos jobs:
 
- `test`: instala Temurin 17 y ejecuta `mvn -B -ntp test`.
- `docker`: tiene `needs: test`, así que la imagen **solo se construye si las pruebas pasan**. Construye la imagen con Buildx (sin publicarla) y hace una prueba de humo: envía `0` al menú de consola y comprueba que imprima "Hasta luego".
```yaml
name: CI
 
on:
  push:
    branches: [main, docker]
  pull_request:
    branches: [main]
 
permissions:
  contents: read
 
jobs:
  test:
    runs-on: ubuntu-24.04
    defaults:
      run:
        working-directory: Minecraft2
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"
          cache: maven
          cache-dependency-path: Minecraft2/pom.xml
      - name: Unit tests
        run: mvn -B -ntp test
 
  docker:
    needs: test
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - name: Build image
        uses: docker/build-push-action@v6
        with:
          context: ./Minecraft2
          push: false
          load: true
          tags: minecraft2:ci
          cache-from: type=gha
          cache-to: type=gha,mode=max
      - name: Smoke test (console menu starts and exits)
        run: printf '0\n' | docker run --rm -i minecraft2:ci | grep -q "Hasta luego"
```
 
Notas:
 
- **Secretos:** el workflow no usa ninguno y tiene el permiso mínimo (`contents: read`). La imagen no se publica desde CI; publicarla en GHCR requeriría `packages: write` y el inicio de sesión con `GITHUB_TOKEN`.
- **Mayúsculas:** Git registra la carpeta como `Minecraft2` y los *runners* de Linux distinguen mayúsculas, por eso el workflow usa `Minecraft2`.
- **Alcance de las pruebas:** Surefire solo ejecuta las clases `*Test`. El proyecto no tiene el plugin Failsafe, así que las clases `*IT` (por ejemplo `GameFlowSmokeIT`) no se ejecutan en Maven ni en el pipeline.
Resultado: ambos jobs terminaron en verde (https://github.com/jasub-sastre/mc2Docker/actions/runs/41166556523).
 
<img width="1338" height="560" alt="pp11" src="https://github.com/user-attachments/assets/1529db8b-8e70-4594-b982-4d4067ecd31e" />
<img width="1229" height="675" alt="pp12" src="https://github.com/user-attachments/assets/a718a47b-1489-4a96-adf6-3cc91750b040" />

## Análisis con Trivy
 
Se usó la versión fija `aquasec/trivy:0.76.0` (ya existe la 0.76.1; se mantuvo la fija para que el resultado sea reproducible). Filtro de severidad: `HIGH,CRITICAL`. Fecha de los análisis: 2026-10-31.
 
### 1. Imagen `minecraft2:dev`
 
```
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache aquasec/trivy:0.76.0 image --scanners vuln --severity HIGH,CRITICAL minecraft2:dev
```
 
| Objetivo | Tipo | Vulnerabilidades |
|---|---|---|
| minecraft2:dev (ubuntu 24.04) | ubuntu | 0 |
| app/app.jar | jar | 0 |
 
 
<img width="336" height="198" alt="pp13" src="https://github.com/user-attachments/assets/b791a26c-0229-41e1-8906-f1a37d048cf5" />

El resultado del sistema operativo es válido (136 paquetes revisados). El del `.jar` **no es concluyente**: al generar el SBOM de la imagen, Trivy solo listó tres componentes Maven (el propio proyecto, `jlayer` y `jorbis`) y ninguna de las librerías grandes (libGDX y LWJGL). Una explicación probable es que el `.jar` empaquetado con *shade* pierde los metadatos de Maven de esas librerías; no se verificó la causa.
 
### 2. Dependencias declaradas en el `pom.xml`
 
Para cubrir lo que el `.jar` ocultaba se analizó el `pom.xml` directamente:
 
```
docker run --rm -v "${PWD}:/src" -v trivy-cache:/root/.cache aquasec/trivy:0.76.0 fs --scanners vuln --severity HIGH,CRITICAL /src/pom.xml
```
 
| Objetivo | Tipo | Vulnerabilidades |
|---|---|---|
| pom.xml | pom | 0 |
 
 
<img width="938" height="254" alt="pp14" src="https://github.com/user-attachments/assets/18fbfe3c-dd3e-480e-b8de-8545a7e4669b" />

### 3. SBOM (CycloneDX)
 
El SBOM generado desde el `pom.xml` tiene 14 componentes, entre ellos `gdx`, `gdx-backend-lwjgl3`, `gdx-platform` (1.12.1) y los módulos `lwjgl`, `lwjgl-glfw`, `lwjgl-jemalloc`, `lwjgl-openal`, `lwjgl-opengl` y `lwjgl-stb` (3.3.3). Eso confirma que el análisis del paso 2 sí revisó las librerías de ejecución. Las dependencias de pruebas (JUnit) no aparecen porque Trivy omite el alcance `test`, y tampoco viajan en el `.jar`. El archivo está en `Minecraft2/docs/security/sbom-minecraft2.cdx.json`.
 
 
<img width="177" height="263" alt="pp15" src="https://github.com/user-attachments/assets/3a636229-7fe8-4dfe-a78a-e26a451d3883" />

### Conclusión y límites
 
Con las dos herramientas combinadas no se encontraron vulnerabilidades HIGH ni CRITICAL, ni en las capas de Ubuntu 24.04 ni en las dependencias de ejecución declaradas. Como no hubo hallazgos, no hubo que actualizar nada y no se hizo un segundo análisis. Límites: el resultado vale para la fecha del análisis, no se revisaron las severidades MEDIUM y LOW, y las bases de datos de vulnerabilidades cambian a diario.
 
### Firma de imágenes (conceptual)
 
Firmar una imagen permite comprobar quién la publicó y que nadie la modificó después. Con herramientas como `cosign` se firma el resumen (*digest*) de la imagen al publicarla, y quien la descarga verifica la firma antes de ejecutarla. No se implementó en este taller; se trata en el taller de DevSecOps.