# Diseño de interfaz

SportHub organiza sus vistas según las tareas de deportistas, establecimientos y administradores. El prototipo permite explorar esos recorridos con datos ficticios; la aplicación Android implementa su propia interfaz con Kotlin, Jetpack Compose y Material 3.

## Descargar el prototipo

**[Descargar SportHub-Prototipo.zip](https://raw.githubusercontent.com/wiki/PUJ-ICM-1131/Sporthub/archivos/SportHub-Prototipo.zip)**

El archivo se encuentra en `archivos/SportHub-Prototipo.zip` dentro del repositorio Git de esta wiki. Contiene el código fuente del prototipo.

1. Descarga el ZIP desde el enlace anterior.
2. Extrae la carpeta `SportHub-Prototipo` completa.
3. Abre `index.html` en un navegador moderno.

No es necesario instalar paquetes ni compilar para explorar las vistas. Conserva los archivos juntos: la página carga los estilos y scripts de la misma carpeta.

| Archivos incluidos | Contenido |
|---|---|
| `index.html` y `styles.css` | Entrada y estilos de la interfaz. |
| `app.js`, `model.js` y `stories.js` | Vistas, datos simulados, reglas y recorridos. |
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

## Aplicación Android: pantallas de la segunda entrega

| Pantalla | Función |
|---|---|
| Mapa | Establecimientos validados sobre un mapa de Mapbox, con rango de búsqueda desde la posición actual o desde un origen marcado manualmente. |
| Ruta | Recorrido hasta el establecimiento a pie, en bicicleta o en carro, con distancia y duración. Sin token de Mapbox, o sin respuesta, se muestra una línea recta estimada. |
| Brújula | Flecha que apunta hacia el establecimiento con el acelerómetro y el magnetómetro. Requiere ubicación precisa y avisa si falta un sensor o una lectura. |
| Selector de fotografía | Cámara o galería para el perfil, las comunidades, los servicios y la llegada a una reserva. |
| Carrusel de fotos | Varias fotografías por servicio, con la primera como portada. |
| Notificaciones | Lista de avisos dentro de la aplicación y notificaciones del sistema cuando el permiso está concedido. |

Los permisos de ubicación, cámara y notificaciones se solicitan al entrar a la función que los necesita y la aplicación sigue disponible si se deniegan. El detalle está en la sección 20 del [diagrama de clases](Diagrama-de-clases).
