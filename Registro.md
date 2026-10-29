# Registro

En esta parte se publicaron imágenes en **Docker Hub** y se usaron desde Docker Compose en lugar de construirlas localmente.

## Imágenes publicadas

| Imagen | Etiquetas | Enlace |
|--------|-----------|--------|
| `jasubsastre/friendlyhello` | `0.1.0`, `latest` | https://hub.docker.com/r/jasubsastre/friendlyhello |
| `jasubsastre/friendlyhello-b` | `0.1.0`, `latest` | https://hub.docker.com/r/jasubsastre/friendlyhello-b |

## 1. Publicar `friendlyhello`

Se creó el repositorio público `friendlyhello` en Docker Hub, se inició sesión con `docker login` usando un *Personal Access Token* con permisos de lectura y escritura (nunca la contraseña) y se construyó la imagen con **dos etiquetas** en un solo comando:

```powershell
docker build -t jasubsastre/friendlyhello:0.1.0 -t jasubsastre/friendlyhello:latest .
docker push jasubsastre/friendlyhello:0.1.0
docker push jasubsastre/friendlyhello:latest
```

La etiqueta `0.1.0` identifica una versión concreta y no cambia; `latest` apunta a la versión más reciente y se mueve cuando se publica una nueva. Las dos etiquetas tienen el mismo identificador de imagen (`0c435e267b5a`) y el mismo *digest*, es decir, son la misma imagen con dos nombres. Por eso el segundo `push` solo reportó `Layer already exists`: no había nada nuevo que subir.

<img width="623" height="322" alt="image" src="https://github.com/user-attachments/assets/f20976e3-afc6-454e-85f8-09600b4d002b" />

<img width="568" height="268" alt="image" src="https://github.com/user-attachments/assets/e1a533fa-b488-4359-9238-6484778c6ce2" />



## 2. Ejercicio 1: Compose con mi imagen publicada

Se creó `docker-compose.registry.yaml`, igual que `docker-compose.yaml` pero con `image:` en lugar de `build: .`:

```yaml
services:
  web:
    image: jasubsastre/friendlyhello:0.1.0
    ports:
      - "4000:8000"
    depends_on:
      redis:
        condition: service_healthy
  redis:
    image: redis:8.8
    command: redis-server --appendonly yes
    volumes:
      - ./data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
```

Se ejecutó con `docker compose -f docker-compose.registry.yaml up -d`. Compose usa la imagen del registro y ya no necesita el código fuente ni el Dockerfile: cualquier equipo con Docker puede levantar la aplicación con este archivo.

<img width="625" height="76" alt="image" src="https://github.com/user-attachments/assets/6c4e4500-21ab-4158-907e-f309d918c389" />
<img width="625" height="63" alt="image" src="https://github.com/user-attachments/assets/997ebeb3-4dde-4bf0-b185-690c5dd7d3f9" />

-

<img width="244" height="160" alt="image" src="https://github.com/user-attachments/assets/6fc7879d-280d-4b9f-bc11-cf4049c2207b" />
<img width="244" height="160" alt="image" src="https://github.com/user-attachments/assets/64cddfe5-277d-49dd-bf46-717406dc0a27" />


## 3. Ejercicio 2: Compose con la imagen de otro

> **Aclaración:** el equipo tiene un solo integrante, por lo que no hay un compañero que publique una imagen. Para este ejercicio se construyó y se publicó una **segunda imagen** (`friendlyhello-b`), con un saludo distinto ("Imagen B"), y se usó como si fuera la de otra persona. El código está en la carpeta `friendlyhello-b/` del repositorio.

La imagen B comparte con la primera la base de Python y las dependencias. Al publicarla, Docker reportó `Mounted from jasubsastre/friendlyhello` para esas capas: las reutilizó en el registro en lugar de subirlas de nuevo, y solo subió las capas nuevas.

<img width="624" height="324" alt="image" src="https://github.com/user-attachments/assets/c0e21c09-4818-44a3-aa82-7d5280eda105" />

<img width="624" height="341" alt="image" src="https://github.com/user-attachments/assets/8a80828d-d2f5-4e07-95bc-763901156184" />

El archivo `docker-compose.registry-b.yaml` es igual al anterior, con `image: jasubsastre/friendlyhello-b:0.1.0`. Antes de ejecutarlo se eliminaron las copias locales de la imagen con `docker rmi`, así que Compose tuvo que **descargarla** de Docker Hub (`Image ... Pulled`).


<img width="628" height="112" alt="image" src="https://github.com/user-attachments/assets/fbc5ec07-eeab-4aa8-ac38-90413a14abd5" />



<img width="269" height="177" alt="image" src="https://github.com/user-attachments/assets/f2cb332d-54c1-4e45-b2ae-1f364093337e" />
<img width="267" height="165" alt="image" src="https://github.com/user-attachments/assets/cb542049-7a3d-472c-a806-60b43cb684d6" />
<img width="236" height="156" alt="image" src="https://github.com/user-attachments/assets/74330d05-964a-4169-8f2e-db44dc3892d1" />

## Notas

- Los *tokens* se escriben solo en la terminal propia y nunca se guardan en el repositorio.
- La opción de publicar en GitHub Container Registry (GHCR) es opcional y no se realizó. <-- (ajústalo si la haces)