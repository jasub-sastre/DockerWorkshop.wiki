# Caché de capas

Cada instrucción del Dockerfile crea una **capa**. Docker reutiliza (`CACHED`) una capa mientras ni la instrucción ni los archivos que usa hayan cambiado. Pero si una capa cambia, **todas las capas siguientes se reconstruyen**. Por eso el orden de las instrucciones afecta directamente el tiempo de construcción.

## Experimento 1: orden correcto (dependencias primero)

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```

Se cambió el texto `Hello` por `Hola` en `app.py` y se reconstruyó la imagen con `docker build --progress=plain -t friendlyhello .`. Como `requirements.txt` no cambió, la capa `RUN pip install` aparece como `CACHED` y las dependencias no se reinstalan.

[CAPTURA 4: salida de la construcción con `RUN pip install` en `CACHED` y el resultado de `Measure-Command`]
<img width="1245" height="572" alt="img_13" src="https://github.com/user-attachments/assets/9992b2ff-6c80-4b4d-9eab-20a91d331df9" />
<img width="1238" height="132" alt="img_14" src="https://github.com/user-attachments/assets/0a4bbb42-58cc-4eaf-a325-a7d5ad434dd2" />
**Tiempo de construcción: 2.29 segundos.**

## Experimento 2: orden incorrecto (`COPY . .` antes de `pip install`)

```dockerfile
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
```

Se movió `COPY . .` antes de `RUN pip install`. Primero se construyó una vez para crear la caché con este orden. Luego se cambió `Hola` por `Hola!` en `app.py` y se reconstruyó. Como `COPY . .` ahora incluye `app.py`, el cambio invalida esa capa y **todas las siguientes**, incluida la instalación de dependencias, que se ejecuta de nuevo aunque `requirements.txt` no cambió.

[CAPTURA 5: salida de la construcción con `RUN pip install` ejecutándose (sin `CACHED`) y el resultado de `Measure-Command`]
<img width="1247" height="571" alt="img_10" src="https://github.com/user-attachments/assets/10a9908b-bd3b-48d7-b737-d2e108dc1bc1" />
<img width="1246" height="537" alt="img_11" src="https://github.com/user-attachments/assets/fd3f68d1-5920-4007-a68b-3d4a13fb4159" />
<img width="1239" height="478" alt="img_12" src="https://github.com/user-attachments/assets/aac45dd4-134e-4f28-92b5-647defb76153" />
**Tiempo de construcción: 8.31 segundos.**

## Comparación

| Orden del Dockerfile | `RUN pip install` | Tiempo tras cambiar solo `app.py` |
|----------------------|-------------------|-----------------------------------|
| Dependencias primero (correcto) | `CACHED` | 2.29 s |
| `COPY . .` primero (incorrecto) | Se ejecuta de nuevo | 8.31 s |

Con el orden incorrecto, la reconstrucción fue unas **3.6 veces más lenta** para un cambio de una sola palabra, y esto con solo tres dependencias pequeñas. En un proyecto real, con muchas dependencias, la diferencia es mucho mayor y se paga en cada cambio de código.

## Conclusión

Las instrucciones que **cambian poco** (instalar dependencias) deben ir antes que las que **cambian mucho** (copiar el código). Así Docker reutiliza el trabajo costoso y solo reconstruye lo que realmente cambió. Después del experimento, el Dockerfile se restauró al orden correcto.