# README de entrega del proyecto

## 1. Nombre del proyecto

Feria Rural Digital

## 2. Integrantes

- Nombre 1: Mallerli Quintana
- Nombre 2: Doralba Franco
- Nombre 3: Yesica Vélez
- Nombre 4: No aplica

## 3. Descripción general

Feria Rural Digital es una aplicación web desarrollada para registrar visitantes interesados en una feria rural. El sistema permite almacenar información de los visitantes, consultar registros, visualizar estadísticas y gestionar los datos de manera organizada mediante una base de datos local con JSON Server.

## 4. Objetivo del proyecto

El objetivo del proyecto es facilitar el registro y control de visitantes de una feria rural, permitiendo almacenar información, realizar consultas y visualizar estadísticas para mejorar la organización y gestión de los datos.

## 5. Tecnologías utilizadas

| Tecnología | Uso dentro del proyecto |
|---|---|
| HTML | Estructura principal de la página web. |
| CSS | Diseño visual y adaptación responsive. |
| JavaScript | Lógica del sistema, validaciones y manejo de datos. |
| Vite | Entorno de desarrollo y ejecución del proyecto. |
| Bootstrap | Diseño responsive y componentes visuales. |
| Bootstrap Icons | Iconografía de la interfaz. |
| SweetAlert2 | Mensajes de alerta y confirmación. |
| Chart.js | Generación de gráficos estadísticos. |
| JSON Server | Simulación de base de datos local. |

## 6. Instalación

Ejecutar el siguiente comando:

```bash
npm install
```

Observación: Es necesario tener instalado Node.js para ejecutar correctamente el proyecto.

## 7. Ejecución

Ejecutar el siguiente comando:

```bash
npm run start
```

URLs:

- Sitio web: http://localhost:5173
- API JSON Server: http://localhost:3001

## 8. Estructura de carpetas

| Carpeta o archivo | Función |
|---|---|
| `index.html` | Página principal del proyecto. |
| `src/css/styles.css` | Contiene los estilos visuales del proyecto. |
| `src/js/` | Archivos JavaScript con la lógica del sistema. |
| `db.json` | Base de datos local utilizada por JSON Server. |
| `docs/` | Documentación técnica del proyecto. |
| `evidencias/` | Capturas y pruebas realizadas. |

## 9. Funcionalidades implementadas

1. Registro de visitantes.
2. Validación de datos del formulario.
3. Almacenamiento de información en JSON Server.
4. Visualización de registros en tabla.
5. Generación de gráficos estadísticos.

## 10. Validaciones implementadas

| Campo o módulo | Validación aplicada |
|---|---|
| Nombre | Campo obligatorio y mínimo 3 caracteres. |
| Correo | Formato válido de correo electrónico. |
| Teléfono | Debe contener 10 dígitos numéricos. |
| Interés | Selección obligatoria. |
| Bitácora | Verificación de registro de pruebas y correcciones. |

## 11. Pruebas realizadas

| Prueba | Resultado |
|---|---|
| Formulario vacío | Se muestran mensajes de validación. |
| Correo inválido | El sistema impide el envío. |
| Teléfono inválido | El sistema solicita corrección. |
| Guardado en JSON Server | Registro almacenado correctamente. |
| Consola del navegador | Sin errores críticos de funcionamiento. |
| Vista responsive | Adaptación correcta en diferentes dispositivos. |

## 12. Errores encontrados y correcciones aplicadas

| Error o hallazgo | Corrección aplicada | Evidencia |
|---|---|---|
| Ruta incorrecta de archivos | Se corrigieron las rutas necesarias. | Captura de funcionamiento correcto. |
| Falta de información en README | Se completó la documentación técnica. | README actualizado. |
| Validaciones incompletas | Se agregaron controles para los campos obligatorios. | Capturas de validaciones. |

## 13. Mejora incremental aplicada

Se mejoró la experiencia del usuario mediante validaciones más completas, mensajes interactivos con SweetAlert2, generación de gráficos con Chart.js y actualización de la documentación técnica del proyecto.

## 14. Evidencias

| Evidencia | Ruta |
|---|---|
| Consola | evidencias/consola.png |
| Proyecto funcionando | evidencias/proyecto-funcionando.png |
| JSON Server | evidencias/json-server.png |
| Responsive | evidencias/responsive.png |
| Bitácora | docs/bitacora-validacion.md |
| Checklist | docs/checklist.md |

## 15. Preparación de exposición

Durante la exposición se explicará el objetivo del proyecto, el problema que resuelve, las tecnologías utilizadas, el funcionamiento del formulario, la integración con JSON Server, las pruebas realizadas, las correcciones aplicadas y los aprendizajes obtenidos durante el desarrollo.

## 16. Reflexión final

### ¿Qué aprendiste al documentar el proyecto?

Aprendí la importancia de organizar y explicar claramente el funcionamiento de un proyecto para facilitar su comprensión y mantenimiento.

### ¿Qué aprendiste al validar y corregir?

Aprendí que las pruebas permiten detectar errores antes de la entrega final y garantizan un mejor funcionamiento del sistema.

### ¿Qué mejorarías en una siguiente versión?

Mejoraría el diseño visual, agregaría más opciones de búsqueda y generaría reportes más detallados para los usuarios.