# Balanceo de carga
 
En esta parte se ejecutaron **5 réplicas** del servicio `web` detrás de **Traefik**, un balanceador de carga que reparte las peticiones entre las réplicas.
 
## Archivo `docker-compose.traefik.yaml`
 
```yaml
services:
  web:
    build: .
    depends_on:
      redis:
        condition: service_healthy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.web.rule=Host(`localhost`)"
      - "traefik.http.routers.web.entrypoints=web"
      - "traefik.http.services.web.loadbalancer.server.port=8000"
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
  traefik:
    image: traefik:v3.7
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedByDefault=false"
      - "--entrypoints.web.address=:4000"
    ports:
      - "4000:4000"   # aplicación, a través del balanceador
      - "8080:8080"   # dashboard de Traefik (solo para pruebas locales)
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
```
 
## Cómo funciona
 
| Elemento | Qué hace |
|----------|----------|
| `web` **sin** `ports` | Las réplicas ya no publican puertos: solo Traefik recibe tráfico desde fuera. |
| `labels` de `web` | Traefik las lee para saber a qué contenedores enviar tráfico (`traefik.enable`), con qué regla (`Host(localhost)`), por qué *entrypoint* y en qué puerto escucha la aplicación (`8000`). |
| `--providers.docker=true` y `exposedByDefault=false` | Traefik descubre contenedores a través de Docker, pero solo expone los que tienen `traefik.enable=true`. |
| `--entrypoints.web.address=:4000` | Traefik escucha en el puerto 4000, que se publica en el equipo. |
| `HEALTHCHECK` de la imagen | Traefik solo envía tráfico a réplicas en estado `healthy`. |
 
## Ejecución con 5 réplicas
 
```powershell
docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5
docker compose -f docker-compose.traefik.yaml ps
```
<img width="1240" height="244" alt="image" src="https://github.com/user-attachments/assets/fb676893-6fdb-496d-9191-798642b5c7cb" />
 

## Evidencia del balanceo
 
Al abrir `http://localhost:4000` y recargar, el *hostname* cambia porque cada petición la atiende una réplica distinta. El *hostname* que muestra la aplicación es el identificador del contenedor, así que se puede comparar con la columna `CONTAINER ID` de `docker ps`.
 
| *Hostname* en el navegador | `CONTAINER ID` en `docker ps` | Contenedor | Visitas |
|----------------------------|-------------------------------|------------|---------|
| `c66a19d32707` | `c66a19d32707` | `friendlyhello-web-5` | 8 |
| `2d56dc7bfc5b` | `2d56dc7bfc5b` | `friendlyhello-web-2` | 9 |
| `260fdcf93b4c` | `260fdcf93b4c` | `friendlyhello-web-1` | 10 |
 
Tres réplicas distintas atendieron tres peticiones consecutivas. El contador siguió aumentando (8, 9, 10) sin reiniciarse porque **todas las réplicas comparten el mismo Redis**: el estado vive fuera de los contenedores `web`, y por eso se pueden crear o eliminar réplicas sin perder datos.
 
<img width="265" height="159" alt="image" src="https://github.com/user-attachments/assets/101a62e9-fc0f-40bc-ac69-4efc171b2211" />
 
<img width="251" height="157" alt="image" src="https://github.com/user-attachments/assets/3bc5f121-fc03-4920-8230-2e333964f8c3" />
 
<img width="245" height="160" alt="image" src="https://github.com/user-attachments/assets/4e8404bd-362d-44ca-ae38-411e4a5af8f6" />
 
<img width="1337" height="669" alt="image" src="https://github.com/user-attachments/assets/ed762d59-dc1b-4bf7-937a-7292fcb47f12" /> 
## Dashboard de Traefik
 
El dashboard está en `http://localhost:8080`. En **HTTP → Services**, el servicio `web` muestra los servidores (réplicas) entre los que reparte el tráfico.
 
<img width="1356" height="481" alt="image" src="https://github.com/user-attachments/assets/b05a2229-9977-412c-a61d-8b32b2df1763" /> 
<img width="1334" height="670" alt="image" src="https://github.com/user-attachments/assets/8a586b5d-344c-41f8-acba-0291e00ab625" />

## Alcance y límites de la demostración
 
- **No es alta disponibilidad.** Las 5 réplicas corren en la **misma máquina**: si esa máquina falla, fallan todas. En producción las réplicas se distribuyen en varios nodos con un orquestador como Kubernetes.
- **Dashboard sin autenticación.** `--api.insecure=true` deja el dashboard abierto; solo es aceptable en un entorno local de pruebas.
- **Acceso al socket de Docker.** Montar `docker.sock` le da a Traefik control sobre Docker, aunque se monta como solo lectura (`:ro`).
- **Usar `localhost`, no `127.0.0.1`.** La regla del router es `Host(localhost)`, así que una petición a `http://127.0.0.1:4000` responde `404 page not found`.