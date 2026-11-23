# Arquitectura de SportHub

## Responsabilidades

| Capa | Responsabilidad |
|---|---|
| Interfaz Android | Kotlin, Jetpack Compose y Material 3 con Navigation 3 y ViewModel; pantallas por rol, navegación, formularios, estados y permisos contextuales |
| Aplicación | Coordinar los siete servicios definidos en el [diagrama de clases](Diagrama-de-clases); en el código los cumplen objetos del paquete `domain` (por ejemplo `Autenticacion`, `Cuentas`, `Reservas` y `Comunidades`) y los ViewModel de las pantallas |
| Dominio | Cuentas, catálogo, solicitudes, reservas, pagos, transferencias, comunidades e interacción |
| Datos en la nube | Paquete `data`: escrituras atómicas y transacciones (`Nube`), escucha en tiempo real por rol (`Sincronizacion`), conversión modelo-documento (`Mapeos`), fotografías compartidas (`FotosRemotas`) y encuentros con posición en vivo (`Encuentros`) sobre Cloud Firestore |
| Adaptadores | Firebase Authentication y Cloud Firestore para identidad y datos compartidos; Mapbox (mapas y Directions API), ubicación del dispositivo, sensores, cámara, Photo Picker y contactos para los recursos móviles; la pasarela de pago sigue simulada |

La interfaz no determina por sí sola la elegibilidad: aprobación y pago vuelven a comprobar vigencia, cruces y cupos. Las operaciones con resultado exitoso se procesan una sola vez. Las condiciones se conservan desde la solicitud.

## Integraciones

`ProveedorAutenticacion`, `PasarelaPago` y `RecursosMoviles` aíslan los recursos externos. En Android, el adaptador de mapas debe utilizar origen y destino; el marcador abre un teléfono sin llamar automáticamente. La captura y ubicación requieren permisos cuando correspondan. Denegar un permiso conserva las alternativas del recorrido.

## Evolución

Marcador y torneos podrán añadirse como módulos asociados al catálogo o las reservas sin cambiar el rol de las cuentas ni mezclar sus estados con los de pago. Para la segunda entrega se eligieron Firebase (Authentication y Firestore) y Mapbox; en la entrega final todos los datos pasaron a Firestore. Con el plan Blaze, la lógica de pagos y la emisión de avisos podrían moverse a Cloud Functions y las notificaciones a Firebase Cloud Messaging. Los cuatro integrantes de Sportec participan como desarrolladores.

## Implementación Android

| Paquete | Contenido |
|---|---|
| `data` | Capa de nube: `Nube`, `Sincronizacion`, `Mapeos`, `FotosRemotas`, `Encuentros` y `Semilla` (carga inicial del catálogo). |
| `domain` | Modelos y reglas: cuentas, autenticación, negocios, reservas, pagos, transferencias, comunidades, notificaciones, ubicación, trayectos y `AccesoEncuentros`. Los almacenes exponen `StateFlow` y leen y escriben en Firestore. |
| `navigation` | Rutas de Navigation 3 y navegación por rol. |
| `ui` | `SesionViewModel`, componentes compartidos y pantallas organizadas por rol (`acceso`, `deportista`, `establecimiento`, `admin`, `comun`). |
| `utils` | Adaptadores de dispositivo y servicios: `RastreadorUbicacion`, `SensoresBrujula`, `FotosLocales`, `DireccionesMapbox`, `Agenda` (contactos), `LogicaEncuentro`, cálculos geográficos y validaciones. |

Dependencias principales: Mapbox Maps 11.33.0, Google Play Services Location 21.4.0, Ktor 3.5.2 para la Directions API, Firebase BoM 35.0.2 (Authentication y Firestore), Coil 3.4.0, Navigation 3 1.1.7 y Accompanist Permissions 0.37.3. La aplicación requiere Android 8.0 (API 26) o superior.

Las reglas de acceso están en `firestore.rules` y se prueban en el emulador (`tools/reglas`).

Las clases del código y su relación con el modelo conceptual se documentan en las secciones 20 (segunda entrega) y 21 (entrega final) del [diagrama de clases](Diagrama-de-clases).
