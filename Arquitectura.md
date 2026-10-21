# Arquitectura de SportHub

## Responsabilidades

| Capa | Responsabilidad |
|---|---|
| Interfaz Android | Kotlin, Jetpack Compose y Material 3 con Navigation 3 y ViewModel; pantallas por rol, navegación, formularios, estados y permisos contextuales |
| Aplicación | Coordinar los siete servicios definidos en el [diagrama de clases](Diagrama-de-clases); en el código los cumplen objetos del paquete `domain` (por ejemplo `Autenticacion`, `Cuentas`, `Reservas` y `Comunidades`) y los ViewModel de las pantallas |
| Dominio | Cuentas, catálogo, solicitudes, reservas, pagos, transferencias, comunidades e interacción |
| Adaptadores | Firebase Authentication y Cloud Firestore para identidad y perfiles; Mapbox, ubicación del dispositivo, sensores, cámara y Photo Picker para los recursos móviles; la pasarela de pago sigue simulada |

La interfaz no determina por sí sola la elegibilidad: aprobación y pago vuelven a comprobar vigencia, cruces y cupos. Las operaciones con resultado exitoso se procesan una sola vez. Las condiciones se conservan desde la solicitud.

## Integraciones

`ProveedorAutenticacion`, `PasarelaPago` y `RecursosMoviles` aíslan los recursos externos. En Android, el adaptador de mapas debe utilizar origen y destino; el marcador abre un teléfono sin llamar automáticamente. La captura y ubicación requieren permisos cuando correspondan. Denegar un permiso conserva las alternativas del recorrido.

## Evolución

Marcador y torneos podrán añadirse como módulos asociados al catálogo o las reservas sin cambiar el rol de las cuentas ni mezclar sus estados con los de pago. Para la segunda entrega se eligieron Firebase (Authentication y Firestore) y Mapbox. Los tres integrantes de Sportec participan como desarrolladores.

## Implementación Android

| Paquete | Contenido |
|---|---|
| `domain` | Modelos y reglas: cuentas, autenticación, negocios, reservas, pagos, transferencias, comunidades, notificaciones, ubicación y trayectos. |
| `navigation` | Rutas de Navigation 3 y navegación por rol. |
| `ui` | `SesionViewModel`, componentes compartidos y pantallas organizadas por rol (`acceso`, `deportista`, `establecimiento`, `admin`, `comun`). |
| `utils` | Adaptadores de dispositivo y servicios: `RastreadorUbicacion`, `SensoresBrujula`, `FotosLocales`, `DireccionesMapbox`, cálculos geográficos y validaciones. |

Dependencias principales: Mapbox Maps 11.33.0, Google Play Services Location 21.4.0, Ktor 3.5.2 para la Directions API, Firebase BoM 35.0.2 (Authentication y Firestore), Coil 3.4.0, Navigation 3 1.1.7 y Accompanist Permissions 0.37.3. La aplicación requiere Android 8.0 (API 26) o superior.

Las clases del código y su relación con el modelo conceptual se documentan en la sección 20 del [diagrama de clases](Diagrama-de-clases).
