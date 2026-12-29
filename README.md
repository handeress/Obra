# Obra

App para llevar las obras de Andrés: qué se puede hacer ya, qué está frenado y por qué, compras y cargue. Este repositorio solo tiene el código; los datos están en un repositorio privado.

- Lee `obra/vista/<obra>.json` y escribe solo `obra/app/<AAAA-MM>-<equipo>.json` y `obra/app/fotos/`. Nunca toca la base: GitHub pasa las marcas con `herramientas/obra.py aplicar`.
- Cada toque es una marca `{id, t, equipo, obra, tipo, …}`. Tipos: `estado`, `responder`, `nota`, `quitar`, `pedir`, `compra`, `compranueva`, `cargue`, `carguenueva`, `viaje`. Mientras la marca no ha entrado a la base, la app la muestra aplicada (`aplica`, misma regla que `obra.py`).
- Frenos (`freno`): taller espera definir y medir; obra espera definir y taller; un plano de corte por corregir frena el taller de su elemento. "Sigue igual" pasa y queda anotado.
- `?demo`: datos inventados, no guarda.
- Prueba: `herramientas/pruebas/obra_app.py` en el repositorio de datos.
- En cada cambio: subir `VERSION` en index.html y `CACHE` en sw.js.

## Versiones
- 1.0 (27/12/2026): primera versión.
- 1.1 (27/12/2026): botón de modo oscuro (colores de Listas) y botón para pedir cambios (`solicitudes.js`, copia de `herramientas/solicitudes.js`).
- 1.2.1 (28/12/2026): Adicionales (sin valor, sin cobrar, cobrado y pagado, con lo que falta; copia del Control), lista de las clientas con lo que marcaron y comentaron, y escoger la obra cuando haya más de una. Lo que Andrés marca en Listas y Aprobaciones entra solo a la base. `comun.js` y registro de uso con tiempo activo.
- 1.3 (29/12/2026): semáforo en Inicio con lo que encontró la revisión diaria (`control/semaforo.json`, solo lectura); al tocarlo salen los avisos y abren su plano o su ficha. Se pone gris si la revisión lleva más de 36 horas sin correr.
