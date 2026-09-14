# Especificación del producto · SportHub

SportHub conecta a adultos de 18 años en adelante con actividades deportivas y de bienestar. Inicia en Bogotá y organiza la oferta por ciudad y ubicación para poder extenderse. El equipo Sportec está integrado por Diego Fernando Zabala, Juan Carlos Santamaria y Diego Alejandro Negro, todos desarrolladores.

## Objetivo y alcance

La aplicación permite descubrir servicios, solicitar espacios completos o un cupo en clases, pagar de forma simulada, cancelar, transferir reservas, conversar y participar en comunidades privadas. Cada cuenta pertenece a un rol fijo: deportista, establecimiento o administrador. La oferta comprende las doce categorías de [Presentación](Presentación). Marcador y torneos son ampliaciones futuras.

## Requisitos funcionales

La especificación comprobable está formada por las [57 historias y 227 criterios de aceptación](Historias-de-usuario). Sus identificadores estables evitan mantener versiones distintas de un mismo requisito. [Alcance y reglas](Alcance-y-reglas) define las reglas transversales.

| Proceso | Resultado requerido |
|---|---|
| Descubrimiento | Filtros combinados y disponibilidad; lista y mapa comparten origen y radio opcional |
| Reserva | Solicitud por llegada, aprobación del negocio y plazo de pago; ningún pago desde el inicio |
| Cancelación | Elegibilidad y devolución según la versión aceptada de condiciones |
| Transferencia | Publicación, interesados por llegada, aprobación y pago antes de cambiar titular |
| Comunidad | Acceso privado por membresía e invitación; sucesor debe aceptar antes de la salida del administrador |
| Cierre y reseña | Fin del horario y cierre del negocio son distintos; check-in y fotografía no obligatorios |
| Moderación | Decisión motivada y trazable; reportar no sanciona automáticamente |

## Criterio de aceptación de la entrega

La wiki presenta propuesta, historias, modelo UML y prototipo. La entrega del curso también exige navegación en Android con autenticación y backend simulados. La verificación del diseño (documentación de trabajo local) distingue evidencia del prototipo de integración Android. La presentación se realiza en un máximo de diez minutos y puede apoyarse directamente en esta wiki.
