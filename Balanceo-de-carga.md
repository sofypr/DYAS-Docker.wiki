`docker-compose.traefik.yaml` agrega **Traefik** como balanceador. El servicio `web` ya no publica puertos: solo Traefik recibe tráfico y lo reparte entre las réplicas según las etiquetas (`labels`) de los contenedores. Traefik solo envía tráfico a réplicas `healthy`, por eso es importante el `HEALTHCHECK`.

Se levantó con 5 réplicas:

```
docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5
```

<img width="1080" height="192" alt="image" src="https://github.com/user-attachments/assets/319bc800-fed9-42b9-9866-fe1803346076" />

Al recargar http://localhost:4000 el **hostname cambia** (cada petición la atiende una réplica distinta) y el contador sigue aumentando porque todas comparten el mismo Redis:

<img width="629" height="233" alt="image" src="https://github.com/user-attachments/assets/b5bf04d4-1923-474e-9cb7-b549cbc1c91c" />


<img width="694" height="253" alt="image" src="https://github.com/user-attachments/assets/3a1d69d6-3051-4602-b88c-11e4ecadf87e" />

<img width="560" height="218" alt="image" src="https://github.com/user-attachments/assets/6f51beae-fdea-4a00-998b-b7b305015e3e" />


Dashboard de Traefik (http://localhost:8080) con los 5 servidores del servicio `web`:

<img width="1433" height="700" alt="image" src="https://github.com/user-attachments/assets/11ea72c4-ea12-44f6-b0ab-ae416277443a" />


**Alcance:** las 5 réplicas corren en la misma máquina; en producción se distribuirían en varios nodos con un orquestador como Kubernetes. `--api.insecure=true` y montar `docker.sock` solo son aceptables en un entorno local de pruebas.