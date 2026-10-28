Dockerfile *multi-stage* del proyecto CampusFix (Java 21, Maven):
https://github.com/Jcstevez/CampusFix/blob/main/Dockerfile

- **Etapa 1 (build):** imagen `maven:3.9.16-eclipse-temurin-21-noble`. Copia primero el `pom.xml` y descarga las dependencias (capa reutilizable), luego copia el código y compila el `.jar`.
- **Etapa 2 (final):** imagen `eclipse-temurin:21.0.12.1_1-jre-noble`, solo con el JRE, el `.jar` y las librerías. Maven y el código fuente no llegan a la imagen final.
- **Usuario sin privilegios** (`USER app`) y `.dockerignore` que excluye `target/`, `.git/`, `.env`, etc.
- **HEALTHCHECK** contra `/salud`, un endpoint propio de la aplicación.
- **`-XX:MaxRAMPercentage=75`:** la JVM respeta el límite de memoria del contenedor.
- CampusFix usa H2 embebida, por eso el Compose solo tiene el servicio `app` (no hay base de datos aparte).

<img width="1107" height="94" alt="image" src="https://github.com/user-attachments/assets/53cbffb2-8aca-430a-8216-75ccd7842817" />


<img width="1001" height="420" alt="image" src="https://github.com/user-attachments/assets/ce737d96-bffc-47c2-a5dd-f578cd163d6e" />

El contenedor corre como `uid=999(app)`.