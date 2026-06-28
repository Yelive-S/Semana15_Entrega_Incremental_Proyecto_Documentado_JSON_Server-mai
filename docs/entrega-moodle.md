# Entrega en Moodle

Antes de subir tu trabajo, comprime la carpeta completa del proyecto en formato `.zip`.

## Verificacion antes de entregar

Antes de crear el archivo `.zip`, revisa que el proyecto funcione correctamente:

```bash
npm run start
```

Luego abre la pagina en el navegador:

```text
http://localhost:5173/
```

Tambien verifica que JSON Server responda:

```text
http://localhost:3001/visitantes
```

## Debe incluir

- Codigo fuente completo.
- `README_ENTREGA.md` diligenciado.
- `docs/bitacora-validacion.md` diligenciado.
- `docs/checklist-requisitos.md` diligenciado.
- `docs/guion-exposicion.md` diligenciado.
- `docs/decisiones-tecnicas.md` diligenciado.
- Carpeta `evidencias/` con capturas.
- Archivo `db.json` con los datos usados en las pruebas.
- Archivo `package.json` con los scripts necesarios para ejecutar el proyecto.

## Evidencias recomendadas

Incluye capturas que demuestren:

- El proyecto ejecutandose en el navegador.
- JSON Server respondiendo en `http://localhost:3001`.
- El formulario validando campos obligatorios.
- Datos guardados correctamente en `db.json`.
- Checklist y bitacora diligenciados.
- Vista responsive o movil.

## Nombre sugerido del archivo

```text
Semana15_Entrega_Incremental_NombreApellido.zip
```

Ejemplo:

```text
Semana15_Entrega_Incremental_mallerli quintana .zip
```

## Recomendacion

No elimines `package.json`, `db.json`, `src/`, `docs/` ni `evidencias/`.

## Estado de entrega

El proyecto queda listo para subir a Moodle cuando:

- El comando `npm run start` funciona.
- La pagina carga correctamente.
- JSON Server responde.
- Los documentos de `docs/` estan diligenciados.
- Las evidencias estan guardadas en sus carpetas correspondientes.
- El archivo `.zip` contiene toda la carpeta del proyecto.
