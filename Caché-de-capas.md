Docker guarda en caché cada capa del build y la reutiliza mientras sus archivos de entrada no cambien.

## Orden correcto (dependencias primero)

Al cambiar `app.py`, el paso `RUN pip install` aparece como `CACHED`, porque `requirements.txt` no cambió.

<img width="1083" height="399" alt="image" src="https://github.com/user-attachments/assets/05519917-5201-4d8d-a3d5-a67942282465" />


Tiempo del build: **[X] = 4.0 segundos**.

## Orden incorrecto (`COPY . .` antes del `pip install`)

Al poner `COPY . .` antes de instalar las dependencias, cualquier cambio en `app.py` invalida esa capa y Docker reinstala todas las dependencias.

<img width="1099" height="390" alt="image" src="https://github.com/user-attachments/assets/e45c7836-2f64-4d30-aafc-7a092f477ff8" />


Tiempo del build: **[Y] = 18.6 segundos**.

## Conclusión

Con el orden correcto el build tardó [X] 4.0s y con el orden incorrecto [Y] 18.6s. Poner primero lo que cambia poco (dependencias) y después lo que cambia mucho (código) acelera cada reconstrucción.