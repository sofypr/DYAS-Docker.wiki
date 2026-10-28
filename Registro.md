Imagen publicada en Docker Hub con etiqueta de versión y `latest`:

**https://hub.docker.com/r/sofyprmu/friendlyhello**

```
docker build -t sofyprmu/friendlyhello:0.1.0 -t sofyprmu/friendlyhello:latest .
docker push sofyprmu/friendlyhello:0.1.0
docker push sofyprmu/friendlyhello:latest
```

Ambas etiquetas apuntan a la misma imagen (mismo digest).

<img width="1835" height="465" alt="image" src="https://github.com/user-attachments/assets/77007c86-592a-49fc-8b5c-48284a9e6c40" />

## Ejercicio 1: usar mi imagen publicada

Se usó `image: sofyprmu/friendlyhello:0.1.0` en el servicio `web`. Tras borrar las copias locales (`docker rmi`), `docker compose up -d` descargó la imagen desde Docker Hub (`Pulled`).

<img width="1096" height="131" alt="image" src="https://github.com/user-attachments/assets/d3513985-caba-434c-ab74-575ddf078c38" />


## Ejercicio 2: usar la imagen de un compañero

Se usó la imagen `juanesot/friendlyhello:0.1.0` en un compose aparte (`docker-compose.amigo.yaml`) y la aplicación funcionó correctamente.

<img width="1085" height="199" alt="image" src="https://github.com/user-attachments/assets/30a1d8b9-caaa-4188-951d-e2f125e017fa" />
