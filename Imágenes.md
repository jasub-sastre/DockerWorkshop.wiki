# Imágenes

En esta parte se construyeron dos imágenes propias: una mínima (`hello-world`) para entender cómo funciona un Dockerfile, y la imagen de una aplicación web real (`friendlyhello`) con buenas prácticas.

## 1. Mi primer Dockerfile (`hello-world`)

```dockerfile
FROM busybox:1.37
COPY hello /
RUN cat /hello
```

| Directiva | Qué hace |
|-----------|----------|
| `FROM` | Imagen base. Se fija la versión (`1.37`) para que el resultado no cambie con el tiempo. |
| `COPY` | Copia un archivo del *build context* a la imagen. |
| `RUN` | Ejecuta un comando **durante la construcción** de la imagen. |

Con `docker build --no-cache --progress=plain -t helloapp:v1 .` se ve el texto `hello` impreso por el paso `RUN cat /hello`. Se usó `--no-cache` porque, sin él, Docker reutiliza el resultado de una construcción anterior y muestra `CACHED` en lugar de ejecutar el comando de nuevo.
<img width="1237" height="558" alt="image" src="https://github.com/user-attachments/assets/21421625-c1ab-4256-975b-6e0fbe6f03c8" />
<img width="1229" height="351" alt="image" src="https://github.com/user-attachments/assets/18d683e2-93b3-41ef-b10d-9d5292284148" />
> **Nota para Windows PowerShell:** el comando del taller `echo "hello" > hello` guarda el archivo en UTF-16 en PowerShell 5.1. Para evitarlo se creó el archivo con `Set-Content -Encoding ascii`.

## 2. La aplicación web (`friendlyhello`)

Es una aplicación Flask que cuenta visitas en Redis y muestra el *hostname* del contenedor que responde.

### Dockerfile

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --system --no-create-home app
USER app
ENV NAME=World
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --start-interval=2s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)"
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

(El archivo completo, con comentarios, está en `friendlyhello/Dockerfile`.)

### Decisiones y por qué

| Elemento | Decisión | Razón |
|----------|----------|-------|
| `FROM python:3.14-slim` | Versión fija de una imagen oficial | La imagen se construye igual hoy y dentro de un año. `slim` es más pequeña que la imagen completa. |
| `requirements.txt` | Versiones fijas (`Flask==3.1.3`, `redis==8.1.0`, `gunicorn==26.2.0`) | Reproducibilidad: no cambian las dependencias entre construcciones. |
| `COPY requirements.txt` + `RUN pip install` **antes** de `COPY . .` | Orden de capas | Al cambiar solo el código, Docker reutiliza la capa de dependencias (ver la página *Caché de capas*). |
| `.dockerignore` | Excluye `data/`, archivos de Compose, `Dockerfile`, `.git`, `__pycache__/`, `*.pyc` | Evita que datos de Redis y archivos de configuración terminen dentro de la imagen y mantiene el *build context* pequeño. |
| `USER app` | Usuario sin privilegios | Si alguien compromete la aplicación, tiene menos permisos dentro del contenedor. |
| `EXPOSE 8000` | Puerto 8000 | Un usuario sin privilegios no puede abrir puertos menores a 1024. |
| `HEALTHCHECK` | Consulta `/health` | Docker marca el contenedor como `healthy` o `unhealthy`. `/health` no depende de Redis, así que el contenedor se considera sano aunque Redis no exista. |
| `CMD gunicorn` | Servidor de producción | El servidor de desarrollo de Flask no está pensado para producción. |

## 3. Evidencia

### Verificación del Dockerfile
`docker build --check .` terminó sin advertencias:

<img width="1238" height="176" alt="img_2" src="https://github.com/user-attachments/assets/07dacd52-6d81-4d91-b96c-f6b212cbf43a" />


### Imagen construida
`docker images friendlyhello` muestra la imagen `friendlyhello:latest` con 215MB de uso en disco (51.5MB de contenido). Docker Desktop reciente usa el almacén de imágenes *containerd*, que reporta tamaños distintos a los de versiones anteriores.

### Aplicación corriendo
Se publicó el puerto 8000 del contenedor en el 4000 del equipo con `docker run --rm -p 4000:8000 friendlyhello`. Como todavía no hay Redis, la página muestra que el contador está deshabilitado; esto es lo esperado.

<img width="405" height="228" alt="img_3" src="https://github.com/user-attachments/assets/b5d7fea0-4105-4e95-9a90-02fceb6751fd" />

### Estado y usuario del contenedor
`docker ps` muestra el contenedor como `healthy` y `docker exec <ID> id` confirma que la aplicación no corre como `root`:

```text
Up 4 minutes (healthy)
uid=999(app) gid=999(app) groups=999(app)
```

<img width="1236" height="177" alt="img_4" src="https://github.com/user-attachments/assets/ae2d45ae-4cc8-46c3-81c1-1e2745b3846f" />

## 4. Problemas encontrados
- **Codificación en PowerShell:** la redirección `>` guarda en UTF-16 en Windows PowerShell 5.1; se resolvió usando `Set-Content -Encoding ascii` para los archivos del taller.
- **Caché al ver la salida de `RUN`:** para ver el `hello` impreso hubo que agregar `--no-cache`, porque la segunda construcción reutilizaba el paso ya hecho.
