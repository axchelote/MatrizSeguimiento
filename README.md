# Matriz de Eisenhower: seguimiento del plan de 90 días

Página estática (`matriz-eisenhower-mentefria.html`; `index.html` solo redirige a ella) que lee la pestaña **Tareas** de una hoja de Google publicada como CSV, la ordena en una matriz de Eisenhower y muestra los pendientes por mes. Se vuelve a leer cada 2 minutos y al regresar a la pestaña del navegador.

## Publicar la hoja

1. En Google Sheets: **Archivo → Compartir → Publicar en la Web**.
2. Elige solo la pestaña **Tareas** y el formato **Valores separados por comas (.csv)**.
3. Pulsa **Publicar** y copia el enlace (termina en `output=csv`).

Publicar solo esa pestaña no comparte el resto del archivo. Para dejar de publicarla, vuelve al mismo menú y pulsa **Detener publicación**.

## Montar en GitHub Pages

1. El archivo de la página es `matriz-eisenhower-mentefria.html`; `index.html` redirige a él para que la raíz del sitio funcione.
2. En el repositorio: **Settings → Pages → Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. Abre la página, pulsa **Configurar hoja** y pega el enlace CSV.

El enlace se guarda solo en el navegador donde lo pegas (localStorage); no queda en el código. En otro dispositivo, pégalo otra vez o abre la página con `?csv=<enlace codificado>`.

## Cómo clasifica

- **Importante:** prioridad Alta.
- **Urgente:** vence dentro de los días que elijas en la página (7 por defecto) o ya venció.
- Las tareas en estado Hecho salen de la matriz; actívalas con "Ver hechas".

La página solo lee. Los cambios de estado o prioridad se hacen en la hoja, y Google tarda unos minutos en actualizar el CSV publicado.

## Columnas que espera (pestaña Tareas)

`ID, Mes, Periodo, Fecha límite, Frente, Tarea, Con quién, Prioridad, Origen, Estado, Notas` (las columnas extra se ignoran). Fechas en formato `05-dic-2026`, `2026-12-05` o `12/5/2026`.
