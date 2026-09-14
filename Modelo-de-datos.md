# Modelo de datos de SportHub

El modelo conceptual vigente se describe en el [diagrama de clases](Diagrama-de-clases), con 39 clases de dominio y valores. No se impone todavía un esquema SQL. Sus asociaciones, multiplicidades e invariantes son la fuente para diseñar la persistencia.

| Agregado o proceso | Información que debe conservarse |
|---|---|
| Identidad | Identificador de cuenta y rol fijo; negocio y validación separados de la persona que opera |
| Catálogo | Actividad, modalidad, ubicación, horarios, capacidad y versiones de condiciones |
| Solicitud | Usuario, horario, orden de llegada, estado, aceptación, vencimiento y condiciones aceptadas |
| Reserva | Titular vigente, horario, pago que la adquirió, cancelación y cierre explícito |
| Pago y reembolso | Orden, intentos, estado, medio enmascarado, origen, importe y trazabilidad de resultado |
| Transferencia | Publicación, titular original, interesados ordenados, turno aprobado y adquisición exitosa |
| Comunidad | Creador histórico, administrador actual, membresías, invitaciones y aceptación de sucesión |
| Interacción | Conversaciones, mensajes, reseñas, avisos y reportes con su resolución |

`FiltroBusqueda` es un valor de consulta, no una tabla obligatoria. `Ubicacion` y `Dinero` representan valores con unidades explícitas. Salir de una comunidad no elimina sus mensajes; transferir no elimina la evidencia del pago anterior. No deben persistirse datos completos de una tarjeta ni credenciales financieras reales.

La conformidad del prototipo con las historias se documenta en Verificación final (documentación de trabajo local). El almacenamiento real y las transacciones concurrentes se validarán con la implementación del backend.
