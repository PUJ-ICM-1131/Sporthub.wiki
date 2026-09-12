# Alcance y reglas del negocio

Esta página recoge las decisiones acordadas para SportHub y sirve de base para actualizar los casos de uso, las historias y los diagramas.

## Funcionalidades del proyecto

| Área | Alcance |
|---|---|
| Cuentas | Registro, inicio de sesión y perfil por rol; cuentas independientes |
| Catálogo | Búsqueda y filtros; detalle, fotos, ubicación, precios, reseñas y disponibilidad |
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

### Reservas y horarios

- El deportista puede tener varias reservas, siempre que no se superpongan sus horarios.
- El flujo acordado es: **solicitar reserva → aceptación del establecimiento → pago simulado → confirmación final**.
- La solicitud expresa la intención del deportista y la aceptación del establecimiento completa el acuerdo previo al pago.
- La disponibilidad del recurso y los cupos de las clases deben respetarse; los detalles de bloqueo temporal y concurrencia se definirán al modelar los casos de uso.
- Una solicitud rechazada no debe continuar a pago.

### Condiciones, cancelación y devolución

- Cada establecimiento configura el plazo de cancelación, el porcentaje de devolución y si permite transferencias, además de otras condiciones particulares.
- Las condiciones se muestran antes de confirmar y pagar.
- El pago se representa mediante una pasarela de demostración con selección de medio e ingreso de datos ficticios. Los medios concretos se definirán en el diseño de pantallas.
- Los reembolsos son simulados y dependen de las condiciones aplicables.
- La aplicación notifica que el establecimiento realizó el reembolso al medio de origen.
- La demostración no requiere credenciales financieras ni transacciones reales.

### Transferencias

- El propietario publica una reserva transferible para que otra persona pueda tomarla.
- La operación requiere aceptación del destinatario y aprobación del establecimiento, conforme a sus condiciones.
- Se simula el pago del destinatario y la devolución correspondiente al propietario original.
- La publicación por sí sola no representa una transferencia completada.
- Al detallar los casos de uso se especificarán el orden de aprobación y pago, el cambio de titular y el tratamiento de rechazos, vencimientos o fallos simulados.

### Chat y comunidades

- Los deportistas pueden conversar entre sí para coordinar actividades.
- Cualquier deportista puede crear una comunidad privada y administrar invitaciones e integrantes.
- La comunicación con establecimientos se orienta a ayuda e información sobre sus servicios.

## Uso previsto del teléfono

| Recurso | Experiencia prevista |
|---|---|
| Mapas y ubicación | Consultar el establecimiento y la ruta para llegar |
| Ubicación y check-in | Registrar la llegada según cercanía |
| Sensores de orientación | Brújula hacia el establecimiento |
| Cámara y galería | Foto de perfil, imágenes de establecimientos y fotografía de check-in |
| Contactos | Invitar personas a participar en actividades o comunidades |
| Notificaciones | Informar cambios de reservas, transferencias y reembolsos |

Se solicitarán los permisos correspondientes cuando se necesiten. Las pantallas deben contemplar permisos denegados y recursos no disponibles. En esta entrega se diseña la experiencia; la integración real de hardware y servicios se verificará contra el enunciado completo del curso en la etapa correspondiente.

## Qué se demuestra en la entrega 1

Prototipos y pantallas Android con navegación para los casos de uso del alcance acordado, incluyendo los tres roles. Autenticación, backend, pagos y reembolsos se representan mediante mocks y datos ficticios. No se exige aquí una infraestructura productiva.

## Ampliaciones futuras

- Marcador de partidos de pádel y tenis e historial de resultados.
- Creación y gestión de torneos.

La modularidad debe facilitar estas ampliaciones. No forman parte de los flujos actuales que se deben prototipar.

## Detalles para la siguiente etapa

Al preparar los casos de uso se precisarán plazos de pago, reserva temporal de horarios, capacidad de clases, secuencia de transferencias y condiciones adicionales de los establecimientos. Estos detalles no se presentan como decisiones ya aprobadas.
