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

## Persistencia en la entrega final

Todos los datos del dominio se guardan en Cloud Firestore. Cada colección se escucha en tiempo real y solo en la parte que el rol de la cuenta puede leer (`data/Sincronizacion.kt`). La conversión entre el modelo y los documentos es explícita, sin reflexión (`data/Mapeos.kt`), y el acceso lo controla `firestore.rules`.

| Colección | Id del documento | Contenido y reglas principales |
|---|---|---|
| `usuarios` | UID de Firebase Authentication | `nombre`, `email`, `telefono`, `foto`, `rol`, `negocioId`, `activa`, `creadoEn`. Del propio perfil solo se editan `nombre`, `telefono` y `foto`; el rol, el estado y el negocio quedan fijos. |
| `negocios` | `b1`, `b2`… | Establecimientos y su estado de validación. |
| `actividades` | `a…` | Servicios del catálogo; `fotos` guarda referencias `fr:…` (hasta 8, la primera es la portada). |
| `solicitudes`, `reservas`, `pagos`, `reembolsos` | Deterministas donde importa (`r{solicitudId}`, `p{solicitudId}`) | Llevan `negocioId` para que el establecimiento consulte y para las reglas. |
| `ocupacion` | `{actividadId}_{fecha}_{hora}` | Contador `n` de cupos ocupados por hora; las reglas impiden que supere la capacidad. |
| `transferencias` | UUID | Campo `version` para detectar cambios concurrentes y `postulantesUids` para consultar «en las que participo». |
| `autorizacionesTransferencia` | Id de la transferencia | Permiso que emite el establecimiento al aprobar (comprador, reserva, monto y plazo); sin él no se puede cambiar el titular de la reserva. |
| `chats/{id}` y `chats/{id}/mensajes/{id}` | Chat individual: `uidMenor_uidMayor`; chat de comunidad: id de la comunidad | El id determinista evita chats duplicados. |
| `comunidades`, `invitaciones` | Invitación: `{comunidadId}_{invitadoId}` | Aceptar una invitación es una transacción. |
| `resenas` | Id de la reserva | Una sola reseña por reserva. |
| `notificaciones` | UUID | `usuarioId` (destinatario), `autorId`, `titulo`, `texto`, `ruta`, `argumento`, `leida`, `creadaEn`. |
| `reportes` | UUID | Los lee el administrador. |
| `fotos` | Hash SHA-256 del contenido | Imagen comprimida (menos de 700 KB). Fotos de servicios, comunidades y perfil, legibles con sesión iniciada. |
| `fotosPrivadas` | Hash del contenido y de la reserva | Foto de llegada: solo la leen el titular de la reserva y el establecimiento. |
| `encuentros/{e_<origenId>}` | `e_` + id del chat o de la comunidad | Estado (`ABIERTO` o `FINALIZADO`), creador, punto de reunión y sesión vigente. |
| `encuentros/{id}/sesiones/{sesion}/posiciones/{uid}` | UID del participante | Latitud, longitud, precisión y hora del servidor. Existe solo mientras esa persona comparte; solo ella lo escribe y lo borra. Se permite `get` pero no `list`. |

No se guarda ninguna contraseña ni dato financiero real. Las fotografías se copian además al almacenamiento privado de la aplicación como caché local. El administrador se crea desde la consola de Firebase. La explicación de las operaciones concurrentes está en [Entrega final](Entrega-final).
