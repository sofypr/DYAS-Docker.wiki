Imagen publicada en Docker Hub con etiqueta de versión y `latest`:

**https://hub.docker.com/r/sofyprmu/friendlyhello**

```
docker build -t sofyprmu/friendlyhello:0.1.0 -t sofyprmu/friendlyhello:latest .
docker push sofyprmu/friendlyhello:0.1.0
docker push sofyprmu/friendlyhello:latest
```

Ambas etiquetas apuntan a la misma imagen (mismo digest).

📸 CAPTURA de Docker Hub con los tags `0.1.0` y `latest`

## Ejercicio 1: usar mi imagen publicada

Se usó `image: sofyprmu/friendlyhello:0.1.0` en el servicio `web`. Tras borrar las copias locales (`docker rmi`), `docker compose up -d` descargó la imagen desde Docker Hub (`Pulled`).

📸 CAPTURA del `docker compose up -d` con la imagen en Pulled

## Ejercicio 2: usar la imagen de un compañero

Se usó la imagen `juanesot/friendlyhello:0.1.0` en un compose aparte (`docker-compose.amigo.yaml`) y la aplicación funcionó correctamente.

📸 CAPTURA del `up` con la imagen de juanesot y de la página en el navegador