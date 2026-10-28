Docker guarda en caché cada capa del build y la reutiliza mientras sus archivos de entrada no cambien.

## Orden correcto (dependencias primero)

Al cambiar `app.py`, el paso `RUN pip install` aparece como `CACHED`, porque `requirements.txt` no cambió.

📸 CAPTURA del build con `RUN pip install` en CACHED

Tiempo del build: **[X] segundos**.

## Orden incorrecto (`COPY . .` antes del `pip install`)

Al poner `COPY . .` antes de instalar las dependencias, cualquier cambio en `app.py` invalida esa capa y Docker reinstala todas las dependencias.

📸 CAPTURA del build sin CACHED

Tiempo del build: **[Y] segundos**.

## Conclusión

Con el orden correcto el build tardó [X] s y con el orden incorrecto [Y] s. Poner primero lo que cambia poco (dependencias) y después lo que cambia mucho (código) acelera cada reconstrucción.