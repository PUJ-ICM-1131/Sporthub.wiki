# Modelo de datos de SportHub

El modelo conceptual vigente se describe en el [diagrama de clases](Diagrama-de-clases), con 38 clases de dominio y valores. No se impone todavía un esquema SQL. Sus asociaciones, multiplicidades e invariantes son la fuente para diseñar la persistencia.

| Agregado o proceso | Información que debe conservarse |
|---|---|
| Identidad | Identificador de cuenta, `firebaseUid` y rol fijo; negocio y validación separados de la persona que opera |
| Catálogo | Actividad, modalidad, ubicación, horarios, capacidad y versiones de condiciones |
| Solicitud | Usuario, horario, orden de llegada, estado, aceptación, vencimiento y condiciones aceptadas |
| Reserva | Titular vigente, horario, pago que la adquirió, cancelación y cierre explícito |
| Pago y reembolso | Orden, intentos, estado, medio enmascarado, origen, importe y trazabilidad de resultado |
| Transferencia | Publicación, titular original, interesados ordenados, turno aprobado y adquisición exitosa |
| Comunidad | Creador histórico, administrador actual, membresías, invitaciones y aceptación de sucesión |
| Interacción | Conversaciones, mensajes, reseñas, avisos y reportes con su resolución |

`FiltroBusqueda` es un valor de consulta, no una tabla obligatoria. `Ubicacion` y `Dinero` representan valores con unidades explícitas. Salir de una comunidad no elimina sus mensajes; transferir no elimina la evidencia del pago anterior. No deben persistirse datos completos de una tarjeta ni credenciales financieras reales.

La persistencia debe respetar las reglas de las historias de usuario y preservar la consistencia de cupos, reservas, pagos y transferencias ante operaciones concurrentes.

## Persistencia en la segunda entrega

El perfil de cada cuenta se guarda en Cloud Firestore, en la colección `usuarios`, con el UID de Firebase Authentication como identificador del documento.

| Campo | Contenido |
|---|---|
| `nombre`, `email`, `telefono` | Datos de contacto; el teléfono es opcional. |
| `rol` | `DEPORTISTA`, `ESTABLECIMIENTO` o `ADMINISTRADOR`. |
| `negocioId` | Solo en cuentas de establecimiento. |
| `activa` | Si es falso, la cuenta no puede iniciar sesión. |
| `creadoEn` | Hora del servidor al registrar. |

No se guarda ninguna contraseña en Firestore. Las reglas permiten crear únicamente perfiles de deportista o establecimiento, y editar solo el propio sin cambiar el rol ni el estado; el administrador se crea desde la consola de Firebase.

Las fotografías no forman parte de ese documento: se copian al almacenamiento privado de la aplicación y su referencia se conserva en el dispositivo por tipo e identificador (cuenta, comunidad, servicio y reserva). El resto de la información del dominio se simula en memoria durante esta entrega.
