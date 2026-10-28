`docker-compose.yaml` define dos servicios:

- **web:** se construye con el Dockerfile y publica el puerto 4000 → 8000.
- **redis:** imagen `redis:8.8` con persistencia (`--appendonly yes`) y la carpeta `./data` como volumen.

```yaml
services:
  web:
    build: .
    image: sofyprmu/friendlyhello:0.1.0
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

- `healthcheck` + `depends_on: condition: service_healthy`: `web` no arranca hasta que Redis responde. Un `depends_on` sin condición solo espera a que el contenedor inicie, no a que esté listo.
- El volumen hace que el contador de visitas se conserve aunque se elimine el contenedor: tras `docker compose down` y `up`, el contador continuó donde iba (7 → 8) aunque el hostname cambió.

<img width="560" height="265" alt="image" src="https://github.com/user-attachments/assets/9b626522-3867-49b9-8fc8-d17ac325b0b6" />


<img width="1087" height="195" alt="image" src="https://github.com/user-attachments/assets/8f0e199f-b4f4-47f6-b5ec-25bd0003320e" />
