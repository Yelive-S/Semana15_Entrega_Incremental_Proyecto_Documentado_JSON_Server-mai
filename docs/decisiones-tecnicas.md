# Decisiones tecnicas del proyecto

En este archivo debes explicar por que tomaste ciertas decisiones durante el desarrollo o mejora del proyecto.

## Decision 1

**Decision tomada:** Agregar un `package.json` puente en la carpeta externa del proyecto.

**Motivo:** Al ejecutar `npm run start` desde la terminal, npm no encontraba el archivo `package.json` porque el proyecto real estaba dentro de una carpeta interna con el mismo nombre. Esta decision permite ejecutar los comandos desde la ubicacion donde se abre normalmente la terminal.

**Archivo o seccion modificada:** `package.json` de la carpeta externa.

**Evidencia:** Se comprobo con `npm run check` y `npm run build` desde la carpeta externa.

## Decision 2

**Decision tomada:** Mantener la conexion con JSON Server mediante un archivo de configuracion.

**Motivo:** Centralizar la URL de la API facilita cambiar el puerto o los endpoints sin modificar todos los archivos JavaScript. Esto mejora el orden del codigo y evita errores al consultar visitantes, bitacora, checklist y exposicion.

**Archivo o seccion modificada:** `src/js/config.js` y modulos que consumen la API.

**Evidencia:** El endpoint `http://localhost:3001/visitantes` responde correctamente y los datos se consultan desde la interfaz.

## Decision 3

**Decision tomada:** Quitar la tarjeta "Tu meta tecnica" del encabezado principal.

**Motivo:** La tarjeta ocupaba espacio visual y el usuario solicito retirarla de la pagina. Al eliminarla, el encabezado queda mas limpio y el mensaje principal tiene mas espacio.

**Archivo o seccion modificada:** Seccion `header` del archivo `index.html`.

**Evidencia:** La tarjeta ya no aparece en la pagina principal y el proyecto compila correctamente con `npm run build`.

## Decision 4

**Decision tomada:** Desactivar el escalado responsivo automatico y fijar el viewport a 1200px.

**Motivo:** Se detecto que en dispositivos moviles el encabezado de "Semana 15" bloqueaba la visibilidad del contenido. Al fijar el ancho de escritorio, se garantiza que la interfaz mantenga la misma organizacion visual y funcionalidad que en la PC, mejorando la usabilidad del dashboard.

**Correccion adicional:** Se cambio el posicionamiento del encabezado de 'fixed' a 'relative' en el CSS para evitar que se superponga al contenido principal en pantallas pequenas.

**Archivo o seccion modificada:** `index.html` (meta viewport) y `src/css/styles.css`.

## Mejora incremental aplicada

En esta version se aplicaron mejoras de funcionamiento, documentacion y presentacion. Primero, se corrigio el problema de ejecucion de comandos agregando un `package.json` puente para que `npm run start`, `npm run check` y `npm run build` funcionen desde la carpeta externa. Tambien se completo la documentacion de validacion y checklist, dejando evidencias organizadas sobre pruebas, errores y correcciones.

Ademas, se ajusto la interfaz eliminando la tarjeta "Tu meta tecnica" del encabezado principal y se desactivo el escalado responsivo automatico. 

**Mejora Crítica:** Se solucionó el problema del cuadro de "Semana 15" que bloqueaba la visibilidad en móviles al cambiar su posicionamiento de 'fixed' a 'relative', garantizando que la página sea totalmente funcional y legible en dispositivos móviles manteniendo el diseño de escritorio.
