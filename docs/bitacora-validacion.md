# Bitacora de validacion y correccion

Completa esta bitacora con pruebas reales realizadas al proyecto. Debes agregar minimo tres registros. Puedes usar los mismos datos que registraste en la interfaz del proyecto.

| Fecha | Tipo de prueba | Resultado esperado | Resultado obtenido | Error encontrado | Correccion aplicada | Estado | Prioridad | Evidencia |
|---|---|---|---|---|---|---|---|---|
| 2026-06-16 | Ejecucion del proyecto | El proyecto debe iniciar correctamente con `npm run start`. | Vite y JSON Server iniciaron y la pagina cargo en `http://localhost:5173/`. | Al inicio se ejecuto el comando desde la carpeta externa y npm no encontraba `package.json`. | Se agrego un `package.json` puente en la carpeta externa para redirigir los comandos al proyecto interno. | Corregido | Alta | evidencias/consola/README.md |
| 2026-06-16 | Base de datos | JSON Server debe responder en `http://localhost:3001` y mostrar los datos guardados. | El endpoint `/visitantes` respondio correctamente y mostro registros existentes. | Sin error critico. | Se verifico que JSON Server estuviera activo y que el endpoint usado en `config.js` fuera correcto. | Corregido | Alta | evidencias/json-server/image.png |
| 2026-06-16 | Formulario | El formulario debe validar campos obligatorios y guardar visitantes validos en `db.json`. | El formulario valido los campos y los datos se guardaron mediante la API. | Se detecto que era necesario llenar todos los campos obligatorios antes de guardar. | Se completaron los campos requeridos y se comprobo el guardado en la tabla y en JSON Server. | Corregido | Media | evidencias/pruebas/image.png |

## Reflexion breve

1. Cual fue la prueba mas importante que realizaste?

La prueba mas importante fue verificar que el proyecto iniciara correctamente con `npm run start`, porque de eso dependia poder usar la pagina, conectar con JSON Server y probar las demas funcionalidades.

2. Que error o hallazgo te ayudo a mejorar el proyecto?

El hallazgo principal fue que el comando se estaba ejecutando desde una carpeta externa donde no existia el `package.json` principal. Esto ayudo a mejorar el proyecto porque se agrego un archivo puente para que los comandos funcionaran desde la ubicacion donde estaba abierta la terminal.

3. Como comprobaste que la correccion funciono?

Se comprobo ejecutando nuevamente los comandos del proyecto, revisando que `npm run check` y `npm run build` funcionaran correctamente, y verificando que la pagina cargara junto con la respuesta de JSON Server.
