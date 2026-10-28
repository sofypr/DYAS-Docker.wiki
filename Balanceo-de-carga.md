`docker-compose.traefik.yaml` agrega **Traefik** como balanceador. El servicio `web` ya no publica puertos: solo Traefik recibe tráfico y lo reparte entre las réplicas según las etiquetas (`labels`) de los contenedores. Traefik solo envía tráfico a réplicas `healthy`, por eso es importante el `HEALTHCHECK`.

Se levantó con 5 réplicas:

```
docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5
```

📸 CAPTURA de `docker compose -f docker-compose.traefik.yaml ps` con las 5 réplicas healthy

Al recargar http://localhost:4000 el **hostname cambia** (cada petición la atiende una réplica distinta) y el contador sigue aumentando porque todas comparten el mismo Redis:

📸 CAPTURA 1 (hostname: ______)

📸 CAPTURA 2 (hostname: ______)

📸 CAPTURA 3 (hostname: ______)

Dashboard de Traefik (http://localhost:8080) con los 5 servidores del servicio `web`:

📸 CAPTURA del dashboard

**Alcance:** las 5 réplicas corren en la misma máquina; en producción se distribuirían en varios nodos con un orquestador como Kubernetes. `--api.insecure=true` y montar `docker.sock` solo son aceptables en un entorno local de pruebas.