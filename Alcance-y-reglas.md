# Alcance y reglas del negocio

Esta página recoge las decisiones acordadas para SportHub y sirve de base para actualizar los casos de uso, las historias y los diagramas.

## Funcionalidades del proyecto

| Área | Alcance |
|---|---|
| Cuentas | Registro, inicio de sesión y perfil por rol; cuentas independientes |
| Catálogo | Búsqueda por ciudad, fecha, hora, categoría, precio, calificación y radio de 3, 5, 10 o 20 km o sin límite; detalle, fotos, ubicación, precios, reseñas y disponibilidad |
| Reservas | Espacios completos y cupos; solicitud, aceptación, pago simulado e historial |
| Cancelaciones | Aplicación de condiciones del establecimiento y devolución simulada cuando corresponda |
| Transferencias | Publicación de una reserva, aceptación del interesado y aprobación del establecimiento |
| Comunicación | Chat entre deportistas y atención con establecimientos |
| Comunidades | Grupos privados creados por deportistas, con invitaciones e integrantes administrados por el creador |
| Establecimientos | Gestión de servicios, fotografías, horarios, capacidad, condiciones y solicitudes |
| Administración | Validación de establecimientos, moderación y gestión de reportes |
| Experiencia móvil | Mapas y rutas, ubicación y check-in, brújula, cámara, galería, contactos y notificaciones |

## Reglas acordadas

### Cuentas y validación

- Cada cuenta pertenece a un único rol: deportista, establecimiento o administrador.
- Una cuenta de deportista no publica establecimientos; se necesita una cuenta de establecimiento independiente.
- El establecimiento debe validarse antes de publicar su oferta.
- Se contemplan dos vías: revisión del administrador o consulta simulada del NIT y otros datos del negocio. La consulta de demostración no constituye una verificación legal real.

### Reservas, fila y plazo de pago

- El deportista puede tener varias reservas sin superposición; se permiten horarios consecutivos. Los cruces se revisan también al aceptar una solicitud. Cada deportista reserva un cupo por clase.
- Las solicitudes para un espacio y horario se ordenan por llegada; se respeta la capacidad de las clases.
- El establecimiento acepta al solicitante con prioridad. Solo entonces comienza el plazo de pago que configura el propio establecimiento.
- Durante ese plazo, el espacio o cupo queda apartado para ese solicitante. No se permite pagar desde el inicio de la actividad; el límite efectivo de pago no puede superar ese inicio.
- El pago simulado exitoso dentro del plazo confirma la reserva y genera aviso al deportista y al establecimiento.
- Si no paga a tiempo, su solicitud vence. La fila avanza automáticamente y se informa al establecimiento quién perdió el turno y quién sigue. El retiro, rechazo o incompatibilidad del solicitante también da paso al siguiente, con aviso al afectado.
- El establecimiento debe aceptar a ese nuevo solicitante antes de habilitar su pago y comenzar un nuevo plazo.
- Una notificación de avance no equivale a una aceptación del establecimiento. Una solicitud rechazada no permite pagar.
- Los avisos acompañan cada transición; el detalle de la solicitud conserva su estado actual.

### Finalización de actividades

- Cada reserva define una hora de inicio y una de finalización; la duración depende del servicio.
- Al alcanzar la hora final se informa que terminó el tiempo reservado.
- Se distingue el fin del horario de la confirmación de cierre realizada por el establecimiento.
- El establecimiento puede enviar un aviso de salida si el deportista sigue ocupando el espacio. Esto no extiende automáticamente la reserva.
- El cierre no requiere confirmación del deportista. Una reserva cerrada permite reseñar; el check-in y la fotografía son recomendados, no obligatorios para hacerlo.

### Condiciones, cancelación y devolución

- Cada establecimiento configura el plazo máximo de pago, el plazo de cancelación, el porcentaje y plazo de devolución y si permite transferencias, además de otras condiciones particulares.
- Las condiciones se muestran antes de confirmar y pagar y se conservan desde la solicitud. Los cambios posteriores del establecimiento no alteran esa versión; importe y plazo de devolución se calculan con ella, también en transferencias.
- El pago se representa mediante una pasarela de demostración con selección de medio e ingreso de datos ficticios. Se incluyen tarjeta, transferencia bancaria y billetera digital ficticias.
- Los reembolsos son simulados y dependen de las condiciones aplicables.
- La aplicación notifica que el establecimiento realizó el reembolso al medio de origen.
- La demostración no requiere credenciales financieras ni transacciones reales.

### Transferencias

- El propietario publica una reserva transferible para que otra persona pueda tomarla.
- La operación requiere aceptación del destinatario y aprobación del establecimiento, conforme a sus condiciones.
- Se simula el pago del destinatario y la devolución correspondiente al propietario original.
- La publicación por sí sola no representa una transferencia completada.
- Los interesados se atienden por llegada. El establecimiento aprueba a uno e inicia su plazo de pago; el cambio de titular ocurre solo tras pago exitoso. Si vence, el siguiente necesita nueva aprobación. Un fallo sin vencimiento permite reintentar; el titular original se conserva hasta completar la transferencia.

### Chat y comunidades

- Los deportistas pueden conversar entre sí para coordinar actividades. Una publicación de transferencia permite contactar a quien la publicó y conservar el chat; una reserva privada ocupada no revela por sí sola a su titular.
- Cualquier deportista puede crear una comunidad privada y administrar invitaciones e integrantes. Antes de salir, el creador debe asignar un sucesor que acepte la administración.
- La comunicación con establecimientos se orienta a ayuda e información sobre sus servicios.

## Uso previsto del teléfono

| Recurso | Experiencia prevista |
|---|---|
| Mapas y ubicación | Buscar desde ubicación autorizada o punto manual, filtrar por radio, consultar destino y ruta |
| Ubicación y check-in | Registrar la llegada según cercanía |
| Sensores de orientación | Brújula hacia el establecimiento |
| Cámara y galería | Foto de perfil, imágenes de establecimientos y fotografía de check-in |
| Marcador telefónico | Abrir el número del negocio para que el usuario decida si llama |
| Contactos | Invitar personas a participar en actividades o comunidades |
| Notificaciones | Informar cambios de reservas, transferencias y reembolsos |

Se solicitarán los permisos correspondientes cuando se necesiten. Las pantallas deben contemplar permisos denegados y recursos no disponibles. En esta entrega se diseña la experiencia; la integración real de hardware y servicios se verificará contra el enunciado completo del curso en la etapa correspondiente.

## Qué se demuestra en la entrega 1

Prototipos y pantallas Android con navegación para los casos de uso del alcance acordado, incluyendo los tres roles. Autenticación, backend, pagos y reembolsos se representan mediante mocks y datos ficticios. No se exige aquí una infraestructura productiva.

## Ampliaciones futuras

- Marcador de partidos de pádel y tenis e historial de resultados.
- Creación y gestión de torneos.

La modularidad debe facilitar estas ampliaciones. No forman parte de los flujos actuales que se deben prototipar.

## Historias de usuario revisadas

Las [57 historias de usuario](Historias-de-usuario) contienen 227 criterios de aceptación y detallan flujos, alternativas, resultados y demostración mediante mocks.

La revisión documental incorporó las decisiones de fila, transferencias, sucesión de comunidades y devoluciones. La sección 5 distingue esos acuerdos de los criterios de diseño que concretan esta versión. Las historias están preparadas para entrega y exposición como especificación; su implementación y prueba en Android siguen pendientes.
