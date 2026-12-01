# Matriz de Eisenhower · MENTE FRIA

Página estática (`matriz-eisenhower-mentefria.html`; `index.html` solo redirige a ella) que lee la pestaña **Tareas** de la hoja de Google del plan de 90 días, la ordena en una matriz de Eisenhower y muestra los pendientes por mes.

## Cómo funciona

- Pulsas **Entrar con Google** con la cuenta que tiene acceso a la hoja. La página usa la API de Google Sheets con tu permiso: la hoja sigue privada y no se publica.
- Se actualiza sola cada 2 minutos y al volver a la pestaña del navegador.
- Cambiar estado o prioridad en la página lo guarda en la hoja (columnas J y H de Tareas).
- La sesión dura una hora; al vencer, la página pide entrar de nuevo.

## Configuración (al inicio del script)

- `CLIENT_ID`: ID de cliente OAuth de Google Cloud (aplicación web, origen autorizado `https://axchelote.github.io`). Es público por diseño; el secreto del cliente no se usa.
- `SID`: ID de la hoja de Google. Sin acceso a la hoja nadie puede leerla con este ID.

## Cómo clasifica

- **Importante:** prioridad Alta.
- **Urgente:** vence dentro de los días que elijas en la página (7 por defecto) o ya venció.
- Las tareas en estado Hecho salen de la matriz; actívalas con "Ver hechas".
