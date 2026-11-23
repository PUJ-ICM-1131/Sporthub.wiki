# Diagrama de clases · SportHub

**Versión:** 1.4 · Modelo conceptual de las 57 historias, actualizado con la implementación Android de la entrega final (rama `develop`, commit `8fddf86`).

**Equipo:** Sportec. **Nivel:** dominio y responsabilidades de aplicación; modelo conceptual independiente del esquema de almacenamiento y del código de interfaz.

## 1. Resultado del análisis

El modelo representa usuarios, actividades, solicitudes, reservas, horarios y comunicación. Distingue la fila de solicitudes, los plazos de pago, los reintentos, las transferencias y las comunidades privadas.

El modelo contiene **38 clases de dominio y objetos de valor**, más una vista separada con **7 servicios de aplicación y 3 interfaces externas**. Estas clases no equivalen a pantallas ni a tablas obligatorias. Se publica el diagrama de clases completo, cuatro vistas de módulo con la implementación Android de la segunda entrega (sección 20) y dos vistas de la entrega final multiusuario (sección 21). Los servicios de aplicación se explican en el texto.

La revisión traza las **57 historias** a clases o servicios. No se agrega marcador ni torneos. Las decisiones de estructura UML son propuestas de diseño derivadas de los requisitos, no decisiones nuevas sobre quién puede reservar, pagar o recibir devoluciones.

## 2. Diagrama de clases completo

