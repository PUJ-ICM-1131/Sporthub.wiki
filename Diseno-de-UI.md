# Diseño de interfaz

SportHub organiza sus vistas según las tareas de deportistas, establecimientos y administradores. El prototipo permite explorar esos recorridos con datos ficticios; la aplicación Android implementa su propia interfaz con Kotlin, Jetpack Compose y Material 3.

## Descargar el prototipo

**[Descargar SportHub-Prototipo.zip](https://raw.githubusercontent.com/wiki/PUJ-ICM-1131/Sporthub/archivos/SportHub-Prototipo.zip)**

El archivo se encuentra en `archivos/SportHub-Prototipo.zip` dentro del repositorio Git de esta wiki. Contiene el código fuente del prototipo y su guía de uso.

1. Descarga el ZIP desde el enlace anterior.
2. Extrae la carpeta `SportHub-Prototipo` completa.
3. Abre `index.html` en un navegador moderno.
4. Consulta `README.md` para conocer los controles de demostración y las pruebas.

No es necesario instalar paquetes ni compilar para explorar las vistas. Conserva los archivos juntos: la página carga los estilos y scripts de la misma carpeta.

| Archivos incluidos | Contenido |
|---|---|
| `index.html` y `styles.css` | Entrada y estilos de la interfaz. |
| `app.js`, `model.js` y `stories.js` | Vistas, datos simulados, reglas y recorridos. |
| `README.md` | Instrucciones de navegación y ejecución. |
| `verify.cjs`, `verify-complete.cjs` y `tests-*.cjs` | Pruebas de reglas y escenarios con Node.js; la verificación completa requiere indicar la ruta al Markdown de historias de usuario. |

## Vistas por rol

| Rol | Recorridos principales |
|---|---|
| Deportista | Acceso, búsqueda, filtros, mapa, ficha de actividad, disponibilidad, reservas, transferencias, chats, comunidades y perfil. |
| Establecimiento | Validación del negocio, catálogo, horarios, condiciones, solicitudes, agenda, pagos y reembolsos simulados. |
| Administrador | Revisión de establecimientos, detalle de solicitudes y resolución de reportes. |

## Criterios de interacción

Las vistas presentan la información y las acciones del rol activo. Los formularios distinguen validaciones, estados vacíos y errores. La búsqueda comparte filtros entre lista y mapa, con origen y radio de cercanía opcional. Las reservas distinguen solicitud, aprobación, plazo de pago y confirmación.

La transferencia cambia el titular únicamente después del flujo de aprobación y pago. Los grupos privados requieren membresía y la sucesión de administración exige aceptación. Las notificaciones comunican cambios relevantes de estado.

## Simulación y trazabilidad

El panel **Opciones de demostración** permite seleccionar cuentas, ajustar el reloj, simular fallos y reiniciar datos. **Historias en esta vista** permite consultar la relación de la pantalla con las [historias de usuario](Historias-de-usuario).

Los permisos móviles, servicios externos y operaciones financieras utilizan simulaciones en el prototipo. Los scripts Node.js verifican reglas y escenarios en un entorno simulado; la validación nativa corresponde a la aplicación Android.
