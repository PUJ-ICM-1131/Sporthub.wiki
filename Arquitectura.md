# Arquitectura de SportHub

## Responsabilidades

| Capa | Responsabilidad |
|---|---|
| Interfaz Android | Kotlin, Jetpack Compose y Material 3; pantallas por rol, navegación, formularios, estados y permisos contextuales |
| Aplicación | Coordinar los siete servicios definidos en el [diagrama de clases](Diagrama-de-clases) |
| Dominio | Cuentas, catálogo, solicitudes, reservas, pagos, transferencias, comunidades e interacción |
| Adaptadores | Implementar los contratos de autenticación, pasarela y recursos móviles con mocks durante diseño |

La interfaz no determina por sí sola la elegibilidad: aprobación y pago vuelven a comprobar vigencia, cruces y cupos. Las operaciones con resultado exitoso se procesan una sola vez. Las condiciones se conservan desde la solicitud.

## Integraciones

`ProveedorAutenticacion`, `PasarelaPago` y `RecursosMoviles` aíslan los recursos externos. En Android, el adaptador de mapas debe utilizar origen y destino; el marcador abre un teléfono sin llamar automáticamente. La captura y ubicación requieren permisos cuando correspondan. Denegar un permiso conserva las alternativas del recorrido.

## Evolución

Marcador y torneos podrán añadirse como módulos asociados al catálogo o las reservas sin cambiar el rol de las cuentas ni mezclar sus estados con los de pago. La elección de servidor y almacenamiento se realizará durante implementación. Los tres integrantes de Sportec participan como desarrolladores.