![Diagrama de clases completo de SportHub](https://raw.githubusercontent.com/wiki/PUJ-ICM-1131/Sporthub/diagramas/SportHub-Clases.png)


La imagen presenta el diagrama de clases del proyecto; el bloque verde al final reúne las clases de la implementación Android. Su código fuente editable está en `diagramas/SportHub-Clases.puml`. Las secciones siguientes describen las entidades, relaciones, estados y responsabilidades del modelo.

## 3. Decisiones de modelado

- Usuario abstracto y tres especializaciones excluyentes. Conserva `id` y añade `firebaseUid`, único, que lo vincula con Firebase Authentication.
- Se retira RecuperacionAcceso: Firebase envía el correo de recuperación y el modelo no conserva tokens.
- ActividadReservable admite hasta 8 fotografías ordenadas (la primera es la portada) y ComunidadPrivada una foto opcional.
- CuentaEstablecimiento administra un Establecimiento; no se gestionan varias sedes en esta versión.
- Clase abstracta con EspacioDeportivo y ClaseGrupal.
- ClaseGrupal distingue cupos; Categoria distingue deporte/bienestar.
- SolicitudReserva separada de Reserva confirmada.
- HorarioReservable con capacidad y disponibilidad calculada.
- OrdenPago, IntentoPago y adquisición vigente de Reserva.
- PublicacionTransferencia y SolicitudTransferencia con estados.
- CondicionesReserva inmutable conservada desde la solicitud.
- Reembolso con estado, pago de origen, causa, importe y plazo.
- Tipos de chat, ComunidadPrivada, Membresia, InvitacionComunidad y SucesionComunidad.
- Resena por Reserva cerrada y RespuestaResena opcional.
- Estado, acción, justificación, administrador y fecha.
- Se excluyen; futura ampliación desde Reserva.

La composición de mensajes dentro de una conversación se conserva, permitiendo **cero mensajes** al crear el canal. Las asociaciones históricas de cuentas, pagos y reservas no se dibujan como composición: eliminar una ficha no debería borrar la trazabilidad financiera.

## 4. Nivel del modelo y criterios de selección

### Entidad, valor y servicio

- **Entidad:** identidad y ciclo de vida relevante, como Reserva o Membresia.
- **Objeto de valor:** datos comparados por contenido, como Dinero o Ubicacion. Sus copias no comparten identidad entre negocio y check-in.
- **Servicio de aplicación:** coordina varios objetos o permisos, como aceptar una reserva sin producir cruces.
- **Interfaz externa:** permite sustituir autenticación, pagos o recursos del teléfono. Hoy la autenticación usa Firebase y los pagos son mocks.

No se crea una clase por historia. Buscar, filtrar o cerrar sesión son operaciones; un sensor o una ruta no se convierten automáticamente en tablas. Tampoco se agregan Activity, Fragment, ViewModel o adaptadores al dominio: la implementación Android se documenta aparte, en la sección 20.

### Herencia y rol único

Usuario es abstracto y su especialización es **completa y excluyente**: una instancia concreta es exactamente uno de los tres subtipos. No se añade un rol mutable que contradiga el subtipo. Un ser humano puede registrar las cuentas independientes permitidas, pero una cuenta no cambia de deportista a establecimiento.

Una futura persistencia podría usar una tabla con discriminador; eso no cambia la restricción. No se exige una tabla por subclase.

### Atributos y operaciones

Se incluyen datos que sostienen decisiones de negocio, no getters/setters ni transporte. Las operaciones se muestran por responsabilidad y no son firmas Kotlin compilables. `Instant`, `Duration`, `Decimal`, `UUID` y `URI` son tipos conceptuales. `[0..1]` expresa multiplicidad opcional; `[0..*]`, una colección que puede estar vacía. Todas las operaciones indican los tipos de sus parámetros y su retorno. `void` se usa como convención de ausencia de valor de retorno. `Dinero` incluye importe decimal y moneda, sin `double`.

Las credenciales se resuelven por ProveedorAutenticacion, implementado con Firebase Authentication; la recuperación de acceso la envía Firebase por correo y el modelo no conserva contraseñas ni tokens. Los pagos contienen información ficticia enmascarada y referencias de demostración.

### Lectura de la notación UML

| Símbolo o forma | Significado en este modelo |
|---|---|
| `- telefono: String [0..1]` | Atributo privado; puede no tener valor |
| `+ esMayorDeEdad(fecha: LocalDate): Boolean` | Operación pública, parámetro tipado y resultado lógico |
| `+ cerrar(ahora: Instant): void` | Operación que modifica estado y no devuelve un valor |
| `URI [0..*]` | Colección de cero o más direcciones de recursos |
| Nombre de clase en cursiva / `abstract class` | Clase abstracta: requiere un subtipo concreto |
| Triángulo vacío con línea continua | Generalización; apunta a la clase más general |
| Línea continua entre clases | Asociación; sus extremos indican multiplicidades |
| Rombo negro | Composición; se sitúa en el propietario del componente |
| Flecha discontinua | Dependencia entre servicio y contrato u objeto utilizado |
| `interface` | Contrato externo; su implementación puede ser un mock |
| `{xor}` y notas de invariantes | Restricciones adicionales que las multiplicidades no expresan por sí solas |

`<<valor>>` y `<<servicio>>` son etiquetas de clasificación del proyecto; no se declara un perfil UML formal. Las enumeraciones definen conjuntos finitos de valores. No debe interpretarse cada asociación como una clave foránea ni cada operación como un endpoint.

Las firmas describen responsabilidades de diseño. Los servicios validan el actor autenticado y sus permisos, incluso cuando no se repite el actor como parámetro. Recibir un objeto de dominio no autoriza a guardar sin validación datos enviados desde una pantalla. Los retornos representan el caso exitoso; el tratamiento técnico de errores, DTO, sesión y concurrencia se concretará en la implementación.

### Validación explícita del check-in

La operación corregida es:

```text
permite(inicioActividad: Instant, instante: Instant, distanciaMetros: Decimal): Boolean
```

El servicio obtiene el inicio de `Reserva → HorarioReservable`, el instante actual y la distancia entre la ubicación del negocio y la posición obtenida con permiso. La configuración evalúa:

```text
inicioVentana = inicioActividad - minutosAntesInicio
finVentana = inicioActividad + minutosDespuesInicio
permite = inicioVentana <= instante <= finVentana
          y 0 <= distanciaMetros <= radioMetros
```

Los minutos se convierten a duración antes de operar con instantes. Radio y márgenes deben ser no negativos. Los extremos inclusivos son una convención de diseño explícita para esta validación; no cambian el intervalo semiabierto utilizado para detectar cruces de reservas. El establecimiento configura los valores. El servicio comprueba además la titularidad y elegibilidad de la reserva y que no exista ya un check-in. Si falta permiso o una ubicación utilizable, no se inventa una posición: se informa al usuario y no se registra la llegada. El check-in y la fotografía siguen siendo recomendados y opcionales; no bloquean una reseña elegible.

## 5. Reservas, horarios y fila

### Solicitud no equivale a reserva

Una solicitud puede esperar, rechazarse, retirarse o vencer sin producir una reserva. Por eso SolicitudReserva origina **0..1 Reserva**. Cada Reserva tiene exactamente una solicitud de origen, incluso después de transferirse.

La fila se obtiene ordenando solicitudes elegibles por `ordenLlegada` dentro del horario. No se almacena otra clase Cola con una lista que pueda quedar desactualizada. El consecutivo debe ser determinista para solicitudes con la misma fecha; la posición se calcula, no se almacena como atributo mutable.

### Capacidad y recursos

EspacioDeportivo es una unidad física exclusiva y su horario tiene capacidad 1. ClaseGrupal ofrece un cupo por deportista y capacidad mayor o igual a 1. La capacidad disponible es:

`capacidad - reservas confirmadas no canceladas - solicitudes con apartado vigente`.

Transferir no resta otro cupo del recurso: transfiere uno ya reservado. Sí se comprueba el horario del destinatario y se aparta en su agenda mientras tiene el turno aceptado. Una solicitud pendiente no aparta un recurso por sí sola.

Además de revisar un mismo ID de horario, se comparan intervalos del mismo espacio para impedir ofrecer 14–16 y 15–17 como recursos independientes. Se usa `inicioA < finB && inicioB < finA`; 14–16 y 16–18 no se cruzan.

### Aceptación, pago y vencimiento

Aceptar guarda actor, instante y límite: `min(aceptadaEn + plazoPago, horario.inicio)`. El usuario ve ese mismo límite. No depende de cuándo lee el aviso. Al alcanzar el límite no se acepta pago ni se habilita un turno cuyo inicio ya pasó.

Vencimiento o retiro libera el apartado y propone al siguiente; no lo acepta automáticamente. Una clase puede tener varios turnos aceptados si hay varios cupos, sin exceder capacidad. «Un turno» se refiere al recurso/cupo asignado, no a prohibir toda concurrencia de una clase.

### Cierre

El fin del horario se calcula a partir del reloj y `HorarioReservable.fin`. `Reserva.cerradaEn` solo se llena por el establecimiento autorizado. No se almacena otro booleano que contradiga ambos hechos. Una clase puede cerrar sus reservas aplicando la misma operación a cada una; no se inventa confirmación del deportista.

## 6. Pagos, transferencias y devoluciones

### Orden e intento

OrdenPago corresponde a **exactamente una** SolicitudReserva o SolicitudTransferencia, nunca a ambas. Las asociaciones son opcionales por separado y se complementan con `{xor}`. Una orden admite varios intentos, pero como máximo uno exitoso. Un error no crea otra reserva ni reinicia el plazo.

`claveOperacion` identifica reintentos de la misma acción. Tiempo y resultado deben verificarse coherentemente: no se confirma a un usuario y se reasigna el turno por un vencimiento que leyó estado antiguo.

### Transferencia y adquisición vigente

PublicacionTransferencia conserva al propietario al publicar y su pago de adquisición. Sus interesados son SolicitudTransferencia ordenados por llegada. El negocio aprueba uno y habilita su plazo; solo un pago exitoso cambia titularidad.

Reserva mantiene su **adquisición vigente**, un IntentoPago exitoso cuyo pagador coincide con el titular actual. La solicitud de origen no se reescribe cuando se transfiere.

Si la reserva pasa de A a B y luego a C, la segunda devolución va al pago de B, no al inicial de A. Cada publicación conserva su pago de origen. Puede haber publicaciones retiradas y nuevas sobre una adquisición; como máximo una está activa y una puede completarse sobre esa adquisición.

La publicación completada se identifica con la solicitud atendida y orden pagada. No se añade una tercera clase Transferencia que duplique el resultado. Cambiar titular, adquisición vigente y estado atendido es una operación consistente.

### Devolución

Reembolso referencia un pago exitoso y exactamente una causa: CancelacionReserva o PublicacionTransferencia completada. No usa al titular actual para elegir destinatario: se obtiene del pagador de la orden original correspondiente.

El importe se calcula con condiciones conservadas. `limiteDevolucion` aplica el plazo a partir del hecho que origina la devolución. Un reembolso pendiente no se presenta como realizado. Si falla se reintenta la misma operación, sin duplicar importe.

Esta versión representa **una devolución por adquisición exitosa**, con porcentaje aplicable; no devoluciones parciales sucesivas. Su importe no puede ser negativo ni superar el pago original. No se modelan sobreprecios de reventa ni cambio de moneda: el importe ofertado se valida contra las condiciones y moneda de la reserva.

### Conflictos simultáneos

Cancelación y transferencia pueden competir. Antes de cambiar titular o cancelar se revalida el estado: gana una transición válida y la otra devuelve conflicto. Una operación que perdió esa carrera no se registra como pago exitoso de la reserva en la demo. Un proveedor real exigiría reconciliación; el diagrama no declara resuelto ese problema productivo.

## 7. Comunidad, chat y sucesión

ChatDirecto tiene exactamente dos cuentas. Entre deportistas, ambas son Deportista; en atención, una es Deportista y otra CuentaEstablecimiento del negocio correcto. No se crea chat con administrador por inferencia.

ChatComunidad pertenece a una ComunidadPrivada. Sus participantes se calculan desde Membresia activa: no se mantiene además una lista independiente. Al salir, el miembro pierde acceso; sus mensajes siguen asociados al autor y al canal.

La comunidad conserva **creador histórico** y **administrador vigente**. Al crear coinciden. La sucesión no cambia al creador histórico: selecciona un integrante, exige su aceptación y cambia al administrador vigente. Solo entonces sale el anterior. Aceptación y cambio de responsable no pueden dejar un grupo sin administrador.

Puede conservarse historial de membresías si una persona sale y vuelve. La restricción es una membresía activa por par comunidad/deportista. Siempre existe un administrador miembro activo, aunque `1..*` en el dibujo incluye también historia.

Una invitación pendiente no concede acceso. Quien invita debe administrar al enviar; quien acepta debe ser el destinatario. Las invitaciones externas se simulan fuera de las membresías; no crean cuentas de terceros automáticamente.

## 8. Negocios, reseñas, avisos y reportes

### Validación

CuentaEstablecimiento y Establecimiento son entidades distintas. Para este alcance se crean juntos con relación 1 a 1. ValidacionEstablecimiento conserva cada revisión y sus datos evaluados. Una decisión manual exige Administrador; una consulta simulada no tiene un administrador ficticio, por eso admite 0..1.

Un negocio público debe estar validado y un servicio publicado debe tener condiciones vigentes. Cambiar identidad no puede mantener silenciosamente una aprobación de datos anteriores. La edición de NIT y múltiples sedes quedan fuera de esta versión.

### Reseñas

Reserva admite 0..1 Resena. Su autor debe ser titular elegible y la reserva estar cerrada; no se requiere check-in ni fotografía. RespuestaResena es opcional y su autor administra ese negocio. Para consultar opiniones se recorre reserva → horario → actividad → establecimiento, sin duplicar relaciones innecesarias.

### Notificaciones

Cada Notificacion tiene un destinatario, claveEvento, tipo y ReferenciaEntidad. Una transición puede generar avisos para varias personas, con unicidad `(destinatario, claveEvento)`. Abrirlos consulta estado vigente; no ejecuta otra vez el pago ni la aceptación.

Los avisos se originan tras una transición confirmada. La bandeja interna funciona si se deniega el permiso de notificaciones del teléfono. Push y correo no son atributos de dominio.

### Reportes

Reporte conserva contexto, motivo y resolución. La referencia tipada señala mensaje, reseña, ficha o interacción; no pretende ser una llave foránea universal en SQL. Al implementar se valida tipo, existencia y permisos; la base de datos puede usar referencias explícitas.

Retirar contenido no significa borrar reservas ni pagos. Mensajes y reseñas cambian su estado de contenido; una ficha pierde visibilidad por la acción permitida. Se registra actor, fecha y motivo. Una acción fallida no queda marcada como aplicada.

## 9. Multiplicidades y relaciones

| Asociación | Lectura y restricción adicional |
|---|---|
| SolicitudReserva 1 — 0..1 Reserva | Una solicitud puede no llegar a reserva; toda reserva tiene origen |
| HorarioReservable 1 — 0..* Reserva | Incluye cancelaciones e historia; no significa capacidad simultánea ilimitada |
| CondicionesReserva 1 — 0..* SolicitudReserva | Muchas solicitudes comparten una versión inmutable |
| Reserva — titular 1 Deportista | Un titular vigente, aunque existan propietarios anteriores |
| Reserva — adquisición vigente 1 IntentoPago | Exitoso y del titular vigente; el original permanece trazable |
| OrdenPago 1 — 0..* IntentoPago | Varios intentos, máximo un éxito |
| IntentoPago 1 — 0..1 Reembolso | Solo un pago exitoso origina devolución en esta versión |
| Reserva 1 — 0..* PublicacionTransferencia | Historial de ofertas; máximo una activa |
| PublicacionTransferencia 1 — 0..* SolicitudTransferencia | Puede no haber interesados; solo uno en turno de pago |
| ComunidadPrivada 1 — 1..* Membresia | Historia; además debe existir administrador con membresía activa |
| ChatDirecto — 2 Usuario | Exactamente dos participantes de tipos permitidos |
| Conversacion 1 — 0..* Mensaje | Un canal nuevo puede estar vacío |
| Reserva 1 — 0..1 CheckIn / Resena | Check-in opcional; reseña única condicionada a cierre |
| Reporte — 0..1 Administrador | Pendiente sin resolutor; resuelto con resolutor obligatorio |

En valores reutilizables, el extremo del posible propietario admite 0..1 cuando existen distintas clases propietarias. Cada instancia compuesta pertenece a un solo propietario; no se comparte la misma Ubicacion entre negocio y check-in ni la misma ReferenciaEntidad entre reporte y aviso: se copian valores.

Composición indica pertenencia, no una orden automática de borrado físico en cascada. La conservación de historia debe considerarse al implementar persistencia.

## 10. Invariantes y coordinación

| ID | Invariante | Responsable |
|---|---|---|
| INV01 | Una cuenta pertenece a exactamente un subtipo | Registro y autenticación |
| INV02 | Publica un negocio validado y actúa su cuenta autorizada | ServicioCatalogo |
| INV03 | Inicio menor que fin; capacidad positiva; espacio exclusivo con capacidad 1 | HorarioReservable y ServicioCatalogo |
| INV04 | Sin cruces de compromisos de usuario ni sobreasignación de recurso | ServicioReservas y ServicioTransferencias |
| INV05 | Apartados y confirmaciones dentro de capacidad; transferir no duplica ocupación | ServicioReservas |
| INV06 | Turnos por llegada; nueva aprobación; límite como máximo al inicio | ServicioReservas y ServicioTransferencias |
| INV07 | Una orden tiene un origen y como máximo un éxito | ServicioPagos |
| INV08 | Reserva confirmada implica pago exitoso, titular coherente y condiciones conservadas | ServicioReservas |
| INV09 | Publicación activa única; pago cambia titular y adquisición juntos | ServicioTransferencias |
| INV10 | Reembolso al pago de adquisición cedida/cancelada, una causa y una devolución | ServicioPagos |
| INV11 | Condiciones inmutables; devolución según versión conservada | CondicionesReserva y servicios |
| INV12 | Una membresía activa por par; responsable miembro; sucesión aceptada | ServicioComunidad |
| INV13 | Chat solo para participantes; grupo solo para miembros activos | ServicioComunidad |
| INV14 | Reseña única de reserva cerrada sin exigir check-in/foto | ServicioInteraccion |
| INV15 | Aviso único por destinatario/evento, que abre estado actual | ServicioInteraccion |
| INV16 | Reporte resuelto tiene actor, motivo y fecha; fallo no se declara aplicado | ServicioInteraccion |
| INV17 | Publicar exige reserva vigente, transferible y propietario actual; destinatario distinto y sin cruces | ServicioTransferencias |
| INV18 | Una sola solicitud de sucesión pendiente por comunidad; sucesor integrante activo distinto del responsable | ServicioComunidad |

Estas reglas no las garantiza una flecha UML. Se necesitan validaciones y operación consistente sobre objetos afectados. Los mocks deben simularla; el backend decidirá transacción, bloqueo o control de versión. El dibujo no prueba concurrencia.

## 11. Escenarios de contraste

Son comprobaciones razonadas del diseño, no pruebas de una aplicación implementada.

| Escenario | Resultado representable |
|---|---|
| A y B solicitan una cancha | Dos solicitudes ordenadas; solo el turno aceptado aparta |
| A no paga y vence | Solicitud y orden vencidas; B pendiente de nueva aprobación |
| A paga justo al límite | No se confirma; se compara tiempo antes de registrar éxito |
| Clase con tres cupos y cuatro solicitudes | Máximo tres apartados/confirmaciones; la cuarta espera |
| Tiene 14–16 y solicita 16–18 | Permitido; 15–17 se rechaza por cruce |
| Doble pulsación al pagar | Una orden, máximo un éxito, no dos reservas |
| Reserva pasa A → B → C | Cada cesión conserva propietario/pago de origen; no devuelve dos veces a A |
| Cambia porcentaje después de solicitar | La versión anterior sigue vinculada a esa solicitud |
| Cancelación y transferencia simultáneas | Una transición válida; la otra devuelve conflicto |
| Sucesor no acepta | El creador sigue administrando y no sale |
| Hora final sin cierre | Fin calculado, cerradaEn vacío; aún no admite reseña |
| Reserva cerrada sin check-in/foto | Su titular elegible puede reseñar |
| Aviso antiguo | Consulta estado actual sin repetir acción |

## 12. Estados tipados

Los nombres evitan booleanos ambiguos. El cierre se representa con fecha/actor y fin de horario calculado, sin duplicarlo dentro de EstadoReserva.

| Tipo | Valores |
|---|---|
| `EstadoCuenta` | ACTIVA, INACTIVA |
| `EstadoEstablecimiento` | PENDIENTE, VALIDADO, RECHAZADO |
| `ViaValidacion` | ADMINISTRADOR, CONSULTA_SIMULADA |
| `ResultadoValidacion` | PENDIENTE, APROBADO, RECHAZADO, INCONCLUSO |
| `EstadoPublicacion` | BORRADOR, PUBLICADO, RETIRADO |
| `SegmentoActividad` | DEPORTE, BIENESTAR |
| `EstadoSolicitud` | EN_FILA, PENDIENTE_APROBACION, PENDIENTE_PAGO, ATENDIDA, RECHAZADA, RETIRADA, INCOMPATIBLE, VENCIDA |
| `EstadoReserva` | CONFIRMADA, CANCELADA |
| `EstadoOrdenPago` | ABIERTA, PAGADA, VENCIDA, ANULADA |
| `EstadoIntentoPago` | PENDIENTE, EXITOSO, FALLIDO |
| `MedioPago` | TARJETA_SIMULADA, TRANSFERENCIA_SIMULADA, BILLETERA_SIMULADA |
| `EstadoReembolso` | PENDIENTE, FALLIDO, REALIZADO |
| `EstadoPublicacionTransferencia` | PUBLICADA, EN_TRAMITE, COMPLETADA, RETIRADA, VENCIDA |
| `TipoChatDirecto` | ENTRE_DEPORTISTAS, ATENCION_NEGOCIO |
| `EstadoEnvio` | PENDIENTE, ENVIADO, FALLIDO |
| `EstadoContenido` | VISIBLE, RETIRADO |
| `EstadoRespuesta` | PENDIENTE, ACEPTADA, RECHAZADA |
| `TipoNotificacion` | SOLICITUD, ACEPTACION, RECHAZO, PAGO, VENCIMIENTO, AVANCE_FILA, CANCELACION, REEMBOLSO, TRANSFERENCIA, INVITACION, SUCESION, VALIDACION, FIN_HORARIO, CIERRE, MODERACION |
| `EstadoReporte` | PENDIENTE, RESUELTO |
| `MotivoReporte` | INFORMACION_INCORRECTA, CONTENIDO_INAPROPIADO, PROBLEMA_INTERACCION |
| `AccionModeracion` | DESCARTAR, RETIRAR_CONTENIDO |
| `TipoEntidad` | SOLICITUD_RESERVA, RESERVA, PUBLICACION_TRANSFERENCIA, SOLICITUD_TRANSFERENCIA, REEMBOLSO, ESTABLECIMIENTO, INVITACION, SUCESION, COMUNIDAD, MENSAJE, RESENA, CONVERSACION, REPORTE |

`ATENDIDA` significa solicitud resuelta por pago, no actividad terminada. `PENDIENTE_APROBACION` no habilita pago. Las transiciones inválidas se rechazan aunque los estados pertenezcan a la enumeración.

## 13. Diccionario de clases

### Identidad

| Clase | Responsabilidad |
|---|---|
| `Usuario` | Cuenta común; su subtipo fija un único rol. Se vincula con Firebase por `firebaseUid`. No almacena contraseñas en el modelo de negocio. |
| `Deportista` | Titular de solicitudes, reservas, reseñas y membresías. |
| `CuentaEstablecimiento` | Cuenta del representante que opera un único negocio en esta versión. |
| `Administrador` | Cuenta habilitada para validar negocios y resolver reportes. |

### Catalogo

| Clase | Responsabilidad |
|---|---|
| `Establecimiento` | Negocio y ubicación inicial; se separa de la cuenta que lo administra. |
| `ValidacionEstablecimiento` | Historial de revisiones manuales o consultas ficticias, conservando los datos evaluados. |
| `ActividadReservable` | Oferta reservable común con dos modalidades: espacio exclusivo o clase con cupos. |
| `EspacioDeportivo` | Recurso físico exclusivo identificable. Sus horarios no pueden asignarlo dos veces. |
| `ClaseGrupal` | Sesión por cupos, deportiva o de bienestar; evita limitar toda clase a bienestar. |
| `Categoria` | Catálogo de las doce categorías acordadas, no doce subclases. |
| `HorarioReservable` | Intervalo ofertado y capacidad total; el disponible se calcula con reservas y apartados activos. |
| `CondicionesReserva` | Versión inmutable de condiciones por servicio, conservada por solicitudes y reservas. |

### Valores

| Clase | Responsabilidad |
|---|---|
| `FiltroBusqueda` | Valor de consulta: ciudad, centro, radio opcional y criterios combinados; no aparta disponibilidad. |
| `Ubicacion` | Valor geográfico utilizado por el negocio y el check-in, sin identidad propia. |
| `ConfiguracionCheckIn` | Parámetros del negocio para validar llegada, recomendada y no requisito para reseñar. |
| `Dinero` | Importe exacto y moneda; nunca punto flotante para cálculos monetarios. |
| `ReferenciaEntidad` | Referencia tipada para navegación o reporte; se valida su existencia y autorización al resolverla. |

### Reservas

| Clase | Responsabilidad |
|---|---|
| `SolicitudReserva` | Petición y turno de espera; no es todavía una reserva confirmada. |
| `Reserva` | Compromiso confirmado tras pago, con titular y adquisición vigentes; cierre separado del fin de horario. |
| `CancelacionReserva` | Hecho de cancelar y su devolución calculada; no equivale a reembolso realizado. |
| `CheckIn` | Llegada opcional, única por reserva, con fotografía opcional. |

### Pagos

| Clase | Responsabilidad |
|---|---|
| `OrdenPago` | Intención financiera de una solicitud de reserva o transferencia, con múltiples intentos y un único éxito. |
| `IntentoPago` | Resultado de un intento ficticio; no almacena PAN, CVV ni credenciales de billeteras. |
| `Reembolso` | Devolución al intento exitoso original, separada de cancelación y cambio de titular. |

### Transferencias

| Clase | Responsabilidad |
|---|---|
| `PublicacionTransferencia` | Oferta de una reserva; conserva propietario y pago de origen para el historial de cesiones. |
| `SolicitudTransferencia` | Interesado que acepta tomar la oferta y espera aprobación y pago en su turno. |

### Comunidad

| Clase | Responsabilidad |
|---|---|
| `Conversacion` | Canal persistente; los permisos dependen del tipo de conversación. |
| `ChatDirecto` | Exactamente dos cuentas: dos deportistas o deportista y cuenta de establecimiento. |
| `ChatComunidad` | Canal único de una comunidad; acceso calculado desde membresías, sin duplicar participantes. |
| `Mensaje` | Mensaje con autor y conversación; el retiro de contenido no borra el historial de moderación. |
| `ComunidadPrivada` | Grupo privado con creador histórico y administrador vigente. |
| `Membresia` | Participación temporal; solo una membresía activa por comunidad y deportista. |
| `InvitacionComunidad` | Invitación que no concede acceso hasta ser aceptada. |
| `SucesionComunidad` | Propuesta de cambio de administración que exige aceptación del sucesor integrante. |

### Interaccion

| Clase | Responsabilidad |
|---|---|
| `Resena` | Opinión de una reserva cerrada; una por reserva, sin exigir check-in. |
| `RespuestaResena` | Respuesta del negocio, que no altera la opinión original. |
| `Notificacion` | Aviso por destinatario y evento; referencia al objeto para abrir su estado actual. |
| `Reporte` | Incidencia sobre contenido o interacción, con decisión trazable y sin sanción automática. |

### Aplicacion

| Clase | Responsabilidad |
|---|---|
| `ServicioAutenticacion` | Coordina autenticación y rol sin colocar login como operación de la entidad de negocio. |
| `ServicioCatalogo` | Consultas y mantenimiento del catálogo y de la validación. |
| `ServicioReservas` | Orquesta cola y conflictos entre usuarios, recursos y horarios bajo una operación consistente. |
| `ServicioTransferencias` | Orquesta turno de transferencia y actualización atómica de titular y adquisición vigente. |
| `ServicioPagos` | Procesa resultados ficticios con idempotencia y comunica efectos al flujo de origen. |
| `ServicioComunidad` | Verifica membresías y cambia responsable solamente con aceptación del sucesor. |
| `ServicioInteraccion` | Operaciones de interacción; puede dividirse en servicios pequeños durante implementación. |

### Puertos

| Clase | Responsabilidad |
|---|---|
| `ProveedorAutenticacion` | Contrato de autenticación; lo implementa Firebase Authentication. |
| `PasarelaPago` | Contrato de procesamiento; implementación actual simulada. |
| `RecursosMoviles` | Fachada de recursos externos para esta vista conceptual; no convierte sensores en entidades de negocio. |

## 14. Trazabilidad de las 57 historias

Una historia puede utilizar varias clases y una clase participar en varias historias. Los servicios cubren interacciones que no justifican entidades nuevas.

| Historia | Necesidad | Clases / responsabilidades |
|---|---|---|
| [HU-C01](Historias-de-usuario#hu-c01) | Registrarse como deportista | Usuario, Deportista, ServicioAutenticacion |
| [HU-C02](Historias-de-usuario#hu-c02) | Registrar un establecimiento | CuentaEstablecimiento, Establecimiento, ValidacionEstablecimiento, ServicioAutenticacion |
| [HU-C03](Historias-de-usuario#hu-c03) | Iniciar sesión según el rol | Usuario, ServicioAutenticacion, ProveedorAutenticacion |
| [HU-C04](Historias-de-usuario#hu-c04) | Recuperar el acceso | ServicioAutenticacion, ProveedorAutenticacion |
| [HU-C05](Historias-de-usuario#hu-c05) | Actualizar el perfil | Usuario, ServicioAutenticacion, RecursosMoviles |
| [HU-C06](Historias-de-usuario#hu-c06) | Cerrar sesión | ServicioAutenticacion, ProveedorAutenticacion |
| [HU-D01](Historias-de-usuario#hu-d01) | Explorar categorías | Categoria, ActividadReservable, ServicioCatalogo |
| [HU-D02](Historias-de-usuario#hu-d02) | Buscar y filtrar actividades | Establecimiento, ActividadReservable, HorarioReservable, FiltroBusqueda, ServicioCatalogo |
| [HU-D03](Historias-de-usuario#hu-d03) | Consultar establecimiento y servicio | Establecimiento, ActividadReservable, CondicionesReserva, Resena |
| [HU-D04](Historias-de-usuario#hu-d04) | Consultar horarios y cupos | HorarioReservable, SolicitudReserva, Reserva |
| [HU-D05](Historias-de-usuario#hu-d05) | Explorar establecimientos en el mapa | Establecimiento, Ubicacion, RecursosMoviles |
| [HU-D06](Historias-de-usuario#hu-d06) | Solicitar un espacio completo | SolicitudReserva, EspacioDeportivo, ServicioReservas |
| [HU-D07](Historias-de-usuario#hu-d07) | Solicitar un cupo en una clase | SolicitudReserva, ClaseGrupal, HorarioReservable, ServicioReservas |
| [HU-D08](Historias-de-usuario#hu-d08) | Consultar estado de solicitudes | SolicitudReserva, OrdenPago, ServicioReservas |
| [HU-D09](Historias-de-usuario#hu-d09) | Pagar una reserva aceptada | OrdenPago, IntentoPago, Reserva, ServicioPagos |
| [HU-D10](Historias-de-usuario#hu-d10) | Consultar reservas e historial | Reserva, HorarioReservable, ServicioReservas |
| [HU-D11](Historias-de-usuario#hu-d11) | Cancelar una reserva | CancelacionReserva, CondicionesReserva, ServicioReservas |
| [HU-D12](Historias-de-usuario#hu-d12) | Consultar un reembolso | Reembolso, IntentoPago, ServicioPagos |
| [HU-D32](Historias-de-usuario#hu-d32) | Consultar mi turno de reserva | SolicitudReserva, ServicioReservas, Notificacion |
| [HU-D13](Historias-de-usuario#hu-d13) | Publicar una reserva transferible | PublicacionTransferencia, Reserva, ServicioTransferencias |
| [HU-D14](Historias-de-usuario#hu-d14) | Explorar reservas transferibles | PublicacionTransferencia, ServicioTransferencias |
| [HU-D15](Historias-de-usuario#hu-d15) | Aceptar tomar una reserva publicada | SolicitudTransferencia, PublicacionTransferencia, ServicioTransferencias |
| [HU-D16](Historias-de-usuario#hu-d16) | Pagar una transferencia aprobada | SolicitudTransferencia, OrdenPago, Reserva, Reembolso, ServicioPagos |
| [HU-D17](Historias-de-usuario#hu-d17) | Seguir una transferencia | PublicacionTransferencia, SolicitudTransferencia, Reembolso |
| [HU-D18](Historias-de-usuario#hu-d18) | Conversar con otros deportistas | ChatDirecto, Mensaje, ServicioComunidad |
| [HU-D19](Historias-de-usuario#hu-d19) | Contactar al establecimiento | ChatDirecto, CuentaEstablecimiento, Mensaje |
| [HU-D20](Historias-de-usuario#hu-d20) | Crear una comunidad privada | ComunidadPrivada, ChatComunidad, Membresia |
| [HU-D21](Historias-de-usuario#hu-d21) | Invitar integrantes | InvitacionComunidad, ComunidadPrivada, ServicioComunidad |
| [HU-D22](Historias-de-usuario#hu-d22) | Responder una invitación | InvitacionComunidad, Membresia, ServicioComunidad |
| [HU-D23](Historias-de-usuario#hu-d23) | Conversar en una comunidad | ChatComunidad, Mensaje, Membresia |
| [HU-D24](Historias-de-usuario#hu-d24) | Administrar la comunidad | ComunidadPrivada, Membresia, SucesionComunidad |
| [HU-D25](Historias-de-usuario#hu-d25) | Salir de una comunidad | Membresia, SucesionComunidad, ServicioComunidad |
| [HU-D26](Historias-de-usuario#hu-d26) | Invitar desde contactos | InvitacionComunidad, RecursosMoviles, ServicioComunidad |
| [HU-D27](Historias-de-usuario#hu-d27) | Consultar una ruta | Establecimiento, Ubicacion, RecursosMoviles |
| [HU-D28](Historias-de-usuario#hu-d28) | Orientarse con brújula | Ubicacion, RecursosMoviles |
| [HU-D29](Historias-de-usuario#hu-d29) | Registrar llegada por ubicación | CheckIn, ConfiguracionCheckIn, Ubicacion, ServicioInteraccion |
| [HU-D30](Historias-de-usuario#hu-d30) | Adjuntar fotografía de llegada | CheckIn, RecursosMoviles |
| [HU-D31](Historias-de-usuario#hu-d31) | Calificar después de asistir | Reserva, Resena, ServicioInteraccion |
| [HU-C07](Historias-de-usuario#hu-c07) | Consultar notificaciones | Notificacion, ReferenciaEntidad, ServicioInteraccion |
| [HU-C08](Historias-de-usuario#hu-c08) | Reportar una incidencia | Reporte, ReferenciaEntidad, ServicioInteraccion |
| [HU-E01](Historias-de-usuario#hu-e01) | Consultar y corregir la validación | Establecimiento, ValidacionEstablecimiento, ServicioCatalogo |
| [HU-E02](Historias-de-usuario#hu-e02) | Editar la ficha del negocio | Establecimiento, Ubicacion, RecursosMoviles |
| [HU-E03](Historias-de-usuario#hu-e03) | Gestionar servicios | ActividadReservable, EspacioDeportivo, ClaseGrupal, ServicioCatalogo |
| [HU-E04](Historias-de-usuario#hu-e04) | Gestionar horarios y capacidad | HorarioReservable, SolicitudReserva, Reserva, ServicioCatalogo |
| [HU-E05](Historias-de-usuario#hu-e05) | Configurar condiciones | CondicionesReserva, ActividadReservable, ServicioCatalogo |
| [HU-E06](Historias-de-usuario#hu-e06) | Aceptar o rechazar solicitudes | SolicitudReserva, HorarioReservable, ServicioReservas |
| [HU-E07](Historias-de-usuario#hu-e07) | Consultar agenda y cerrar actividades | Reserva, HorarioReservable, CheckIn, ServicioReservas |
| [HU-E08](Historias-de-usuario#hu-e08) | Consultar pagos de reservas | OrdenPago, IntentoPago, ServicioPagos |
| [HU-E09](Historias-de-usuario#hu-e09) | Gestionar reembolsos | Reembolso, IntentoPago, CondicionesReserva, ServicioPagos |
| [HU-E10](Historias-de-usuario#hu-e10) | Aprobar transferencias | SolicitudTransferencia, PublicacionTransferencia, ServicioTransferencias |
| [HU-E11](Historias-de-usuario#hu-e11) | Responder consultas | ChatDirecto, Mensaje, ServicioComunidad |
| [HU-E12](Historias-de-usuario#hu-e12) | Consultar y responder reseñas | Resena, RespuestaResena |
| [HU-E13](Historias-de-usuario#hu-e13) | Gestionar el siguiente turno | SolicitudReserva, HorarioReservable, ServicioReservas, Notificacion |
| [HU-A01](Historias-de-usuario#hu-a01) | Revisar establecimientos pendientes | Establecimiento, ValidacionEstablecimiento, ServicioCatalogo |
| [HU-A02](Historias-de-usuario#hu-a02) | Decidir validación de negocio | Administrador, ValidacionEstablecimiento, ServicioCatalogo |
| [HU-A03](Historias-de-usuario#hu-a03) | Consultar reportes | Reporte, ReferenciaEntidad, ServicioInteraccion |
| [HU-A04](Historias-de-usuario#hu-a04) | Resolver reportes | Administrador, Reporte, ServicioInteraccion |

## 15. Organización del modelo

La publicación contiene una única vista UML: el diagrama de clases completo. Las responsabilidades por módulo se explican en las secciones anteriores.

## 16. Extensiones y límites

- **Marcador y torneos:** un futuro Partido puede asociarse a Reserva; no se agregan hoy sets ni resultados.
- **Varias sedes:** podrá extraerse Sede de Establecimiento y asociar actividades a ella. No se anticipa una interfaz fuera de las historias.
- **Recursos compartidos:** si un salón se ofrece mediante varias actividades, hará falta RecursoFisico para revisar conflictos entre ellas. Aquí se identifica el recurso por EspacioDeportivo, sin inventario compartido complejo.
- **Pasarela y backend reales:** exigirán contratos, persistencia y reconciliación. En la segunda entrega solo la autenticación y los perfiles usan Firebase (Authentication y Firestore); catálogo, reservas, pagos, transferencias, chats e invitaciones siguen simulados.
- **Persistencia:** tipos, herencia y referencias no fijan tablas ni claves foráneas. El antiguo Modelo-de-datos y los contratos API deben sincronizarse antes de implementar esas capas.

## 17. Validación del modelo

La sección de trazabilidad relaciona las 57 historias de usuario con las clases y servicios responsables. Las multiplicidades y los invariantes definen restricciones que deben respetar las operaciones del dominio.


## 18. Catálogo completo de atributos y operaciones

Este catálogo describe los atributos y las operaciones del modelo de clases. Las asociaciones y multiplicidades se leen en el diagrama y en las tablas anteriores; no se duplican como atributos de identificadores. Las clases sin operaciones propias heredan comportamiento o contienen datos administrados por los servicios.

Los resultados opcionales de RecursosMoviles representan cancelación o ausencia de un recurso utilizable. `solicitarPermiso` devuelve si se concedió; la implementación deberá distinguir denegación, indisponibilidad y cancelación para mostrar mensajes adecuados. Los contactos seleccionados son referencias textuales, no una copia completa de la agenda. La pasarela usa información ficticia introducida en su adaptador de demostración; nunca credenciales reales persistidas en entidades.

### Identidad

#### Usuario

Cuenta común; su subtipo fija un único rol. No almacena contraseñas en el modelo de negocio.

```text
abstract class Usuario
- id: UUID
- firebaseUid: String {unique}
- nombre: String
- email: String
- telefono: String [0..1]
- fotoPerfil: URI [0..1]
- estado: EstadoCuenta
- registradoEn: Instant
+ editarPerfil(nombre: String, telefono: String [0..1], fotoPerfil: URI [0..1]): void
+ desactivar(): void
```

#### Deportista

Titular de solicitudes, reservas, reseñas y membresías.

```text
class Deportista
- fechaNacimiento: LocalDate
+ esMayorDeEdad(fecha: LocalDate): Boolean
```

#### CuentaEstablecimiento

Cuenta del representante que opera un único negocio en esta versión.

```text
class CuentaEstablecimiento
```

#### Administrador

Cuenta habilitada para validar negocios y resolver reportes.

```text
class Administrador
```

### Catalogo

#### Establecimiento

Negocio y ubicación inicial; se separa de la cuenta que lo administra.

```text
class Establecimiento
- id: UUID
- nit: String
- nombre: String
- descripcion: String
- direccion: String
- contacto: String
- fotos: URI [0..*]
- estado: EstadoEstablecimiento
- estadoContenido: EstadoContenido
+ puedePublicar(): Boolean
+ actualizarFicha(nombre: String, descripcion: String, direccion: String, contacto: String): void
```

#### ValidacionEstablecimiento

Historial de revisiones manuales o consultas ficticias, conservando los datos evaluados.

```text
class ValidacionEstablecimiento
- id: UUID
- via: ViaValidacion
- solicitadaEn: Instant
- datosEvaluados: String
- resultado: ResultadoValidacion
- motivo: String [0..1]
- resueltaEn: Instant [0..1]
+ resolver(resultado: ResultadoValidacion, motivo: String, ahora: Instant): void
```

#### ActividadReservable

Oferta reservable común con dos modalidades: espacio exclusivo o clase con cupos.

```text
abstract class ActividadReservable
- id: UUID
- nombre: String
- descripcion: String
- fotos: URI [0..8] {ordered}
- precio: Dinero
- duracionMinutos: Integer
- estado: EstadoPublicacion
+ publicar(): void
+ retirarSiNoComprometida(): void
```

#### EspacioDeportivo

Recurso físico exclusivo identificable. Sus horarios no pueden asignarlo dos veces.

```text
class EspacioDeportivo
- superficie: String [0..1]
- techado: Boolean
- iluminacion: Boolean
```

#### ClaseGrupal

Sesión por cupos, deportiva o de bienestar; evita limitar toda clase a bienestar.

```text
class ClaseGrupal
- instructor: String
- nivel: String
- modalidad: String
```

#### Categoria

Catálogo de las doce categorías acordadas, no doce subclases.

```text
class Categoria
- id: UUID
- nombre: String
- segmento: SegmentoActividad
```

#### HorarioReservable

Intervalo ofertado y capacidad total; el disponible se calcula con reservas y apartados activos.

```text
class HorarioReservable
- id: UUID
- inicio: Instant
- fin: Instant
- capacidad: Integer
- habilitado: Boolean
+ haIniciado(ahora: Instant): Boolean
+ seCruzaCon(otro: HorarioReservable): Boolean
```

#### CondicionesReserva

Versión inmutable de condiciones por servicio, conservada por solicitudes y reservas.

```text
class CondicionesReserva
- id: UUID
- version: Integer
- vigenteDesde: Instant
- plazoPago: Duration
- anticipacionCancelacion: Duration
- porcentajeDevolucion: Decimal
- plazoDevolucion: Duration
- permiteTransferencia: Boolean
- textoAdicional: String
+ calcularLimitePago(aceptacion: Instant, inicio: Instant): Instant
+ calcularDevolucion(importe: Dinero): Dinero
```

### Valores

#### Ubicacion

Valor geográfico utilizado por el negocio y el check-in, sin identidad propia.

```text
class Ubicacion
- latitud: Decimal
- longitud: Decimal
+ esValida(): Boolean
```

#### ConfiguracionCheckIn

Parámetros del negocio para validar llegada, recomendada y no requisito para reseñar.

```text
class ConfiguracionCheckIn
- radioMetros: Decimal
- minutosAntesInicio: Integer
- minutosDespuesInicio: Integer
+ permite(inicioActividad: Instant, instante: Instant, distanciaMetros: Decimal): Boolean
```

#### Dinero

Importe exacto y moneda; nunca punto flotante para cálculos monetarios.

```text
class Dinero
- importe: Decimal
- moneda: String
+ mismaMoneda(otro: Dinero): Boolean
```

#### ReferenciaEntidad

Referencia tipada para navegación o reporte; se valida su existencia y autorización al resolverla.

```text
class ReferenciaEntidad
- tipo: TipoEntidad
- idEntidad: UUID
```

### Reservas

#### SolicitudReserva

Petición y turno de espera; no es todavía una reserva confirmada.

```text
class SolicitudReserva
- id: UUID
- creadaEn: Instant
- ordenLlegada: Long
- estado: EstadoSolicitud
- aceptadaEn: Instant [0..1]
- venceEn: Instant [0..1]
- motivo: String [0..1]
- precioCotizado: Dinero
+ aceptar(ahora: Instant, limite: Instant): void
+ retirar(): void
+ rechazar(motivo: String): void
+ vencer(ahora: Instant): void
```

#### Reserva

Compromiso confirmado tras pago, con titular y adquisición vigentes; cierre separado del fin de horario.

```text
class Reserva
- id: UUID
- codigo: String
- confirmadaEn: Instant
- estado: EstadoReserva
- cerradaEn: Instant [0..1]
+ horarioFinalizado(ahora: Instant): Boolean
+ cancelar(): void
+ cerrar(ahora: Instant): void
+ cambiarTitular(nuevo: Deportista, pago: IntentoPago): void
```

#### CancelacionReserva

Hecho de cancelar y su devolución calculada; no equivale a reembolso realizado.

```text
class CancelacionReserva
- id: UUID
- solicitadaEn: Instant
- motivo: String [0..1]
- importeDevolucion: Dinero
+ registrar(): void
```

#### CheckIn

Llegada opcional, única por reserva, con fotografía opcional.

```text
class CheckIn
- id: UUID
- registradoEn: Instant
- distanciaMetros: Decimal
- foto: URI [0..1]
+ adjuntarFoto(uri: URI): void
```

### Pagos

#### OrdenPago

Intención financiera de una solicitud de reserva o transferencia, con múltiples intentos y un único éxito.

```text
class OrdenPago
- id: UUID
- creadaEn: Instant
- importe: Dinero
- estado: EstadoOrdenPago
- claveOperacion: String
+ registrarResultado(intento: IntentoPago): void
+ estaPagada(): Boolean
```

#### IntentoPago

Resultado de un intento ficticio; no almacena PAN, CVV ni credenciales de billeteras.

```text
class IntentoPago
- id: UUID
- creadoEn: Instant
- resueltoEn: Instant [0..1]
- estado: EstadoIntentoPago
- medio: MedioPago
- origenEnmascarado: String
- referenciaSimulada: String [0..1]
+ confirmar(ahora: Instant): void
+ fallar(motivo: String): void
```

#### Reembolso

Devolución al intento exitoso original, separada de cancelación y cambio de titular.

```text
class Reembolso
- id: UUID
- creadoEn: Instant
- limiteDevolucion: Instant
- importe: Dinero
- estado: EstadoReembolso
- realizadoEn: Instant [0..1]
- claveOperacion: String
- referenciaSimulada: String [0..1]
+ registrarExito(ahora: Instant): void
+ registrarFallo(motivo: String): void
```

### Transferencias

#### PublicacionTransferencia

Oferta de una reserva; conserva propietario y pago de origen para el historial de cesiones.

```text
class PublicacionTransferencia
- id: UUID
- publicadaEn: Instant
- estado: EstadoPublicacionTransferencia
- importeOferta: Dinero
- completadaEn: Instant [0..1]
+ publicar(): void
+ retirarSiSinTurno(): void
+ completar(): void
```

#### SolicitudTransferencia

Interesado que acepta tomar la oferta y espera aprobación y pago en su turno.

```text
class SolicitudTransferencia
- id: UUID
- aceptadaPorInteresadoEn: Instant
- ordenLlegada: Long
- estado: EstadoSolicitud
- aprobadaEn: Instant [0..1]
- venceEn: Instant [0..1]
- motivo: String [0..1]
+ aprobar(ahora: Instant, limite: Instant): void
+ rechazar(motivo: String): void
+ vencer(ahora: Instant): void
```

### Comunidad

#### Conversacion

Canal persistente; los permisos dependen del tipo de conversación.

```text
abstract class Conversacion
- id: UUID
- creadaEn: Instant
+ puedeLeer(usuario: Usuario): Boolean
+ puedeEscribir(usuario: Usuario): Boolean
```

#### ChatDirecto

Exactamente dos cuentas: dos deportistas o deportista y cuenta de establecimiento.

```text
class ChatDirecto
- tipo: TipoChatDirecto
```

#### ChatComunidad

Canal único de una comunidad; acceso calculado desde membresías, sin duplicar participantes.

```text
class ChatComunidad
```

#### Mensaje

Mensaje con autor y conversación; el retiro de contenido no borra el historial de moderación.

```text
class Mensaje
- id: UUID
- contenido: String
- creadoEn: Instant
- estadoEnvio: EstadoEnvio
- estadoContenido: EstadoContenido
+ marcarEnviado(): void
+ retirarContenido(): void
```

#### ComunidadPrivada

Grupo privado con creador histórico y administrador vigente.

```text
class ComunidadPrivada
- id: UUID
- nombre: String
- descripcion: String
- foto: URI [0..1]
- creadaEn: Instant
+ editarDatos(nombre: String, descripcion: String, foto: URI [0..1]): void
+ puedeAdministrar(usuario: Deportista): Boolean
```

#### Membresia

Participación temporal; solo una membresía activa por comunidad y deportista.

```text
class Membresia
- id: UUID
- ingresoEn: Instant
- salidaEn: Instant [0..1]
+ estaActiva(): Boolean
+ salir(ahora: Instant): void
```

#### InvitacionComunidad

Invitación que no concede acceso hasta ser aceptada.

```text
class InvitacionComunidad
- id: UUID
- enviadaEn: Instant
- estado: EstadoRespuesta
- respondidaEn: Instant [0..1]
+ aceptar(ahora: Instant): void
+ rechazar(ahora: Instant): void
```

#### SucesionComunidad

Propuesta de cambio de administración que exige aceptación del sucesor integrante.

```text
class SucesionComunidad
- id: UUID
- propuestaEn: Instant
- estado: EstadoRespuesta
- respondidaEn: Instant [0..1]
+ aceptar(ahora: Instant): void
+ rechazar(ahora: Instant): void
```

### Interaccion

#### Resena

Opinión de una reserva cerrada; una por reserva, sin exigir check-in.

```text
class Resena
- id: UUID
- puntaje: Integer
- comentario: String
- creadaEn: Instant
- estadoContenido: EstadoContenido
+ retirarContenido(): void
```

#### RespuestaResena

Respuesta del negocio, que no altera la opinión original.

```text
class RespuestaResena
- texto: String
- respondidaEn: Instant
```

#### Notificacion

Aviso por destinatario y evento; referencia al objeto para abrir su estado actual.

```text
class Notificacion
- id: UUID
- claveEvento: String
- tipo: TipoNotificacion
- titulo: String
- mensaje: String
- creadaEn: Instant
- leidaEn: Instant [0..1]
+ marcarLeida(ahora: Instant): void
```

#### Reporte

Incidencia sobre contenido o interacción, con decisión trazable y sin sanción automática.

```text
class Reporte
- id: UUID
- motivo: MotivoReporte
- descripcion: String
- contextoConservado: String
- creadoEn: Instant
- estado: EstadoReporte
- accion: AccionModeracion [0..1]
- justificacion: String [0..1]
- resueltoEn: Instant [0..1]
+ resolver(accion: AccionModeracion, motivo: String, ahora: Instant): void
```

### Aplicacion

#### ServicioAutenticacion

Coordina autenticación y rol sin colocar login como operación de la entidad de negocio.

```text
class ServicioAutenticacion
+ registrarDeportista(cuenta: Deportista): Deportista
+ registrarNegocio(cuenta: CuentaEstablecimiento, negocio: Establecimiento): CuentaEstablecimiento
+ iniciarSesion(email: String, clave: String): Usuario
+ recuperarAcceso(email: String): void
+ cerrarSesion(): void
```

#### ServicioCatalogo

Consultas y mantenimiento del catálogo y de la validación.

```text
class ServicioCatalogo
+ buscar(filtros: FiltroBusqueda): ActividadReservable [0..*]
+ publicarServicio(actividad: ActividadReservable): void
+ guardarVersionCondiciones(actividad: ActividadReservable, condiciones: CondicionesReserva): void
+ validarNegocio(validacion: ValidacionEstablecimiento): void
```

#### ServicioReservas

Orquesta cola y conflictos entre usuarios, recursos y horarios bajo una operación consistente.

```text
class ServicioReservas
+ solicitar(usuario: Deportista, horario: HorarioReservable): SolicitudReserva
+ aceptar(solicitud: SolicitudReserva, actor: CuentaEstablecimiento, ahora: Instant): void
+ retirar(solicitud: SolicitudReserva): void
+ avanzarFila(horario: HorarioReservable, ahora: Instant): SolicitudReserva [0..1]
+ cancelar(reserva: Reserva): CancelacionReserva
+ cerrar(reserva: Reserva, actor: CuentaEstablecimiento, ahora: Instant): void
```

#### ServicioTransferencias

Orquesta turno de transferencia y actualización atómica de titular y adquisición vigente.

```text
class ServicioTransferencias
+ publicar(reserva: Reserva): PublicacionTransferencia
+ aceptarInteres(publicacion: PublicacionTransferencia, destinatario: Deportista): SolicitudTransferencia
+ aprobar(solicitud: SolicitudTransferencia, actor: CuentaEstablecimiento): void
+ vencerTurno(solicitud: SolicitudTransferencia, ahora: Instant): void
+ completar(ordenPagada: OrdenPago): void
```

#### ServicioPagos

Procesa resultados ficticios con idempotencia y comunica efectos al flujo de origen.

```text
class ServicioPagos
+ pagar(orden: OrdenPago, medio: MedioPago, ahora: Instant): IntentoPago
+ reembolsar(reembolso: Reembolso): void
+ registrarResultado(intento: IntentoPago): void
```

#### ServicioComunidad

Verifica membresías y cambia responsable solamente con aceptación del sucesor.

```text
class ServicioComunidad
+ enviarMensaje(actor: Usuario, canal: Conversacion, texto: String): Mensaje
+ invitar(actor: Deportista, grupo: ComunidadPrivada, usuario: Deportista): InvitacionComunidad
+ responderInvitacion(invitacion: InvitacionComunidad, acepta: Boolean): void
+ proponerSucesor(grupo: ComunidadPrivada, usuario: Deportista): SucesionComunidad
+ aceptarSucesion(sucesion: SucesionComunidad): void
+ salir(actor: Deportista, grupo: ComunidadPrivada): void
```

#### ServicioInteraccion

Operaciones de interacción; puede dividirse en servicios pequeños durante implementación.

```text
class ServicioInteraccion
+ notificar(aviso: Notificacion): void
+ reportar(actor: Usuario, contexto: ReferenciaEntidad, motivo: MotivoReporte): Reporte
+ resolverReporte(admin: Administrador, reporte: Reporte, accion: AccionModeracion, motivo: String): void
+ registrarCheckIn(reserva: Reserva): CheckIn [0..1]
+ calificar(reserva: Reserva, puntaje: Integer, comentario: String): Resena
```

### Puertos

#### ProveedorAutenticacion

Contrato de autenticación. En la segunda entrega lo implementa Firebase Authentication.

```text
interface ProveedorAutenticacion
+ autenticar(email: String, clave: String): Usuario
+ enviarRecuperacion(email: String): void
+ revocarSesion(): void
```

#### PasarelaPago

Contrato de procesamiento; implementación actual simulada.

```text
interface PasarelaPago
+ procesar(orden: OrdenPago, medio: MedioPago): IntentoPago
+ devolver(pago: IntentoPago, importe: Dinero): EstadoReembolso
```

#### RecursosMoviles

Fachada de recursos externos para esta vista conceptual; no convierte sensores en entidades de negocio.

```text
interface RecursosMoviles
+ solicitarPermiso(recurso: String): Boolean
+ obtenerUbicacion(): Ubicacion [0..1]
+ obtenerOrientacion(): Decimal [0..1]
+ capturarFoto(): URI [0..1]
+ seleccionarContactos(): String [0..*]
+ mostrarRuta(origen: Ubicacion, destino: Ubicacion): void
+ abrirMarcador(telefono: String): void
```

## 19. Precisión de búsqueda y recursos móviles

`FiltroBusqueda` reúne los criterios de HU-D02 y HU-D05. Un radio ausente representa «Sin límite»; no significa radio cero. Un radio positivo necesita un centro válido, obtenido mediante permiso o selección manual. Ciudad, fecha, hora, categoría, precio y calificación se combinan; los resultados disponibles descuentan reservas y apartados de pago. Buscar no crea una solicitud ni aparta cupos. El centro es una copia de valor y no modifica la ubicación del establecimiento.

```text
class FiltroBusqueda <<valor>> {
  - texto: String [0..1]
  - ciudad: String [0..1]
  - categoria: Categoria [0..1]
  - centro: Ubicacion [0..1]
  - radioKm: Decimal [0..1]
  - fecha: LocalDate [0..1]
  - horaInicio: LocalTime [0..1]
  - precioMaximo: Dinero [0..1]
  - calificacionMinima: Integer [0..1]
}

```

`ServicioCatalogo.buscar(filtros)` usa el mismo criterio para lista y mapa. `RecursosMoviles.mostrarRuta(origen, destino)` distingue ambos puntos. `abrirMarcador(telefono)` abre el número, pero no ejecuta una llamada automática. Conversar desde una publicación reutiliza `ChatDirecto` y `ServicioComunidad`; no exige otra entidad ni acepta la transferencia.

El modelo conceptual describe las entidades y sus relaciones; la aplicación Android implementa la interfaz del producto. La trazabilidad vincula cada historia con las responsabilidades del modelo.

## 20. Implementación Android de la segunda entrega

Esta sección documenta lo que la aplicación implementa en la rama `develop` del repositorio (commit `03c1599`). El diseño propuesto para la segunda entrega se contrastó con el código: donde difieren, esta sección describe lo implementado. El modelo conceptual de las secciones 1 a 19 no cambia salvo lo indicado en la sección 20.6.

### 20.1 Vistas del módulo

Cada vista muestra en verde las clases del código y en blanco las clases conceptuales o externas con las que se relacionan. El código fuente editable de cada una está en `diagramas/` (archivos `.puml`).

**Identidad y sesión**

![Identidad y sesión](https://raw.githubusercontent.com/wiki/PUJ-ICM-1131/Sporthub/diagramas/SportHub-Movil-1-Identidad.png)

**Ubicación, mapa y ruta**

![Ubicación, mapa y ruta](https://raw.githubusercontent.com/wiki/PUJ-ICM-1131/Sporthub/diagramas/SportHub-Movil-2-Ubicacion-y-ruta.png)

**Brújula y sensores**

![Brújula y sensores](https://raw.githubusercontent.com/wiki/PUJ-ICM-1131/Sporthub/diagramas/SportHub-Movil-3-Brujula.png)

**Fotografías, notificaciones y comunidades**

![Fotografías, notificaciones y comunidades](https://raw.githubusercontent.com/wiki/PUJ-ICM-1131/Sporthub/diagramas/SportHub-Movil-4-Fotos-y-avisos.png)

### 20.2 Correspondencia entre el modelo y el código

| Modelo conceptual | Código | Observación |
|---|---|---|
| `Usuario`, `Deportista`, `CuentaEstablecimiento`, `Administrador` | `Cuenta` y `Rol` | El rol es un valor (`DEPORTISTA`, `ESTABLECIMIENTO`, `ADMINISTRADOR`) en lugar de una subclase. `Cuenta.uid` corresponde a `Usuario.firebaseUid`. |
| `Establecimiento` | `Negocio` | Conserva latitud y longitud; su estado es `VALIDADO`, `PENDIENTE` o `RECHAZADO`. |
| `ActividadReservable`, `EspacioDeportivo`, `ClaseGrupal` | `Actividad` y `TipoActividad` | La modalidad es `ESPACIO` o `CLASE`. Una actividad admite hasta 8 fotografías y la primera es la portada. |
| `Ubicacion` | `Coordenada` | `Origen` y `PosicionActual` representan el punto de partida y la lectura del dispositivo. |
| Ruta del diseño propuesto | `Trayecto` y `ModoViaje` | Los modos son `CAMINANDO`, `BICICLETA` y `CARRO`. |
| `FiltroBusqueda` | `CriteriosBusqueda` y `Filtros` | Categoría, precio máximo y radio (2, 5, 10 o 20 km). |
| `CheckIn.foto` | `Reserva.llegada` y `Reserva.fotoLlegada` | La fotografía de llegada es opcional. |
| `ComunidadPrivada`, `InvitacionComunidad` | `Comunidad`, `Comunidades`, `InvitacionComunidad` y `EstadoInvitacion` | La invitación pasa de `PENDIENTE` a `ACEPTADA` o `RECHAZADA`; solo la responde la persona invitada y una sola vez. |
| `Notificacion` | `Notificacion` y `Notificaciones` | Los avisos se muestran dentro de la aplicación y como notificaciones del sistema. |
| `ProveedorAutenticacion` | `Autenticacion` | Se apoya en Firebase Authentication. |
| `RecursosMoviles` | `RastreadorUbicacion`, `SensoresBrujula`, `SelectorFoto`, `FotosLocales`, `AvisosSistema` y `PermisoSistema` | El contrato conceptual se reparte entre componentes pequeños. |

### 20.3 Diferencias respecto al diseño propuesto

| Diseño propuesto | Implementación final |
|---|---|
| `AutenticacionViewModel` | Objeto `Autenticacion`, `SesionViewModel` y un ViewModel por pantalla de acceso (`LoginViewModel`, `RegistroDeportistaViewModel`, `RegistroEstablecimientoViewModel`, `RecuperarViewModel`). |
| `MapaViewModel` | Objetos `Ubicacion`, `Trayectos` y `Filtros`, que exponen `StateFlow` a `MapaScreen` y `RutaScreen`. |
| `BrujulaViewModel` | Clase `SensoresBrujula` con su `EstadoSensores`, usada desde `BrujulaScreen`. |
| `FotosViewModel` | Objeto `FotosLocales` y el componente `SelectorFoto`. |
| `LecturaUbicacion` | `PosicionActual`, con instante, precisión y la regla `esFiable`. |
| `Ruta` y `ModoRuta` con un solo valor `A_PIE` | `Trayecto` y `ModoViaje` con tres modos. |
| `EstadoSeguimiento` y `EstadoPermisoUbicacion` | No existen como clases. El estado vive en los `StateFlow` de `Ubicacion` y `Trayectos`, y los permisos se consultan con Accompanist en los componentes de pantalla. |
| `EstadoOrientacion` | `EstadoSensores`. El rumbo hacia el destino se calcula en `BrujulaScreen` con `CalculosBrujula`. |
| Rol almacenado sin autorización de servidor | El perfil y el rol se guardan en Cloud Firestore y las reglas impiden crear administradores o cambiar el rol desde la aplicación. |

### 20.4 Qué es real y qué es simulado

> En la entrega final los datos simulados de esta tabla pasaron a Cloud Firestore; ver la sección 21.3.

| Componente | Estado en la segunda entrega |
|---|---|
| Registro, acceso, restauración de sesión, cierre de sesión y recuperación de acceso por correo | Reales, con Firebase Authentication. |
| Perfil y rol de cada cuenta | Reales, en la colección `usuarios/{uid}` de Cloud Firestore. La aplicación escucha esa colección para mantener la lista de cuentas que usan contactos, chats, comunidades e invitaciones. |
| Mapa y rutas | Reales con Mapbox cuando hay token público; sin token se muestra un mapa simplificado y la ruta es una línea recta estimada (`Trayecto.estimado`). |
| Posición, brújula, cámara, galería y notificaciones del sistema | Reales, con los servicios del dispositivo. |
| Catálogo, reservas, pagos, reembolsos, transferencias, chats, comunidades, invitaciones, reseñas, reportes y lista de avisos | Simulados con datos de demostración que viven en memoria. |
| Fotografías | Se guardan en el almacenamiento privado de la aplicación y no se suben a ningún servidor. |

### 20.5 Permisos

| Recurso | Permiso | Cuándo se solicita y qué ocurre si se deniega |
|---|---|---|
| Ubicación | `ACCESS_FINE_LOCATION` y `ACCESS_COARSE_LOCATION` | `PermisoSistema` lo solicita al entrar al mapa, a la ruta y a la brújula. Mapa y ruta aceptan ubicación aproximada o precisa; la brújula exige la precisa. Si se deniega, se descarta la posición y con el mapa de Mapbox el origen puede marcarse manualmente. Un botón de ajustes lleva a la configuración de la aplicación, o a la de ubicación si el servicio está apagado. |
| Cámara | `CAMERA` | `SelectorFoto` lo solicita al elegir la cámara, explica el motivo si hace falta y, si la denegación se recuerda, ofrece abrir los ajustes. |
| Galería | Ninguno | Se usa el Photo Picker del sistema, limitado a imágenes. |
| Notificaciones | `POST_NOTIFICATIONS` (Android 13 o superior) | Se solicita una vez al iniciar sesión. Sin permiso, los avisos siguen disponibles dentro de la aplicación. |
| Acelerómetro y magnetómetro | Ninguno | Si falta alguno, la brújula informa que los sensores no están disponibles y no muestra rumbo. |

La posición se actualiza solo mientras la pantalla está visible: `SeguimientoUbicacion` inicia las actualizaciones al reanudar y las detiene al pausar o salir. `SensoresBrujula` también libera sus listeners al pausar.

### 20.6 Cambios al modelo conceptual en la versión 1.3

- `Usuario` añade `firebaseUid`, único.
- Se retira `RecuperacionAcceso`: Firebase envía el correo de recuperación y el modelo no conserva tokens. El contrato `ProveedorAutenticacion` pasa de `sustituirCredencial` a `enviarRecuperacion`.
- `ActividadReservable` añade `fotos`, hasta 8 en orden; la primera es la portada.
- `ComunidadPrivada` añade `foto` opcional y `editarDatos` la recibe.
- El modelo pasa de 39 a 38 clases de dominio y valores.

### 20.7 Pruebas automáticas

El proyecto incluye pruebas unitarias en `app/src/test`: `CalculosBrujulaTest` (cálculo de ángulos y rumbo), `GeoTest` (distancias, trazado y vigencia de la ruta), `PosicionActualTest` (lecturas fiables y rumbo según la posición) e `InvitacionComunidadTest` (aceptar, rechazar y responder una sola vez).

## 21. Implementación de la entrega final (multiusuario)

Esta sección documenta las clases que la entrega final agrega en la rama `develop` (commit `8fddf86`). Las secciones 1 a 20 siguen vigentes salvo lo indicado en 21.3 y 21.5. Las vistas se escriben en Mermaid y GitHub las dibuja en la página; como en la sección 20, cada vista muestra las clases del código y las externas con las que se relacionan.

### 21.1 Vista: datos en la nube y sincronización

```mermaid
classDiagram
    direction LR
    class Nube {
        <<object>>
        +db FirebaseFirestore
        +errores SharedFlow~String~
        +uid() String
        +escribir(escrituras) void
        +agrupar(condiciones, silencioso, bloque) T
        +confirmarOperacion(bloque) T
        +ejecutar(mensaje, bloque) void
    }
    class Escritura {
        <<sealed>>
    }
    class Crear
    class Mezclar
    class Actualizar
    class Borrar
    class Condicion {
        <<sealed>>
        +ruta String
    }
    class Igual {
        +campo String
        +esperado Any
    }
    class Menor {
        +campo String
        +limite Long
    }
    class ConflictoException
    class Sincronizacion {
        <<object>>
        +iniciar(scope, cuenta) void
        +reiniciar() void
        +detener() void
    }
    class Mapeos {
        <<object>>
        +negocio(doc) Negocio
        +actividad(doc) Actividad
        +solicitud(doc) Solicitud
        +reserva(doc) Reserva
        +pago(doc) Pago
        +transferencia(doc) TransferenciaLeida
        +mapa(modelo) Map
    }
    class FotosRemotas {
        <<object>>
        +version StateFlow~Int~
        +iniciar(context) void
        +subir(uri, reservaId) String
        +subirTodas(uris) List~String~
        +resolver(referencia) String
        +esReferencia(valor) Boolean
    }
    class Semilla {
        <<object>>
        +cargarSiHaceFalta(scope, cuenta) void
    }
    class SesionViewModel
    class Almacenes {
        <<domain>>
        Reservas, Transferencias, Mensajes
        Comunidades, Notificaciones, Resenas
        Reportes, Negocios
    }
    class CloudFirestore {
        <<Firebase>>
    }
    Escritura <|-- Crear
    Escritura <|-- Mezclar
    Escritura <|-- Actualizar
    Escritura <|-- Borrar
    Condicion <|-- Igual
    Condicion <|-- Menor
    Nube ..> Escritura : confirma en lote
    Nube ..> Condicion : verifica en transacción
    Nube ..> ConflictoException : lanza
    SesionViewModel --> Sincronizacion : inicia y detiene
    SesionViewModel --> Semilla : administrador
    Sincronizacion --> Mapeos : documento a modelo
    Sincronizacion --> Almacenes : carga StateFlow
    Almacenes --> Nube : escriben
    Almacenes --> Mapeos : modelo a documento
    Almacenes --> FotosRemotas : fotos compartidas
    Nube --> CloudFirestore
    Sincronizacion --> CloudFirestore : listeners por rol
    FotosRemotas --> CloudFirestore : fotos y fotosPrivadas
```

### 21.2 Vista: encuentros y posición en tiempo real

```mermaid
classDiagram
    direction LR
    class Encuentros {
        <<object>>
        +SEGUNDOS_EN_VIVO = 60
        +SEGUNDOS_VIGENCIA = 300
        +idDe(origenId) String
        +abrir(origenTipo, origenId) String
        +observar(id) Flow~Encuentro~
        +observarPosiciones(id, sesion, participantes) Flow~List~
        +publicarPosicion(id, sesion, lat, lng, precision) void
        +dejarDeCompartir(id, sesion) void
        +proponerPunto(id, lat, lng) void
        +finalizar(id) void
    }
    class Encuentro {
        +id String
        +origenTipo OrigenEncuentro
        +origenId String
        +creadorId String
        +estado EstadoEncuentro
        +punto PuntoReunion
        +sesion String
    }
    class PosicionCompartida {
        +uid String
        +latitud Double
        +longitud Double
        +precisionMetros Float
        +actualizadaEn Long
        +enVivo(ahora) Boolean
        +vigente(ahora) Boolean
    }
    class PuntoReunion {
        +latitud Double
        +longitud Double
        +autorId String
    }
    class OrigenEncuentro {
        <<enumeration>>
        CHAT
        COMUNIDAD
    }
    class EstadoEncuentro {
        <<enumeration>>
        ABIERTO
        FINALIZADO
    }
    class LogicaEncuentro {
        <<object>>
        +lecturaUtil(posicion, ahora, ubicacionActiva) Boolean
        +debePublicar(...) Boolean
        +estado(posicion, ahora) EstadoPosicion
        +visibles(...) List
        +puedeFinalizar(encuentro, usuarioId, adminComunidad) Boolean
    }
    class EstadoPosicion {
        <<enumeration>>
        EN_VIVO
        DESACTUALIZADA
        VENCIDA
    }
    class AccesoEncuentros {
        <<object>>
        +permite(rol, activa, usuarioId, miembros, comunidad, deportistas) Boolean
        +puedeEntrar(origenId, usuarioId) Boolean
    }
    class EncontrarnosScreen {
        <<Compose>>
    }
    class RastreadorUbicacion
    class MapaMapbox {
        <<Compose>>
    }
    class Notificaciones {
        <<object>>
    }
    Encuentro --> OrigenEncuentro
    Encuentro --> EstadoEncuentro
    Encuentro --> "0..1" PuntoReunion
    Encuentros ..> Encuentro : observa
    Encuentros ..> PosicionCompartida : publica y observa
    LogicaEncuentro ..> EstadoPosicion
    EncontrarnosScreen --> Encuentros
    EncontrarnosScreen --> LogicaEncuentro
    EncontrarnosScreen --> AccesoEncuentros
    EncontrarnosScreen --> RastreadorUbicacion : posición propia
    EncontrarnosScreen --> MapaMapbox : marcadores con nombre
    EncontrarnosScreen --> Notificaciones : aviso del punto
```

### 21.3 Qué es real y qué es simulado en la entrega final

| Componente | Estado |
|---|---|
| Registro, acceso, sesión y recuperación por correo | Reales, con Firebase Authentication. |
| Catálogo, solicitudes, reservas, pagos, reembolsos, transferencias, chats, comunidades, invitaciones, reseñas, reportes y avisos | Reales y compartidos entre usuarios, en Cloud Firestore con escucha en tiempo real. `DatosMock` ya no es la fuente de datos. |
| Posición compartida entre participantes | Real, en `encuentros/{id}/sesiones/{sesion}/posiciones/{uid}`. |
| Notificaciones | Reales entre usuarios: el aviso se guarda en Firestore para el destinatario y su dispositivo lo muestra como notificación del sistema. Sin FCM: no llegan con la aplicación cerrada del todo. |
| Fotografías | Compartidas en las colecciones `fotos` y `fotosPrivadas` (comprimidas a menos de 700 KB) y con caché en el almacenamiento privado. |
| Mapa y rutas | Mapbox con token; sin token, mapa simplificado y ruta estimada en línea recta. |
| Pagos y reembolsos | Simulados: no hay pasarela ni dinero real. |

### 21.4 Correspondencia entre el modelo y el código

| Modelo conceptual | Código | Observación |
|---|---|---|
| `Conversacion`, `Mensaje` | Colección `chats/{id}/mensajes` y almacén `Mensajes` | El chat individual usa el id `uidMenor_uidMayor`; el de comunidad, el id de la comunidad. |
| `Notificacion` | Colección `notificaciones` y almacén `Notificaciones` | `usuarioId` es el destinatario y `autorId` quien origina el evento. |
| Cupos de `HorarioDisponible` (invariantes de la sección 10) | Colección `ocupacion` y condiciones `Igual` y `Menor` de `Nube` | La consistencia ante operaciones concurrentes que pedía la sección 10 se resuelve con transacciones y reglas. |
| Turnos de `Transferencia` | Campo `version` y colección `autorizacionesTransferencia` | Detectan cambios concurrentes y autorizan el cambio de titular. |
| `CheckIn.foto` | Colección `fotosPrivadas` | Solo la leen el titular de la reserva y el establecimiento. |
| `ProveedorAutenticacion` y persistencia | `Autenticacion`, `Nube`, `Sincronizacion` y `firestore.rules` | Las reglas comprueban rol, dueño, miembro y estados válidos en el servidor. |
| Nuevo: encuentro entre participantes | `Encuentro`, `PosicionCompartida`, `PuntoReunion`, `Encuentros` y `AccesoEncuentros` | Ver 21.5. |

### 21.5 Cambios al modelo conceptual en la versión 1.4

- Se agrega **`Encuentro`**, asociado a una `Conversacion` individual o a una `ComunidadPrivada` (0..1 encuentro por cada una). Tiene estado `ABIERTO` o `FINALIZADO`, un creador, una sesión vigente y 0..1 `PuntoReunion`.
- Se agrega **`PosicionCompartida`**: una por participante y por sesión, sin historial de desplazamiento. Existe solo mientras esa persona comparte; está en vivo durante 60 s y deja de mostrarse a los 300 s.
- Se agrega el valor **`PuntoReunion`** (latitud, longitud y autor). Cualquier participante lo reemplaza.
- Invariantes nuevos: solo participan deportistas activos que pertenezcan al chat o a la comunidad; finaliza el encuentro quien lo abrió o el administrador de la comunidad; al finalizar, las posiciones dejan de ser legibles.
- El resto del modelo (38 clases de la sección 1) no cambia. Con estas tres clases, el modelo queda en 41 clases de dominio y valores.

### 21.6 Pruebas automáticas

Además de las pruebas de la sección 20.7, el proyecto incluye `LogicaEncuentroTest`, `AccesoEncuentrosTest`, `PosicionCompartidaTest`, `DestinoNotificacionTest`, `LogicaReservasTest`, `CoincidenciaContactosTest` y `CopiaFotoTest`, para un total de 75 pruebas unitarias. `tools/reglas` contiene 42 pruebas de `firestore.rules` en el emulador de Firestore.
