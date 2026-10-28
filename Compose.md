<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Compose</h1>
<p>La aplicación <code>friendlyhello</code> necesita un servicio de Redis para contar las visitas. En lugar de levantar cada contenedor a mano, se describen los dos servicios en un archivo de Docker Compose (<code>docker-compose.yaml</code>).</p>
<h2>Archivo <code>docker-compose.yaml</code></h2>
<pre><code class="language-yaml">services:
  web:
    build: .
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
</code></pre>
<h2>Decisiones y por qué</h2>

Elemento | Qué hace | Por qué
-- | -- | --
build: . | El servicio web se construye con el Dockerfile de la carpeta | Es nuestra imagen propia. redis usa una imagen ya publicada (image: redis:8.8) con versión fija.
ports: "4000:8000" | Publica el puerto 8000 del contenedor en el 4000 del equipo | Permite abrir la aplicación en http://localhost:4000.
healthcheck en redis | Ejecuta redis-cli ping cada 5 segundos | Docker sabe si Redis está listo, no solo iniciado.
depends_on con condition: service_healthy | web no arranca hasta que Redis responde | Un depends_on sin condición solo espera a que el contenedor inicie. Con la condición se evita que la aplicación arranque antes de que Redis esté disponible.
command: redis-server --appendonly yes | Activa la persistencia de Redis en disco | Los datos se escriben en /data dentro del contenedor.
volumes: ./data:/data | Guarda los datos de Redis en la carpeta data/ del equipo | Los datos sobreviven a la eliminación del contenedor. data/ está excluida del repositorio con .gitignore.


<p>Compose v2 nombra los contenedores con guiones (<code>friendlyhello-web-1</code>, <code>friendlyhello-redis-1</code>).</p>
<h2>Evidencia</h2>
<h3>Arranque ordenado</h3>
<p>Con <code>docker compose up -d --build</code>, Compose crea la red, espera a que Redis esté <code>Healthy</code> y solo entonces inicia <code>web</code>:</p>
<p>
<img width="1247" height="462" alt="image" src="https://github.com/user-attachments/assets/6848084d-97cc-4449-a06b-47902e04d7f5" />
<img width="1236" height="247" alt="image" src="https://github.com/user-attachments/assets/c79091a2-7457-4a06-974f-edd2ddccdd4d" />

</p>
<h3>Contador de visitas funcionando</h3>
<p>Al abrir <code>http://localhost:4000</code> y recargar varias veces, el contador de visitas aumenta en cada carga. Esto confirma que <code>web</code> se conecta a Redis a través de la red de Compose, donde el nombre <code>redis</code> se resuelve al contenedor del servicio.</p>
<p>
<img width="334" height="207" alt="image" src="https://github.com/user-attachments/assets/d145c137-91f0-4385-9b2a-08f173492577" />
</p>
<h3>Estado de los servicios</h3>
<p><code>docker compose ps</code> muestra ambos servicios como <code>healthy</code>:</p>
<p>
<img width="1251" height="180" alt="image" src="https://github.com/user-attachments/assets/ef03aeaf-87f1-4e39-a843-de3ab06e6103" />
</p>
<h3>Persistencia de los datos</h3>
<p>Se detuvo la aplicación con <code>docker compose down</code> y se volvió a levantar con <code>docker compose up -d</code>. El contador <strong>continuó desde el valor anterior</strong> en lugar de reiniciarse en 1, porque los datos de Redis viven en la carpeta <code>data/</code> del equipo y no dentro del contenedor, que se elimina con <code>down</code>.</p>
<p><img width="317" height="217" alt="image" src="https://github.com/user-attachments/assets/974da785-e620-49e6-9951-44e43d65b022" /></p>
<h2>Problemas encontrados</h2>
<ul>
<li><strong>Imagen del servicio <code>web</code> mostrada como un identificador <code>sha256:...</code></strong> en <code>docker compose ps</code>: es una particularidad de cómo Docker Desktop (con el almacén de imágenes <em>containerd</em>) muestra las imágenes construidas por Compose. No afecta el funcionamiento.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>