## Dockerfile de `friendlyhello`

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --system --create-home app
USER app
ENV NAME=World
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --start-interval=2s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)"
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

## Explicación

| Directiva | Para qué sirve |
|---|---|
| `FROM python:3.14-slim` | Imagen base oficial con versión fija, para que el resultado no cambie con el tiempo. |
| `WORKDIR /app` | Directorio de trabajo dentro de la imagen. |
| `COPY requirements.txt .` + `RUN pip install` | Se instalan las dependencias antes de copiar el código, para aprovechar la caché de capas. |
| `COPY . .` | Copia el código de la aplicación. El `.dockerignore` evita copiar `data/`, archivos de Compose, etc. |
| `USER app` | El proceso no corre como root; si alguien compromete la app, tiene menos permisos. |
| `EXPOSE 8000` | Documenta el puerto. Se usa 8000 porque un usuario sin privilegios no puede abrir puertos menores a 1024. |
| `HEALTHCHECK` | Docker revisa periódicamente `/health` y marca el contenedor como `healthy` o `unhealthy`. |
| `CMD gunicorn` | Servidor de producción en lugar del servidor de desarrollo de Flask. |

Las dependencias están con versión fija en `requirements.txt` (Flask, redis, gunicorn).

## Verificación

`docker build --check .` sin advertencias:

📸 CAPTURA de `docker build --check .`

Contenedor corriendo como usuario sin privilegios y en estado `healthy`:

📸 CAPTURA de `docker ps` (healthy) y de `docker exec <id> id` (uid=999(app))