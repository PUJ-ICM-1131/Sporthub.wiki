# Historias de usuario · SportHub

**Equipo:** Sportec
**Versión:** 1.2 · Especificación de diseño revisada
**Alcance:** aplicación Android de deporte, bienestar y comunidad
**Entrega:** Diseño, semana 8 · 22 de septiembre de 2026

## 1. Resultado de la revisión

El documento contiene **57 historias de usuario**: 8 comunes, 32 de deportista, 13 de establecimiento y 4 de administrador, distribuidas en 8 módulos. Se conservan los identificadores del inventario original y las dos historias añadidas para la fila de reservas.

La revisión cubrió objetivos, actores, precondiciones, flujos, alternativas, reglas y criterios de aceptación. Se verificaron cruces de horarios, capacidad, aceptación antes del pago, vencimientos, cambios de titular, devoluciones, privacidad de comunidades y cierre por el establecimiento.

**Estado documental: preparado para entrega y exposición de las historias de usuario de la entrega de diseño.** Contiene **227 criterios de aceptación especificados**. La verificación del prototipo HTML mediante mocks se documenta por separado en Verificación final (documentación de trabajo local). Las pruebas de Android se realizarán sobre su implementación.

Las decisiones ratificadas por el equipo se distinguen de los criterios de diseño adoptados para concretar la demostración en la sección 5. Estos últimos delimitan esta versión; no se presentan como requisitos originales del curso ni como validación de una plataforma productiva.

Cada historia puede compartir pantallas con otras. El número de historia no establece prioridad ni orden de implementación. Marcador y torneos siguen como ampliaciones futuras y no se incluyen.

## 2. Cómo leer cada historia

| Sección | Propósito |
|---|---|
| Identificación y módulo | Permitir trazabilidad mediante un código estable |
| Historia | Expresar actor, necesidad y beneficio |
| Objetivo y alcance | Delimitar el resultado que persigue la historia |
| Precondiciones | Indicar lo que debe cumplirse antes de iniciar |
| Flujo principal | Describir la secuencia normal de interacción |
| Alternativas y errores | Explicar qué sucede cuando el recorrido normal no aplica |
| Reglas de negocio | Referenciar restricciones compartidas sin duplicarlas |
| Criterios de aceptación | Definir condiciones comprobables con Dado / Cuando / Entonces |
| Resultado | Indicar el estado final observable |
| Dependencias | Relacionar otras historias del mismo proceso; no implica orden estricto de desarrollo |
| Entrega 1 | Identificar pantallas, navegación y mocks de demostración |
| Precisiones de alcance | Indicar decisiones ratificadas y límites del recorrido en esta versión |

### Significado de los identificadores de las historias de usuario

Cada identificador tiene el formato **HU-[grupo][número]**. **HU** significa «historia de usuario», la letra indica el grupo al que pertenece y el número es su consecutivo dentro de ese grupo.

| Identificador | Significado |
|---|---|
| **HU-C** | Historias de funciones comunes y acceso. El actor específico se indica en cada historia; C no representa un rol adicional. |
| **HU-D** | Historias del deportista. |
| **HU-E** | Historias del establecimiento. |
| **HU-A** | Historias del administrador. |

Por ejemplo, **HU-D09** identifica la novena historia del grupo Deportista. El número no indica prioridad ni orden de implementación.

## 3. Reglas de negocio compartidas

| Código | Regla | Base |
|---|---|---|
| RN01 | Cada cuenta tiene un único rol. Deportista y establecimiento requieren cuentas independientes. Cada rol accede a su interfaz y datos autorizados. No se ofrece autorregistro público de administradores. | Rol único acordado; restricción de alta administrativa propuesta operativa |
| RN02 | Público de 18 años en adelante, inicio en Bogotá y posibilidad de otras ciudades o pueblos. Se mantienen fútbol, pádel, tenis, baloncesto, natación y squash; gimnasios, CrossFit, yoga, pilates, boxeo y entrenamiento funcional. | Acordada |
| RN03 | El establecimiento debe validarse antes de publicar. Se contempla revisión administrativa o consulta simulada de NIT y otros datos. La simulación no certifica existencia o legalidad reales. | Acordada; detalle PV09 |
| RN04 | Un deportista puede tener varias reservas sin superposición; se permiten horarios consecutivos. La elegibilidad se revisa al solicitar, aceptar y confirmar. Si deja de ser elegible se notifica y se propone al siguiente. | Acordada; criterios de diseño en PV02 |
| RN05 | El mismo espacio no se sobreasigna y las clases respetan su capacidad. Los apartados de pago cuentan como disponibilidad comprometida. | Un cupo por deportista ratificado; capacidad según PV03 |
| RN06 | Las solicitudes se ordenan por llegada. Ante retiro, rechazo, incompatibilidad o vencimiento se propone automáticamente al siguiente; cada nuevo turno requiere aceptación del establecimiento antes del pago. | Acordada |
| RN07 | El establecimiento configura el plazo máximo de pago. Comienza al aceptar la solicitud; durante su vigencia el recurso queda apartado. Sin pago exitoso, vence y pierde el turno. El límite efectivo nunca excede el inicio de la actividad; desde ese inicio no se paga. | Acordada; detalle PV04 |
| RN08 | Cada transición relevante genera avisos a sus participantes: aceptación y vencimiento al deportista, pago a ambas partes, y avance al establecimiento con solicitante anterior y siguiente. Los demás deportistas no ven identidades de terceros en la fila. | Eventos acordados; privacidad y deduplicación propuestas operativas |
| RN09 | El negocio configura cancelación, porcentaje de devolución, transferibilidad y otras condiciones, visibles antes de reservar y pagar. | Acordada; detalle PV05 |
| RN10 | Pagos y reembolsos son simulados. La devolución se registra hacia el medio de origen y se notifica cuando el establecimiento la realiza, no solo cuando queda pendiente. | Acordada |
| RN11 | Una reserva transferible se publica para interesados; requiere aceptación del destinatario y aprobación del establecimiento. Se simulan pago del destinatario y devolución aplicable al propietario. | Acordada |
| RN12 | Una transferencia no debe generar dos titulares ni dos devoluciones. El cambio de titular ocurre tras el pago exitoso; solo un interesado puede tener turno de pago activo por reserva. | Acordada |
| RN13 | Hay chats entre deportistas y atención con negocios. Las comunidades son privadas: el creador administra invitaciones e integrantes y los invitados deciden si entran. | Acordada; detalle PV07 |
| RN14 | Check-in por cercanía y fotografía de llegada forman parte del diseño; no sustituyen pago ni confirmación de reserva. | Funciones acordadas; detalle PV08 |
| RN15 | El horario tiene inicio y fin. Al terminar se informa fin de tiempo; el establecimiento confirma cierre y puede enviar aviso de salida. No se exige confirmación del deportista ni se amplía el horario automáticamente. | Acordada; elegibilidad de reseña PV08 |
| RN16 | Ubicación, mapas, sensores, cámara, galería, contactos y notificaciones se usan en sus contextos y con permisos cuando correspondan. Se muestran alternativas ante permisos denegados o recursos no disponibles. | Acordada |
| RN17 | La entrega 1 usa mocks de autenticación y backend y operaciones financieras ficticias. Las pantallas distinguen carga, éxito, error y vacío cuando aplican. No se requieren credenciales o datos financieros reales. | Enunciado de entrega y decisiones del equipo |
| RN18 | Reportes y moderación tienen responsable, motivo y resultado. Un reporte no prueba por sí solo una infracción ni genera sanción automática. | Función acordada; alcance de diseño PV10 |

## 4. Estados y secuencias del diseño

Los nombres son etiquetas funcionales propuestas para las pantallas; no imponen todavía enums ni un modelo de base de datos.

### Solicitud y reserva

1. **En fila / pendiente de aceptación:** solicitud registrada, sin pago habilitado.
2. **Aceptada, pendiente de pago:** el establecimiento aceptó; recurso apartado y vencimiento visible.
3. **Confirmada:** pago simulado exitoso dentro del plazo.
4. **Rechazada:** el establecimiento no aceptó; no se habilita pago.
5. **Vencida:** no pagó a tiempo; el siguiente pasa automáticamente a revisión del establecimiento.
6. **Cancelada:** cancelación registrada según las condiciones aplicables.

La publicación de una transferencia y el cierre de una actividad son procesos relacionados, no sustitutos del estado de pago.

### Actividad

- **Programada:** reserva confirmada cuyo inicio aún no llega.
- **En horario:** transcurre el intervalo reservado; por sí solo no prueba presencia física.
- **Horario finalizado, pendiente de cierre:** llegó la hora final, pero el establecimiento no confirmó cierre.
- **Cerrada por el establecimiento:** confirmación explícita de finalización.

### Transferencia — flujo acordado

Publicada → interesados en orden de llegada → establecimiento aprueba al siguiente → destinatario paga dentro del plazo configurado → cambio de titular → devolución aplicable al propietario. Si vence el plazo, avanza al siguiente interesado y se requiere nueva aprobación. El reembolso puede seguir pendiente aunque se haya completado el cambio de titular. Rechazo o fallo de pago conserva el propietario original. Un intento fallido dentro del plazo permite reintentar sin saltar al siguiente todavía.

### Ejemplo de fila acordada

Juan Carlos solicita primero un espacio. El establecimiento acepta y se inicia el plazo configurado. Si Juan Carlos no paga, su solicitud vence. Se informa al establecimiento del vencimiento y del siguiente solicitante. El siguiente no puede pagar hasta que el establecimiento lo acepte; en ese momento comienza un nuevo plazo. No se elige ganador por quién paga antes saltándose un turno vigente.

## 5. Decisiones y límites de esta versión

**Ratificada** identifica una decisión confirmada por el equipo en la revisión. **Criterio de diseño** identifica una elección concreta de esta especificación para hacer demostrables las historias; no atribuye al equipo una aprobación previa ni agrega integraciones reales. Los códigos PV se conservan para mantener la trazabilidad de la revisión.

| ID | Tema | Definición y base |
|---|---|---|
| PV01 | Recuperación | Criterio de diseño: enlace ficticio vigente/vencido, de un solo uso; al cambiar contraseña, la nueva funciona y la anterior no. Se conserva HU-C04 en el inventario |
| PV02 | Cruces y fila | Ratificada: horarios consecutivos permitidos, revalidación al aceptar; rechazo, retiro o incompatibilidad avisan al usuario y proponen al siguiente para aprobación. Criterio de diseño: solicitudes pendientes no apartan disponibilidad; las confirmadas y los turnos aceptados sí cuentan como compromisos |
| PV03 | Cupos | Ratificada: un cupo por deportista y clase. Se conserva capacidad descontando confirmaciones y apartados vigentes. La demo utiliza recursos identificados para evitar sobreasignación |
| PV04 | Tiempo y medios de pago | Ratificada: plazo configurable y ningún pago desde el inicio de actividad. Criterio de diseño: vence en el instante límite, que es el menor entre aceptación más plazo e inicio; un pago exitoso anterior al límite confirma una sola vez. Medios ficticios: tarjeta, transferencia bancaria y billetera digital; no se integran marcas ni pasarelas reales |
| PV05 | Condiciones y devolución | Ratificada: se conservan condiciones conocidas al solicitar; el negocio configura plazo de devolución y se calcula importe según esas condiciones, también en transferencias. Criterio de diseño: configuración por servicio; las condiciones adicionales se muestran como texto |
| PV06 | Transferencias | Ratificada: interesados por llegada, aprobación, plazo configurable, cambio de titular tras pago exitoso y avance al siguiente al vencer. Criterio de diseño: una publicación y un turno activo por reserva; el reembolso pendiente no revierte una transferencia exitosa |
| PV07 | Comunidades | Ratificada: sucesor que acepta antes de la salida del creador. Criterios de diseño: miembros vigentes ven el historial; salir retira acceso y conserva mensajes compartidos; usuarios y contactos de demo, invitaciones externas sin envío real; eliminación del grupo fuera de esta versión |
| PV08 | Llegada y reseñas | Check-in y fotografía recomendados, no obligatorios para reseñar. La reserva debe estar cerrada por el establecimiento. Criterios de diseño: radio y ventana de check-in configurables; una reseña de 1 a 5 por reserva, sin edición posterior; sin recorrido de cierre anticipado ni clasificación específica de inasistencia |
| PV09 | Validación y edición de negocio | Criterios de demo: nombre, NIT, contacto y ubicación obligatorios; coincidencia completa en catálogo ficticio valida por la vía simulada; resultado inconcluso pasa a revisión administrativa. No se certifica legalidad real. Se edita la ficha del negocio sin cambio de NIT ni gestión de múltiples sedes en esta versión. Cambios de servicios no alteran compromisos vigentes |
| PV10 | Moderación | Criterios de diseño: motivos de información incorrecta, contenido inapropiado o problema de interacción. Acciones: descartar o retirar contenido con justificación. Se notifica al reportante y al autor cuando se retira contenido. Sanciones de cuenta y apelaciones quedan fuera de esta versión |

Los parámetros de ejemplo no son plazos universales. Si se muestra un plazo de pago de 10 minutos, es un valor ficticio configurado por el establecimiento de demostración.

## 6. Índice de historias

### 1. Cuentas y acceso · 6 historias

| ID | Historia |
|---|---|
| [HU-C01](#hu-c01) | Registrarse como deportista |
| [HU-C02](#hu-c02) | Registrar un establecimiento |
| [HU-C03](#hu-c03) | Iniciar sesión según el rol |
| [HU-C04](#hu-c04) | Recuperar el acceso |
| [HU-C05](#hu-c05) | Actualizar el perfil |
| [HU-C06](#hu-c06) | Cerrar sesión |

### 2. Descubrimiento · 5 historias

| ID | Historia |
|---|---|
| [HU-D01](#hu-d01) | Explorar categorías |
| [HU-D02](#hu-d02) | Buscar y filtrar actividades |
| [HU-D03](#hu-d03) | Consultar establecimiento y servicio |
| [HU-D04](#hu-d04) | Consultar horarios y cupos |
| [HU-D05](#hu-d05) | Explorar establecimientos en el mapa |

### 3. Reservas, pagos y fila · 8 historias

| ID | Historia |
|---|---|
| [HU-D06](#hu-d06) | Solicitar un espacio completo |
| [HU-D07](#hu-d07) | Solicitar un cupo en una clase |
| [HU-D08](#hu-d08) | Consultar estado de solicitudes |
| [HU-D09](#hu-d09) | Pagar una reserva aceptada |
| [HU-D10](#hu-d10) | Consultar reservas e historial |
| [HU-D11](#hu-d11) | Cancelar una reserva |
| [HU-D12](#hu-d12) | Consultar un reembolso |
| [HU-D32](#hu-d32) | Consultar mi turno de reserva |

### 4. Transferencias · 5 historias

| ID | Historia |
|---|---|
| [HU-D13](#hu-d13) | Publicar una reserva transferible |
| [HU-D14](#hu-d14) | Explorar reservas transferibles |
| [HU-D15](#hu-d15) | Aceptar tomar una reserva publicada |
| [HU-D16](#hu-d16) | Pagar una transferencia aprobada |
| [HU-D17](#hu-d17) | Seguir una transferencia |

### 5. Comunicación y comunidades · 9 historias

| ID | Historia |
|---|---|
| [HU-D18](#hu-d18) | Conversar con otros deportistas |
| [HU-D19](#hu-d19) | Contactar al establecimiento |
| [HU-D20](#hu-d20) | Crear una comunidad privada |
| [HU-D21](#hu-d21) | Invitar integrantes |
| [HU-D22](#hu-d22) | Responder una invitación |
| [HU-D23](#hu-d23) | Conversar en una comunidad |
| [HU-D24](#hu-d24) | Administrar la comunidad |
| [HU-D25](#hu-d25) | Salir de una comunidad |
| [HU-D26](#hu-d26) | Invitar desde contactos |

### 6. Experiencia móvil e interacción · 7 historias

| ID | Historia |
|---|---|
| [HU-D27](#hu-d27) | Consultar una ruta |
| [HU-D28](#hu-d28) | Orientarse con brújula |
| [HU-D29](#hu-d29) | Registrar llegada por ubicación |
| [HU-D30](#hu-d30) | Adjuntar fotografía de llegada |
| [HU-D31](#hu-d31) | Calificar después de asistir |
| [HU-C07](#hu-c07) | Consultar notificaciones |
| [HU-C08](#hu-c08) | Reportar una incidencia |

### 7. Gestión del establecimiento · 13 historias

| ID | Historia |
|---|---|
| [HU-E01](#hu-e01) | Consultar y corregir la validación |
| [HU-E02](#hu-e02) | Editar la ficha del negocio |
| [HU-E03](#hu-e03) | Gestionar servicios |
| [HU-E04](#hu-e04) | Gestionar horarios y capacidad |
| [HU-E05](#hu-e05) | Configurar condiciones |
| [HU-E06](#hu-e06) | Aceptar o rechazar solicitudes |
| [HU-E07](#hu-e07) | Consultar agenda y cerrar actividades |
| [HU-E08](#hu-e08) | Consultar pagos de reservas |
| [HU-E09](#hu-e09) | Gestionar reembolsos |
| [HU-E10](#hu-e10) | Aprobar transferencias |
| [HU-E11](#hu-e11) | Responder consultas |
| [HU-E12](#hu-e12) | Consultar y responder reseñas |
| [HU-E13](#hu-e13) | Gestionar el siguiente turno |

### 8. Administración · 4 historias

| ID | Historia |
|---|---|
| [HU-A01](#hu-a01) | Revisar establecimientos pendientes |
| [HU-A02](#hu-a02) | Decidir validación de negocio |
| [HU-A03](#hu-a03) | Consultar reportes |
| [HU-A04](#hu-a04) | Resolver reportes |

## 7. Historias detalladas

## Cuentas y acceso

<a id="hu-c01"></a>

### HU-C01 · Registrarse como deportista

**Módulo:** Cuentas y acceso. **Actor principal:** visitante mayor de edad. **Estado:** Revisada documentalmente.

**Historia**

Como visitante mayor de edad, quiero crear una cuenta de deportista para reservar actividades y participar en comunidades.

**Objetivo y alcance**

Comprende el formulario de registro, la validación de datos y la creación de una cuenta exclusivamente de deportista. El acceso posterior se describe en HU-C03.

**Precondiciones**

- No existe una sesión activa.
- La persona dispone de un correo y cumple la edad mínima.

**Flujo principal**

1. Abre el registro y elige Deportista.
2. Ingresa nombre, correo, contraseña y datos para declarar su edad.
3. Revisa y envía el formulario.
4. El sistema valida los datos y crea la cuenta con rol Deportista.
5. Se muestra confirmación y acceso al inicio de sesión.

**Alternativas y errores**

- Correo ya registrado: se informa y no se duplica la cuenta.
- Edad inferior a 18 años o campos inválidos: se impide el registro y se identifican los campos.
- Fallo simulado: se conserva lo necesario para corregir y reintentar, sin mostrar la contraseña.

**Reglas de negocio**

RN01, RN02, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado datos válidos de una persona adulta, cuando envía el registro, entonces se crea una cuenta exclusivamente de deportista.
- **CA-02:** Dado una edad declarada inferior a 18, cuando intenta registrarse, entonces se impide continuar y se explica el requisito.
- **CA-03:** Dado un correo existente, cuando envía el formulario, entonces no se crea una segunda cuenta.

**Resultado / poscondición**

Cuenta de deportista creada; ningún establecimiento se registra con esa cuenta.

**Dependencias y relaciones**

[HU-C03](#hu-c03).

**Entrega 1: pantallas, navegación y simulación**

Registro de deportista; éxito, validación de edad y correo duplicado. Mock de creación de cuenta. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

La forma de acreditar edad y los campos definitivos se validarán con el equipo; la demo usará una declaración o fecha ficticia.

---

<a id="hu-c02"></a>

### HU-C02 · Registrar un establecimiento

**Módulo:** Cuentas y acceso. **Actor principal:** representante de un establecimiento. **Estado:** Revisada documentalmente.

**Historia**

Como representante de un establecimiento, quiero crear su cuenta e identificar el negocio para solicitar su validación antes de ofrecer servicios.

**Objetivo y alcance**

Comprende el alta de la cuenta y la solicitud de validación del negocio. La revisión y decisión del administrador pertenecen a HU-A01 y HU-A02.

**Precondiciones**

- No existe una sesión activa.
- El representante dispone de los datos del negocio.

**Flujo principal**

1. Elige registro de Establecimiento.
2. Ingresa datos de cuenta y del negocio, incluido NIT y ubicación.
3. Selecciona revisión administrativa o consulta simulada disponible.
4. Envía la solicitud.
5. El sistema registra el estado de validación y muestra los pasos siguientes.

**Alternativas y errores**

- Datos incompletos: se señalan antes de enviar.
- Resultado simulado no concluyente: se informa que la validación está pendiente.
- Datos duplicados: se solicita revisión y no se publica otra ficha automáticamente.

**Reglas de negocio**

RN01, RN03, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un registro completo, cuando se solicita revisión manual, entonces el negocio queda pendiente y sin oferta pública.
- **CA-02:** Dado una consulta simulada no concluyente, cuando se recibe su resultado, entonces no se declara validado el negocio.
- **CA-03:** Dado una cuenta de deportista, cuando intenta publicar un negocio, entonces se informa que necesita una cuenta independiente.

**Resultado / poscondición**

Cuenta con rol Establecimiento y resultado o solicitud de validación; no se publica oferta mientras no esté validada.

**Dependencias y relaciones**

[HU-E01](#hu-e01), [HU-A01](#hu-a01), [HU-A02](#hu-a02).

**Entrega 1: pantallas, navegación y simulación**

Registro de negocio y consulta NIT con resultados ficticios: válido, no encontrado y revisión pendiente. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Criterio de demo: nombre del negocio, NIT, ubicación y contacto obligatorios; coincidencia completa en el catálogo ficticio habilita validación simulada. Resultado inconcluso pasa a revisión administrativa.

---

<a id="hu-c03"></a>

### HU-C03 · Iniciar sesión según el rol

**Módulo:** Cuentas y acceso. **Actor principal:** usuario registrado. **Estado:** Revisada documentalmente.

**Historia**

Como usuario registrado, quiero autenticarme para acceder a las funciones de mi cuenta.

**Objetivo y alcance**

Comprende validar credenciales y abrir la interfaz del rol registrado. No incluye crear cuentas ni cambiar su rol.

**Precondiciones**

- Existe una cuenta de demostración.
- No hay una sesión activa.

**Flujo principal**

1. Abre inicio de sesión.
2. Introduce sus credenciales ficticias.
3. El sistema valida la cuenta y obtiene su rol.
4. Abre la interfaz de ese rol y muestra las restricciones de validación del negocio si corresponden.

**Alternativas y errores**

- Credenciales incorrectas: se muestra error sin abrir sesión.
- Cuenta de demostración inactiva: se informa que no tiene acceso.
- Servicio simulado no disponible: se ofrece reintento.

**Reglas de negocio**

RN01, RN03, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una cuenta de deportista válida, cuando inicia sesión, entonces abre su interfaz de deportista.
- **CA-02:** Dado una cuenta de establecimiento pendiente, cuando inicia sesión, entonces puede consultar validación sin publicar servicios.
- **CA-03:** Dado credenciales incorrectas, cuando intenta acceder, entonces la sesión no se inicia.

- **CA-04:** Dado una sesión de deportista válida, cuando intenta abrir una función exclusiva de establecimiento, entonces se rechaza el acceso aunque conozca su enlace.

**Resultado / poscondición**

Sesión iniciada y navegación limitada a su rol.

**Dependencias y relaciones**

[HU-C01](#hu-c01), [HU-C02](#hu-c02), [HU-C06](#hu-c06).

**Entrega 1: pantallas, navegación y simulación**

Login y destinos de los tres roles; mocks de éxito y error. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-c04"></a>

### HU-C04 · Recuperar el acceso

**Módulo:** Cuentas y acceso. **Actor principal:** usuario registrado. **Estado:** Revisada documentalmente.

**Historia**

Como usuario registrado, quiero solicitar recuperación de contraseña para volver a utilizar mi cuenta.

**Objetivo y alcance**

Comprende solicitar recuperación, validar el mecanismo simulado y sustituir la contraseña. El resultado debe comprobarse mediante un nuevo inicio de sesión.

**Precondiciones**

- No tiene acceso a la sesión.
- Está disponible el flujo de recuperación simulado.

**Flujo principal**

1. Elige recuperar acceso.
2. Introduce el correo.
3. El sistema muestra confirmación de solicitud.
4. En el recorrido de demostración abre una recuperación válida.
5. Define una nueva contraseña y regresa al inicio de sesión.

**Alternativas y errores**

- Correo mal formado: se solicita corregirlo.
- Enlace simulado vencido: permite solicitar otro.
- El mensaje de solicitud no revela si existe una cuenta de otra persona.

**Reglas de negocio**

RN01, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una recuperación válida, cuando guarda una contraseña aceptada, entonces la nueva contraseña queda guardada y la anterior deja de ser válida.
- **CA-02:** Dado un enlace vencido, cuando intenta cambiar la contraseña, entonces no se modifica y se ofrece nueva solicitud.
- **CA-03:** Dado un correo mal formado, cuando solicita recuperación, entonces se identifica el error.

- **CA-04:** Dado una recuperación completada, cuando inicia sesión con la nueva contraseña, entonces la autenticación simulada es exitosa.
- **CA-05:** Dado una contraseña ya sustituida, cuando intenta iniciar sesión con la contraseña anterior, entonces se rechaza la autenticación.
- **CA-06:** Dado un enlace de recuperación ya utilizado, cuando intenta usarlo de nuevo, entonces no se modifica otra vez la contraseña.

**Resultado / poscondición**

Recuperación simulada completada o solicitud pendiente, sin cambiar el rol.

**Dependencias y relaciones**

[HU-C03](#hu-c03).

**Entrega 1: pantallas, navegación y simulación**

Solicitud, confirmación y nueva contraseña; sin envío de correo real. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se conserva dentro de las 57 historias. El mecanismo de demostración es un enlace de recuperación ficticio, de un solo uso y con estado vigente o vencido.

---

<a id="hu-c05"></a>

### HU-C05 · Actualizar el perfil

**Módulo:** Cuentas y acceso. **Actor principal:** usuario autenticado. **Estado:** Revisada documentalmente.

**Historia**

Como usuario autenticado, quiero consultar y editar mis datos y fotografía para mantener mi información vigente.

**Objetivo y alcance**

Comprende modificar datos permitidos y fotografía del perfil propio. La identidad y validación del negocio se gestionan en HU-E01 y HU-E02.

**Precondiciones**

- Sesión activa.
- Accede a su propio perfil.

**Flujo principal**

1. Consulta los datos de su perfil.
2. Edita los campos permitidos.
3. Opcionalmente selecciona una foto de galería o toma una fotografía.
4. Previsualiza y guarda.
5. El sistema confirma y muestra el perfil actualizado.

**Alternativas y errores**

- Cancela la selección: mantiene la foto anterior.
- Permiso necesario denegado: permite continuar sin cambiar la fotografía.
- Datos inválidos o fallo al guardar: no informa éxito y conserva la edición recuperable.

**Reglas de negocio**

RN01, RN16, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un perfil propio, cuando guarda un nombre válido, entonces el nuevo nombre aparece al reabrirlo.
- **CA-02:** Dado un permiso de cámara denegado, cuando intenta cambiar la foto, entonces puede conservar su foto y editar otros datos.
- **CA-03:** Dado una cuenta de deportista, cuando consulta edición, entonces no existe una opción para convertirse en establecimiento.

- **CA-04:** Dado un guardado fallido, cuando vuelve a abrir su perfil, entonces se mantienen los últimos datos guardados correctamente.

**Resultado / poscondición**

Perfil actualizado sin modificación del rol.

**Dependencias y relaciones**

[HU-C03](#hu-c03).

**Entrega 1: pantallas, navegación y simulación**

Perfil editable y selector de origen de foto; datos ficticios y estados de permisos. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-c06"></a>

### HU-C06 · Cerrar sesión

**Módulo:** Cuentas y acceso. **Actor principal:** usuario autenticado. **Estado:** Revisada documentalmente.

**Historia**

Como usuario autenticado, quiero finalizar mi sesión para evitar que otra persona use mi cuenta.

**Objetivo y alcance**

Comprende terminar la sesión y evitar acceso posterior a vistas privadas desde la navegación anterior. No elimina la cuenta.

**Precondiciones**

- Existe una sesión activa.

**Flujo principal**

1. Abre las opciones de cuenta.
2. Selecciona cerrar sesión.
3. El sistema termina la sesión.
4. Regresa al inicio de sesión y restringe las pantallas privadas.

**Alternativas y errores**

- Fallo remoto simulado: el cierre local no debe mantener acceso privado.
- Intento de regresar con Atrás: se solicita iniciar sesión.

**Reglas de negocio**

RN01, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una sesión activa, cuando cierra sesión, entonces se muestra el inicio de sesión.
- **CA-02:** Dado una sesión cerrada, cuando presiona Atrás, entonces no reaparece información privada.
- **CA-03:** Dado una sesión cerrada, cuando quiere volver a operar, entonces debe autenticarse.

**Resultado / poscondición**

Sesión cerrada; historial y datos del negocio no se eliminan.

**Dependencias y relaciones**

[HU-C03](#hu-c03).

**Entrega 1: pantallas, navegación y simulación**

Acción de cerrar sesión y retorno al login. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

## Descubrimiento

<a id="hu-d01"></a>

### HU-D01 · Explorar categorías

**Módulo:** Descubrimiento. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero explorar deportes y bienestar para encontrar una actividad de mi interés.

**Objetivo y alcance**

Comprende explorar las doce categorías y sus servicios publicados. El filtrado detallado y la ficha se describen en HU-D02 y HU-D03.

**Precondiciones**

- Sesión de deportista activa.
- Catálogo de demostración disponible.

**Flujo principal**

1. Abre Explorar.
2. Consulta las categorías deportivas y de bienestar.
3. Selecciona una categoría.
4. Visualiza los servicios publicados de esa categoría.
5. Abre una opción para conocer su detalle.

**Alternativas y errores**

- Categoría sin oferta: se muestra estado vacío y permite cambiar categoría.
- Error de carga: permite reintentar.

**Reglas de negocio**

RN02, RN03, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado el catálogo, cuando abre categorías, entonces encuentra los seis deportes y seis categorías de bienestar acordados.
- **CA-02:** Dado una categoría seleccionada, cuando carga el listado, entonces solo se muestran servicios de esa categoría y oferta validada.
- **CA-03:** Dado una categoría sin servicios, cuando la selecciona, entonces se explica que no hay resultados.

**Resultado / poscondición**

Categoría seleccionada y servicios correspondientes visibles.

**Dependencias y relaciones**

[HU-C03](#hu-c03), [HU-D03](#hu-d03).

**Entrega 1: pantallas, navegación y simulación**

Inicio de catálogo, doce categorías y listado vacío con mock. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d02"></a>

### HU-D02 · Buscar y filtrar actividades

**Módulo:** Descubrimiento. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero buscar actividades por ubicación, horario, precio y calificación para comparar opciones adecuadas a mis preferencias.

**Objetivo y alcance**

Comprende combinar y limpiar criterios de búsqueda y consultar sus resultados. Buscar no aparta horarios ni crea solicitudes.

**Precondiciones**

- Acceso al catálogo.
- Hay servicios con atributos de búsqueda.

**Flujo principal**

1. Escribe una búsqueda o abre filtros.
2. Define el centro de búsqueda: ubicación autorizada o punto de referencia manual; la demo permite elegir un punto de referencia o coordenadas manuales en Bogotá.
3. Selecciona radio de 3, 5, 10 o 20 km, o Sin límite de distancia, y los criterios de fecha, horario, actividad, precio y calificación.
4. Aplica los filtros combinados y consulta actividades con disponibilidad; buscar no aparta cupos.
5. Revisa resultados, distancia geográfica al centro y criterios activos.
6. Abre el mapa para consultar el círculo y los establecimientos coincidentes.
7. Modifica o limpia filtros y abre un resultado.

**Alternativas y errores**

- Intervalo de precio u horario inválido: solicita corregirlo.
- Sin coincidencias: permite quitar filtros.
- Ubicación del teléfono no disponible: permite elegir ubicación manual.

**Reglas de negocio**

RN02, RN03, RN16. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un filtro de ciudad, cuando lo aplica, entonces solo aparecen coincidencias de esa ubicación.
- **CA-02:** Dado filtros incompatibles con la oferta, cuando busca, entonces se muestra un estado sin resultados.
- **CA-03:** Dado ubicación denegada, cuando busca manualmente Bogotá, entonces puede consultar su oferta.

- **CA-04:** Dado varios filtros activos, cuando elige limpiar filtros, entonces se restablece la consulta sin esos filtros y se actualizan los resultados.

- **CA-05:** Dado un centro válido y radio de 3 km, cuando aplica el filtro, entonces solo se incluyen establecimientos a distancia geográfica menor o igual a 3 km con actividades que cumplen los demás filtros.
- **CA-06:** Dado un radio activo, cuando selecciona Sin límite, entonces se elimina únicamente la restricción de distancia; permanecen los otros filtros.
- **CA-07:** Dado un cambio de radio, cuando consulta mapa y lista, entonces ambos utilizan el mismo centro y criterios; el círculo representa el radio elegido y no se dibuja con Sin límite.
- **CA-08:** Dado una fecha y horario sin cupos disponibles, cuando aplica la búsqueda, entonces no se presenta esa oferta como disponible aunque esté dentro del radio; los apartados vigentes también descuentan disponibilidad.

**Resultado / poscondición**

Resultados coherentes con los filtros aplicados.

**Dependencias y relaciones**

[HU-D01](#hu-d01), [HU-D03](#hu-d03).

**Entrega 1: pantallas, navegación y simulación**

Buscador, filtros y resultados con combinaciones de datos ficticios. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d03"></a>

### HU-D03 · Consultar establecimiento y servicio

**Módulo:** Descubrimiento. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero ver información y condiciones de una actividad para decidir si satisface mis necesidades antes de reservar.

**Objetivo y alcance**

Comprende revisar la ficha del negocio y las condiciones de un servicio antes de solicitarlo. La selección de horario se realiza en HU-D04.

**Precondiciones**

- Existe una ficha pública de establecimiento validado.

**Flujo principal**

1. Abre un resultado.
2. Consulta descripción, fotos, ubicación y contacto.
3. Consulta servicios, modalidad, precio y reseñas.
4. Lee las condiciones de reserva, cancelación y transferencia.
5. Accede a disponibilidad o a ayuda.

**Alternativas y errores**

- Fotografía ausente: se muestra un recurso de sustitución.
- Servicio retirado: se informa y no permite solicitarlo.
- Sin reseñas: se indica que no hay opiniones registradas.

**Reglas de negocio**

RN03, RN09. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un servicio público, cuando abre su ficha, entonces ve precio, modalidad y condiciones antes de reservar.
- **CA-02:** Dado un servicio sin reseñas, cuando consulta opiniones, entonces no se inventa una calificación.
- **CA-03:** Dado un servicio retirado, cuando abre una ficha antigua, entonces no se habilita una nueva solicitud.

**Resultado / poscondición**

Información del servicio consultada sin crear una reserva.

**Dependencias y relaciones**

[HU-D04](#hu-d04), [HU-D19](#hu-d19).

**Entrega 1: pantallas, navegación y simulación**

Ficha de establecimiento y servicio; condiciones visibles, galería y estado sin reseñas. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d04"></a>

### HU-D04 · Consultar horarios y cupos

**Módulo:** Descubrimiento. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero consultar disponibilidad por fecha para elegir un horario que pueda solicitar.

**Objetivo y alcance**

Comprende consultar disponibilidad para una fecha y seleccionar un horario. La información se revalida al solicitar; esta consulta no garantiza una reserva.

**Precondiciones**

- Existe un servicio publicado con calendario.

**Flujo principal**

1. Abre su disponibilidad.
2. Selecciona una fecha.
3. Consulta inicio, fin y disponibilidad de cada horario.
4. Distingue espacio completo de cupos individuales.
5. Selecciona un horario o consulta la posibilidad de fila.

**Alternativas y errores**

- Fecha sin oferta: permite elegir otra.
- Horario ocupado: no se anuncia confirmación inmediata; puede ofrecer espera.
- La disponibilidad cambia antes de solicitar: se vuelve a comprobar.

**Reglas de negocio**

RN04, RN05, RN06. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una clase con cupos, cuando consulta el horario, entonces ve el número disponible.
- **CA-02:** Dado un espacio ya confirmado, cuando consulta ese horario, entonces no se muestra como libre.
- **CA-03:** Dado un horario que cambia, cuando continúa a solicitud, entonces se revisa su disponibilidad actual.

**Resultado / poscondición**

Horario elegido con información de disponibilidad, sin garantía de confirmación.

**Dependencias y relaciones**

[HU-D06](#hu-d06), [HU-D07](#hu-d07), [HU-D32](#hu-d32).

**Entrega 1: pantallas, navegación y simulación**

Calendario y horarios libres, apartados, completos y en espera. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d05"></a>

### HU-D05 · Explorar establecimientos en el mapa

**Módulo:** Descubrimiento. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero ver establecimientos geográficamente para comparar su ubicación.

**Objetivo y alcance**

Comprende localizar oferta en el mapa y abrir la ficha del marcador seleccionado. El cálculo de ruta se describe en HU-D27.

**Precondiciones**

- Hay establecimientos publicados con coordenadas.

**Flujo principal**

1. Abre el mapa.
2. Selecciona una zona o autoriza ubicación cuando corresponda.
3. Consulta marcadores de establecimientos.
4. Selecciona uno y ve su resumen.
5. Accede al detalle o la ruta.

**Alternativas y errores**

- Ubicación denegada: centra el mapa en una zona seleccionable.
- Mapa no disponible: ofrece volver al listado.
- Coordenadas ausentes: no coloca un marcador ficticio del negocio.

**Reglas de negocio**

RN02, RN03, RN16. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un marcador válido, cuando lo selecciona, entonces abre información de ese establecimiento.
- **CA-02:** Dado ubicación denegada, cuando abre el mapa, entonces puede explorar una zona manual.
- **CA-03:** Dado una ficha sin coordenadas, cuando carga el mapa, entonces no se inventa su ubicación.

**Resultado / poscondición**

Establecimiento seleccionado desde el mapa.

**Dependencias y relaciones**

[HU-D03](#hu-d03), [HU-D27](#hu-d27).

**Entrega 1: pantallas, navegación y simulación**

Mapa de demostración y tarjetas vinculadas; permisos concedidos y denegados. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

El mapa comparte con HU-D02 el centro, el radio y los filtros de disponibilidad. Los marcadores grises pueden conservarse como contexto visual, pero no se cuentan como coincidencias. El círculo representa distancia geográfica, no longitud de ruta. En esta demo se utiliza un centro fijo declarado; GPS y mapa de producción quedan para Android.


Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

## Reservas, pagos y fila

<a id="hu-d06"></a>

### HU-D06 · Solicitar un espacio completo

**Módulo:** Reservas, pagos y fila. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero solicitar una cancha o espacio completo para realizar mi actividad en el horario elegido.

**Objetivo y alcance**

Comprende solicitar uso exclusivo de un espacio, comprobar incompatibilidades y registrar la solicitud. La aceptación y el pago se tramitan después.

**Precondiciones**

- Cuenta de deportista activa.
- Servicio de espacio completo publicado.
- Condiciones disponibles.

**Flujo principal**

1. Selecciona fecha y horario.
2. Revisa precio, duración y condiciones.
3. Confirma que desea solicitar.
4. El sistema comprueba conflictos del usuario y estado del recurso.
5. Registra la solicitud en orden de llegada y muestra si espera aceptación o está en fila.

**Alternativas y errores**

- Cruce con una reserva vigente del usuario: se rechaza la nueva solicitud.
- Recurso sin disponibilidad inmediata: informa que la solicitud solo entra en espera si el usuario lo acepta.
- Envío repetido: no genera solicitudes duplicadas.

**Reglas de negocio**

RN04, RN05, RN06, RN09. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un horario sin cruce, cuando envía una solicitud válida, entonces queda pendiente de aceptación sin pago habilitado.
- **CA-02:** Dado una reserva de 14:00 a 16:00, cuando solicita otra de 15:00 a 17:00, entonces se informa el cruce y no se confirma la operación.
- **CA-03:** Dado un envío ya registrado, cuando repite la acción, entonces se conserva una sola solicitud.

- **CA-04:** Dado una solicitud que perdió disponibilidad antes del envío, cuando confirma solicitar, entonces se informa la espera o indisponibilidad sin presentar una reserva confirmada.

- **CA-05:** Dado una reserva de 14:00 a 16:00, cuando solicita otra de 16:00 a 18:00, entonces no se rechaza por superposición.

**Resultado / poscondición**

Solicitud registrada; no se considera una reserva pagada ni confirmada.

**Dependencias y relaciones**

[HU-D04](#hu-d04), [HU-D08](#hu-d08), [HU-D32](#hu-d32), [HU-E06](#hu-e06).

**Entrega 1: pantallas, navegación y simulación**

Resumen y envío; casos sin cruce, con cruce y entrada en fila. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Ratificado: se admiten horarios consecutivos; se revisan cruces al solicitar y aceptar. Una solicitud incompatible no obtiene turno de pago y se informa el motivo.

---

<a id="hu-d07"></a>

### HU-D07 · Solicitar un cupo en una clase

**Módulo:** Reservas, pagos y fila. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero reservar un cupo en una clase para participar en una sesión grupal.

**Objetivo y alcance**

Comprende solicitar un cupo individual y revisar capacidad y cruces. Se reserva un cupo por deportista y sesión.

**Precondiciones**

- Clase publicada con capacidad definida.
- El deportista consulta sus condiciones.

**Flujo principal**

1. Selecciona una sesión.
2. Revisa inicio, fin, cupos, precio y condiciones.
3. Solicita un cupo.
4. El sistema revisa cruces y capacidad.
5. Registra la solicitud para aprobación o informa que queda en espera.

**Alternativas y errores**

- Clase completa: solo ofrece fila, sin prometer un cupo.
- Cruce de horario: impide continuar.
- Solicitud duplicada para la misma sesión: se informa y muestra la existente.

**Reglas de negocio**

RN04, RN05, RN06, RN09. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una sesión con capacidad, cuando se tramita la solicitud, entonces se ocupa como máximo un cupo al apartarla.
- **CA-02:** Dado una clase completa, cuando solicita participar, entonces se informa la espera sin confirmar un cupo inexistente.
- **CA-03:** Dado un horario que cruza otra reserva, cuando solicita la clase, entonces no se permite la reserva.

- **CA-04:** Dado el último cupo ya apartado para otro solicitante, cuando se evalúa una nueva solicitud, entonces no se asigna un segundo usuario al mismo cupo.

**Resultado / poscondición**

Solicitud de un cupo registrada sin exceder la capacidad de la sesión.

**Dependencias y relaciones**

[HU-D04](#hu-d04), [HU-D08](#hu-d08), [HU-E06](#hu-e06).

**Entrega 1: pantallas, navegación y simulación**

Ficha de clase con capacidad y solicitudes; estados con cupo y en espera. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Ratificado: un cupo por deportista y sesión; cada aceptación retiene ese cupo durante el plazo configurado.

---

<a id="hu-d08"></a>

### HU-D08 · Consultar estado de solicitudes

**Módulo:** Reservas, pagos y fila. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero seguir mis solicitudes para saber cuándo debo pagar o esperar.

**Objetivo y alcance**

Comprende consultar el estado vigente y las acciones permitidas de solicitudes propias. La posición en fila se desarrolla en HU-D32.

**Precondiciones**

- Cuenta activa.
- Existe al menos una solicitud propia o un listado vacío.

**Flujo principal**

1. Abre Mis solicitudes.
2. Consulta estado, establecimiento y horario.
3. Abre una solicitud.
4. Si fue aceptada, ve fecha límite y acceso al pago.
5. Si cambió su estado, consulta el motivo y la acción siguiente.
6. Si aún no pagó, puede retirar su solicitud tras confirmar; el sistema libera su turno y propone al siguiente. Si ya pagó, se utiliza Cancelar reserva (HU-D11).

**Alternativas y errores**

- Solicitud rechazada: muestra motivo y no habilita pago.
- Solicitud vencida: informa pérdida del turno.
- Notificación antigua: al abrirla presenta el estado actual.

**Reglas de negocio**

RN06, RN07, RN08. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una solicitud aceptada, cuando abre su detalle, entonces ve el vencimiento y el pago habilitado.
- **CA-02:** Dado una solicitud rechazada, cuando la consulta, entonces no puede pagar.
- **CA-03:** Dado una notificación desactualizada, cuando la abre, entonces ve el estado vigente de la solicitud.

- **CA-04:** Dado una solicitud sin pago, cuando confirma retirarla, entonces se registra como retirada, se libera su turno y se notifica el avance correspondiente.

**Resultado / poscondición**

Estado actual y acciones válidas visibles.

**Dependencias y relaciones**

[HU-D06](#hu-d06), [HU-D07](#hu-d07), [HU-D09](#hu-d09), [HU-C07](#hu-c07).

**Entrega 1: pantallas, navegación y simulación**

Listado y detalle: pendiente, en fila, habilitada para pago, rechazada y vencida. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d09"></a>

### HU-D09 · Pagar una reserva aceptada

**Módulo:** Reservas, pagos y fila. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero realizar el pago simulado dentro del plazo para confirmar mi reserva.

**Objetivo y alcance**

Comprende pagar una solicitud aceptada durante un turno vigente, confirmar una sola reserva y comunicar el resultado. La devolución se gestiona por separado.

**Precondiciones**

- Es titular de la solicitud.
- El establecimiento la aceptó.
- El plazo de pago sigue vigente y el recurso o cupo está apartado.

**Flujo principal**

1. Abre el pago desde la solicitud.
2. Revisa servicio, importe, condiciones y vencimiento.
3. Selecciona un medio de demostración e ingresa datos ficticios.
4. Confirma la operación.
5. El sistema comprueba vigencia, registra el resultado y confirma la reserva si fue exitoso.
6. Notifica al deportista y al establecimiento.

**Alternativas y errores**

- Pago rechazado: no confirma reserva y permite reintentar solo dentro del plazo.
- Plazo vencido: rechaza el pago y activa el avance de fila.
- Doble pulsación: no registra dos pagos ni dos reservas.

**Reglas de negocio**

RN04, RN05, RN07, RN08, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un turno vigente aceptado, cuando el pago simulado es exitoso, entonces la reserva queda confirmada y ambas partes reciben aviso.
- **CA-02:** Dado un turno vencido, cuando intenta pagar, entonces no se confirma ni se toma el turno del siguiente.
- **CA-03:** Dado un pago ya exitoso, cuando repite la confirmación, entonces no se crea otro cobro.

- **CA-04:** Dado un pago fallido dentro de un turno vigente, cuando reintenta pagar, entonces puede continuar sin reiniciar el plazo original.
- **CA-05:** Dado un mismo espacio con dos intentos de confirmación concurrentes, cuando se resuelven ambos, entonces como máximo una reserva obtiene el espacio y la otra muestra conflicto.

- **CA-06:** Dado una actividad cuya hora de inicio llegó, cuando intenta pagar aunque su plazo original fuera posterior, entonces no se permite confirmar la reserva.

- **CA-07:** Dado una hora de inicio anterior al final del plazo configurado, cuando se muestra el vencimiento, entonces el límite visible es el inicio de la actividad y coincide con el límite del pago.

**Resultado / poscondición**

Pago ficticio exitoso asociado a una reserva confirmada, o fallo sin confirmación.

**Dependencias y relaciones**

[HU-D08](#hu-d08), [HU-E08](#hu-e08), [HU-C07](#hu-c07).

**Entrega 1: pantallas, navegación y simulación**

Pasarela ficticia con éxito, rechazo, vencimiento y comprobante; sin cobros reales. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

No se paga a partir del inicio de la actividad. Para la demo, los medios se representan como tarjeta, transferencia bancaria y billetera digital ficticias; se comprueba éxito, rechazo y vencimiento.

---

<a id="hu-d10"></a>

### HU-D10 · Consultar reservas e historial

**Módulo:** Reservas, pagos y fila. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero ver mis reservas próximas y anteriores para organizarme y consultar el resultado de mis actividades.

**Objetivo y alcance**

Comprende consultar reservas propias, su historial y los accesos disponibles según estado. No cambia el estado de la reserva por abrir su detalle.

**Precondiciones**

- Sesión activa de deportista.

**Flujo principal**

1. Abre Mis reservas.
2. Distingue próximas, canceladas y anteriores.
3. Selecciona una reserva.
4. Consulta horario, pago y estado de cierre.
5. Accede a acciones válidas como ruta, cancelación, transferencia o reseña.

**Alternativas y errores**

- Sin reservas: ofrece volver al catálogo.
- El horario terminó pero falta cierre: muestra esa diferencia.
- Reserva de otro titular: no muestra datos privados.

**Reglas de negocio**

RN04, RN10, RN11, RN15. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una reserva futura confirmada, cuando abre su detalle, entonces consulta horario y comprobante.
- **CA-02:** Dado el horario finalizado sin cierre, cuando consulta la reserva, entonces se muestra pendiente de cierre del establecimiento.
- **CA-03:** Dado una cuenta distinta, cuando intenta abrirla, entonces no accede al detalle privado.

**Resultado / poscondición**

Historial consultado con acciones coherentes con cada estado.

**Dependencias y relaciones**

[HU-D09](#hu-d09), [HU-D11](#hu-d11), [HU-D13](#hu-d13), [HU-D31](#hu-d31).

**Entrega 1: pantallas, navegación y simulación**

Lista, detalle, vacío y actividad con horario finalizado pendiente de cierre. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d11"></a>

### HU-D11 · Cancelar una reserva

**Módulo:** Reservas, pagos y fila. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero cancelar conforme a las condiciones aceptadas para informar que no asistiré y conocer la devolución aplicable.

**Objetivo y alcance**

Comprende revisar consecuencias y registrar una cancelación elegible. Cancelar y realizar un reembolso son operaciones distintas.

**Precondiciones**

- Es titular de la reserva.
- La reserva admite solicitar cancelación según su estado.

**Flujo principal**

1. Abre Cancelar.
2. Consulta plazo, condiciones y devolución calculada.
3. Confirma o desiste.
4. El sistema revisa nuevamente la elegibilidad.
5. Registra cancelación y, si corresponde, reembolso pendiente.
6. Notifica al establecimiento y muestra el resultado.

**Alternativas y errores**

- Fuera de plazo o condición no cumplida: explica que no procede.
- Desiste: conserva la reserva.
- Cancelación ya registrada: no duplica la devolución.

**Reglas de negocio**

RN09, RN10, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una cancelación permitida, cuando la confirma, entonces se registra y se comunica el importe de devolución aplicable.
- **CA-02:** Dado una reserva fuera de condiciones, cuando intenta cancelar, entonces se explica por qué no procede.
- **CA-03:** Dado una cancelación ya procesada, cuando repite la acción, entonces no se crea otra devolución.

- **CA-04:** Dado una cancelación con importe calculado visible, cuando desiste antes de confirmar, entonces se conserva la reserva y no se crea devolución.

**Resultado / poscondición**

Reserva cancelada o conservada con motivo; reembolso separado del hecho de cancelar.

**Dependencias y relaciones**

[HU-D10](#hu-d10), [HU-D12](#hu-d12), [HU-E09](#hu-e09).

**Entrega 1: pantallas, navegación y simulación**

Confirmación con condiciones, cancelación elegible y no elegible. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Ratificado: se conservan las condiciones consultadas al solicitar; el negocio configura el plazo de devolución y el importe se obtiene de esas condiciones.

---

<a id="hu-d12"></a>

### HU-D12 · Consultar un reembolso

**Módulo:** Reservas, pagos y fila. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero consultar la devolución simulada para saber cuánto y a qué medio se devolvió el pago.

**Objetivo y alcance**

Comprende consultar motivo, importe, estado y medio de origen de una devolución propia. Su ejecución corresponde a HU-E09.

**Precondiciones**

- Existe un pago propio y una devolución aplicable o en consulta.

**Flujo principal**

1. Abre el detalle de devolución desde la reserva o notificación.
2. Consulta motivo, importe y medio de origen enmascarado.
3. Distingue pendiente, realizada o fallida.
4. Cuando el establecimiento la realiza, consulta fecha y comprobante ficticio.

**Alternativas y errores**

- No corresponde devolución: muestra la condición aplicable.
- Operación pendiente o fallida: no afirma que el dinero fue devuelto.
- Datos de otra cuenta: se deniega acceso.

**Reglas de negocio**

RN09, RN10, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un reembolso realizado, cuando abre el detalle, entonces ve importe y medio de origen.
- **CA-02:** Dado un reembolso pendiente, cuando lo consulta, entonces no se etiqueta como realizado.
- **CA-03:** Dado una condición sin devolución, cuando consulta la cancelación, entonces se explica que no hay importe a devolver.

- **CA-04:** Dado una notificación de reembolso pendiente, cuando consulta el detalle, entonces no aparece constancia de devolución realizada hasta que se registre éxito.

**Resultado / poscondición**

Estado de reembolso consultado sin movimiento de dinero real.

**Dependencias y relaciones**

[HU-D11](#hu-d11), [HU-D16](#hu-d16), [HU-E09](#hu-e09), [HU-C07](#hu-c07).

**Entrega 1: pantallas, navegación y simulación**

Detalle de devolución y aviso de realizada, con datos enmascarados de demo. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d32"></a>

### HU-D32 · Consultar mi turno de reserva

**Módulo:** Reservas, pagos y fila. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero conocer mi posición y estado en la fila para saber si debo esperar o pagar.

**Objetivo y alcance**

Comprende posición de espera, avance y momento en que se habilita pago. Estar primero en fila no sustituye la aceptación del negocio.

**Precondiciones**

- Existe una solicitud propia para un espacio o sesión.

**Flujo principal**

1. Abre el seguimiento de su solicitud.
2. Consulta posición y estado.
3. Si avanza, ve que espera aceptación del establecimiento.
4. Después de la aceptación, consulta vencimiento y acceso a pago.
5. Recibe cambios por notificaciones.

**Alternativas y errores**

- No hay disponibilidad: permanece en espera sin cronómetro de pago.
- Turno vencido: muestra pérdida de prioridad.
- Se actualiza la fila: refresca posición sin revelar identidades de otros solicitantes.

**Reglas de negocio**

RN06, RN07, RN08. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado el turno anterior vencido, cuando avanza la fila, entonces la solicitud siguiente espera aceptación del establecimiento.
- **CA-02:** Dado una solicitud no aceptada, cuando consulta su turno, entonces no empieza el plazo de pago.
- **CA-03:** Dado una solicitud aceptada, cuando abre el seguimiento, entonces ve el plazo configurado y acceso al pago.

**Resultado / poscondición**

Posición y siguiente acción visibles; el avance solo no habilita pago.

**Dependencias y relaciones**

[HU-D06](#hu-d06), [HU-D07](#hu-d07), [HU-D08](#hu-d08), [HU-E13](#hu-e13).

**Entrega 1: pantallas, navegación y simulación**

Fila con tres solicitantes ficticios, avance y estado pendiente de aceptación. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

## Transferencias

<a id="hu-d13"></a>

### HU-D13 · Publicar una reserva transferible

**Módulo:** Transferencias. **Actor principal:** propietario de una reserva. **Estado:** Revisada documentalmente.

**Historia**

Como propietario de una reserva, quiero publicarla para que otro deportista la tome para cederla bajo las condiciones del establecimiento.

**Objetivo y alcance**

Comprende verificar condiciones y publicar una reserva para interesados. Publicarla no cambia su titular ni garantiza que alguien la tome.

**Precondiciones**

- Cuenta de deportista titular de reserva confirmada.
- Actividad aún no finalizada.
- Transferencia permitida por condiciones.

**Flujo principal**

1. Abre la reserva y elige Transferir.
2. Consulta condiciones y datos que serán públicos.
3. Confirma publicación.
4. El sistema verifica elegibilidad y crea una publicación.
5. Muestra estado publicado y acceso al seguimiento.

**Alternativas y errores**

- No transferible o fuera de condiciones: explica la restricción.
- Publicación existente: abre la existente sin duplicarla.
- Cancelación o actividad finalizada: no admite nueva publicación.

**Reglas de negocio**

RN09, RN11, RN12. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una reserva transferible, cuando confirma publicación, entonces aparece una oferta sin cambiar titular.
- **CA-02:** Dado una reserva no transferible, cuando elige transferir, entonces no se publica.
- **CA-03:** Dado una publicación existente, cuando repite la acción, entonces no genera una segunda oferta.

- **CA-04:** Dado una reserva cancelada, cuando intenta publicarla para transferencia, entonces no se crea una oferta activa.

**Resultado / poscondición**

Reserva publicada; titular original conservado mientras la transferencia no termine.

**Dependencias y relaciones**

[HU-D10](#hu-d10), [HU-D14](#hu-d14), [HU-D17](#hu-d17).

**Entrega 1: pantallas, navegación y simulación**

Publicación con condiciones y escenarios elegible/no elegible. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Flujo principal ratificado. Como delimitación de esta versión, una publicación no puede retirarse mientras exista un turno de pago activo.

---

<a id="hu-d14"></a>

### HU-D14 · Explorar reservas transferibles

**Módulo:** Transferencias. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero consultar reservas publicadas para transferencia para encontrar una actividad que pueda tomar.

**Objetivo y alcance**

Comprende explorar ofertas vigentes y consultar condiciones. No concede prioridad ni registra aceptación hasta ejecutar HU-D15.

**Precondiciones**

- Cuenta de deportista activa.
- Puede existir oferta publicada.

**Flujo principal**

1. Abre Transferencias.
2. Consulta publicaciones activas.
3. Filtra por actividad, ubicación o fecha.
4. Abre detalle con horario, importe y condiciones.
5. Accede a solicitar la transferencia.

**Alternativas y errores**

- Oferta vacía: muestra estado sin publicaciones.
- Publicación retirada o transferida: no permite solicitarla.
- Información financiera del propietario: no se revela.

**Reglas de negocio**

RN11, RN12, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una publicación vigente, cuando abre su detalle, entonces ve horario y condiciones.
- **CA-02:** Dado una publicación completada, cuando intenta solicitarla desde una vista antigua, entonces se informa que ya no está disponible.
- **CA-03:** Dado un listado vacío, cuando entra a transferencias, entonces ve un estado vacío comprensible.

**Resultado / poscondición**

Oferta consultada sin aprobación ni cambio de titular.

**Dependencias y relaciones**

[HU-D13](#hu-d13), [HU-D15](#hu-d15).

**Entrega 1: pantallas, navegación y simulación**

Listado y detalle de ofertas ficticias con disponibilidad actualizada. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Las publicaciones también se descubren en la ficha del establecimiento y junto a la fecha/horario del servicio. Un horario privado ocupado no identifica a su titular; el acceso al contacto corresponde a una publicación de transferencia.


Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d15"></a>

### HU-D15 · Aceptar tomar una reserva publicada

**Módulo:** Transferencias. **Actor principal:** deportista interesado. **Estado:** Revisada documentalmente.

**Historia**

Como deportista interesado, quiero solicitar tomar una reserva transferible para iniciar el proceso de adquisición.

**Objetivo y alcance**

Comprende expresar aceptación como destinatario y solicitar revisión del establecimiento. Aún no paga ni obtiene titularidad.

**Precondiciones**

- No es el propietario original.
- Publicación vigente.
- No tiene reservas incompatibles con el horario.

**Flujo principal**

1. Revisa la publicación.
2. Acepta condiciones y expresa que quiere tomarla.
3. El sistema verifica cruces y vigencia.
4. Registra interés para revisión del establecimiento.
5. Muestra pendiente de aprobación, sin habilitar todavía el pago.

**Alternativas y errores**

- Cruce de horario: se rechaza la solicitud.
- Publicación ya asignada: informa indisponibilidad.
- Solicitud duplicada: muestra el estado existente.

**Reglas de negocio**

RN04, RN11, RN12. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una publicación vigente sin cruce, cuando acepta tomarla, entonces queda pendiente de aprobación del establecimiento.
- **CA-02:** Dado una reserva propia superpuesta, cuando solicita transferencia, entonces se informa incompatibilidad.
- **CA-03:** Dado el propietario original, cuando intenta tomar su propia oferta, entonces no se registra como destinatario.

- **CA-04:** Dado una solicitud de transferencia pendiente de aprobación, cuando intenta acceder al pago, entonces el pago no está habilitado.

**Resultado / poscondición**

Interés registrado con aceptación del destinatario; titular original sin cambios.

**Dependencias y relaciones**

[HU-D14](#hu-d14), [HU-E10](#hu-e10), [HU-D17](#hu-d17).

**Entrega 1: pantallas, navegación y simulación**

Solicitud de transferencia y estados pendiente, incompatible y no disponible. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Antes de aceptar tomar, el deportista puede abrir Hablar con quien publicó. Se crea o reutiliza un chat privado con el propietario original, que permanece en Mensajes. Conversar no habilita el pago ni cambia el turno o titularidad.


Ratificado: interesados por llegada y un único turno de pago activo por reserva.

---

<a id="hu-d16"></a>

### HU-D16 · Pagar una transferencia aprobada

**Módulo:** Transferencias. **Actor principal:** destinatario de una transferencia. **Estado:** Revisada documentalmente.

**Historia**

Como destinatario de una transferencia, quiero pagar de forma simulada después de la aprobación para completar el cambio de titular de la reserva.

**Objetivo y alcance**

Comprende pago y resultado de una transferencia aprobada. Incluye interesados por llegada, aprobación, plazo configurable, cambio de titular tras pago exitoso y avance ante vencimiento.

**Precondiciones**

- Aceptó tomar la reserva.
- El establecimiento aprobó su solicitud.
- La operación permanece vigente.

**Flujo principal**

1. Abre la transferencia aprobada.
2. Consulta importe y condiciones.
3. Selecciona medio ficticio y confirma pago.
4. El sistema revalida vigencia y ausencia de cruces.
5. Con pago exitoso completa una sola vez el cambio de titular.
6. Registra devolución aplicable al propietario y notifica a las partes.

**Alternativas y errores**

- Pago fallido: conserva titular original.
- Aprobación vencida: conserva al propietario original, avanza al siguiente interesado y solicita nueva aprobación del establecimiento.
- Operación repetida: no duplica pago, titularidad ni devolución.

**Reglas de negocio**

RN04, RN10, RN11, RN12, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una aprobación vigente, cuando el pago simulado termina con éxito, entonces la reserva figura una sola vez a nombre del destinatario.
- **CA-02:** Dado un pago rechazado, cuando finaliza el intento, entonces el propietario original conserva la reserva.
- **CA-03:** Dado una transferencia completada, cuando repite el envío, entonces no se genera un segundo reembolso.

- **CA-04:** Dado un fallo de pago del destinatario, cuando se consulta el reembolso del propietario, entonces no se registra una devolución como si la transferencia estuviera completada.

- **CA-05:** Dado un turno de transferencia vencido sin pago, cuando se procesa el vencimiento, entonces el propietario original conserva la reserva y el siguiente interesado espera aprobación del negocio.
- **CA-06:** Dado una transferencia completada con reembolso pendiente, cuando el destinatario consulta su reserva, entonces figura como titular sin afirmar que el reembolso ya se realizó.

**Resultado / poscondición**

Transferencia completada con un único titular y devolución gestionable, o sin cambio ante fallo.

**Dependencias y relaciones**

[HU-D15](#hu-d15), [HU-E10](#hu-e10), [HU-D12](#hu-d12).

**Entrega 1: pantallas, navegación y simulación**

Pago de transferencia, éxito y rechazo; comprobantes ficticios para cada parte. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Flujo ratificado: aprobación, plazo configurable y cambio de titular tras pago exitoso; al vencer pasa al siguiente interesado para nueva aprobación.

---

<a id="hu-d17"></a>

### HU-D17 · Seguir una transferencia

**Módulo:** Transferencias. **Actor principal:** participante de una transferencia. **Estado:** Revisada documentalmente.

**Historia**

Como participante de una transferencia, quiero consultar su avance para conocer las acciones y aprobaciones pendientes.

**Objetivo y alcance**

Comprende el seguimiento desde la perspectiva de propietario o destinatario. Cada participante accede únicamente a sus acciones e información permitidas.

**Precondiciones**

- Es propietario o destinatario relacionado con la operación.

**Flujo principal**

1. Abre Mis transferencias o una notificación.
2. Consulta reserva, rol propio y estado.
3. Identifica si falta aceptación, aprobación, pago o devolución.
4. Accede a la acción habilitada.
5. Actualiza el detalle y consulta el resultado.

**Alternativas y errores**

- Transferencia rechazada: muestra motivo sin cambiar titular.
- Notificación antigua: abre estado actual.
- Persona ajena: se impide acceso a detalles privados.

**Reglas de negocio**

RN08, RN11, RN12. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una operación pendiente, cuando consulta su detalle, entonces identifica quién debe actuar.
- **CA-02:** Dado una transferencia rechazada, cuando abre la notificación, entonces ve el rechazo y no un pago disponible.
- **CA-03:** Dado un usuario ajeno, cuando consulta el identificador, entonces no recibe información privada.

**Resultado / poscondición**

Seguimiento visible con información correspondiente al participante.

**Dependencias y relaciones**

[HU-D13](#hu-d13), [HU-D15](#hu-d15), [HU-D16](#hu-d16), [HU-E10](#hu-e10).

**Entrega 1: pantallas, navegación y simulación**

Línea de estados y detalle por propietario/destinatario. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

## Comunicación y comunidades

<a id="hu-d18"></a>

### HU-D18 · Conversar con otros deportistas

**Módulo:** Comunicación y comunidades. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero iniciar y mantener un chat individual para coordinar actividades con otras personas.

**Objetivo y alcance**

Comprende abrir una conversación individual y enviar y recibir mensajes entre deportistas. El descubrimiento de destinatarios queda delimitado en PV07.

**Precondiciones**

- Sesión de deportista activa.
- Existe otro deportista seleccionable.

**Flujo principal**

1. Selecciona al destinatario desde su perfil o búsqueda permitida.
2. Abre o recupera la conversación existente.
3. Escribe y envía un mensaje.
4. Consulta el estado de envío y las respuestas.

**Alternativas y errores**

- Mensaje vacío: no se envía.
- Error de envío: queda señalado y permite reintentar sin duplicarlo.
- Destinatario no disponible o restringido: informa que no puede iniciar el contacto.

**Reglas de negocio**

RN13, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado dos deportistas habilitados, cuando uno envía texto, entonces el mensaje aparece en su conversación.
- **CA-02:** Dado texto vacío, cuando presiona enviar, entonces no se crea un mensaje.
- **CA-03:** Dado una persona ajena, cuando intenta abrir el chat, entonces no accede a su contenido.

- **CA-04:** Dado un envío fallido, cuando reintenta el mismo mensaje, entonces se muestra una sola copia enviada cuando el reintento es exitoso.

**Resultado / poscondición**

Conversación accesible únicamente a sus participantes, con mensajes y estado de envío.

**Dependencias y relaciones**

[HU-C03](#hu-c03), [HU-C08](#hu-c08).

**Entrega 1: pantallas, navegación y simulación**

Listado de chats, chat individual y envío simulado exitoso/fallido. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

La conversación puede iniciarse desde una publicación de transferencia. Se reutiliza el canal de esas dos cuentas si ya existe y se conserva después del proceso; no se exige formar una comunidad ni compartir teléfono o correo.


Criterio de diseño: búsqueda de deportistas por nombre de perfil entre cuentas de demostración; no se muestran datos privados de contacto. Los chats privados solo son visibles a sus participantes.

---

<a id="hu-d19"></a>

### HU-D19 · Contactar al establecimiento

**Módulo:** Comunicación y comunidades. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero enviar consultas a un establecimiento para obtener información o ayuda sobre actividades y reservas.

**Objetivo y alcance**

Comprende formular una consulta al negocio desde su ficha o una reserva. La respuesta del negocio se desarrolla en HU-E11.

**Precondiciones**

- Existe un establecimiento público o una reserva vinculada.

**Flujo principal**

1. Abre Contactar desde la ficha o reserva.
2. Consulta el nombre del establecimiento destinatario.
3. Escribe su consulta.
4. El sistema registra el mensaje en el canal correspondiente.
5. Consulta la respuesta del establecimiento.

**Alternativas y errores**

- Negocio no disponible: se informa el estado.
- Fallo de envío: permite reintentar.
- Mensaje vacío: no lo registra.

**Reglas de negocio**

RN13, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una ficha de establecimiento, cuando envía una consulta, entonces se dirige al negocio de esa ficha.
- **CA-02:** Dado un mensaje fallido, cuando consulta su estado, entonces no se presenta como entregado.
- **CA-03:** Dado una cuenta de otro negocio, cuando intenta abrir la conversación, entonces no obtiene el contenido.

**Resultado / poscondición**

Consulta enviada al establecimiento correcto.

**Dependencias y relaciones**

[HU-D03](#hu-d03), [HU-E11](#hu-e11).

**Entrega 1: pantallas, navegación y simulación**

Chat de atención vinculado a negocio o reserva; respuesta ficticia. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

En la ficha se distinguen Enviar mensaje y Llamar. Llamar prepara el número público del negocio para abrir el marcador; el usuario realiza la llamada fuera de SportHub. No se solicita permiso de contactos para esta acción ni se efectúa una llamada automática.


Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d20"></a>

### HU-D20 · Crear una comunidad privada

**Módulo:** Comunicación y comunidades. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero crear un grupo privado para organizar actividades con personas invitadas.

**Objetivo y alcance**

Comprende crear un grupo privado e identificar al creador como responsable. Las invitaciones y la gestión de integrantes tienen historias separadas.

**Precondiciones**

- Sesión activa de deportista.

**Flujo principal**

1. Abre Comunidades y elige Crear.
2. Ingresa nombre y descripción.
3. Confirma su carácter privado.
4. Guarda el grupo.
5. El sistema lo registra como creador y administrador de integrantes.

**Alternativas y errores**

- Nombre vacío: solicita completarlo.
- Fallo de creación: no muestra un grupo exitoso.
- Doble envío: no crea grupos duplicados.

**Reglas de negocio**

RN13, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un nombre válido, cuando crea el grupo, entonces queda como comunidad privada.
- **CA-02:** Dado una creación exitosa, cuando consulta sus opciones, entonces puede administrar invitaciones e integrantes.
- **CA-03:** Dado un nombre vacío, cuando guarda, entonces se solicita un nombre.

**Resultado / poscondición**

Comunidad privada creada con el creador como integrante responsable.

**Dependencias y relaciones**

[HU-D21](#hu-d21), [HU-D24](#hu-d24).

**Entrega 1: pantallas, navegación y simulación**

Crear comunidad y pantalla inicial sin integrantes adicionales. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d21"></a>

### HU-D21 · Invitar integrantes

**Módulo:** Comunicación y comunidades. **Actor principal:** creador de una comunidad. **Estado:** Revisada documentalmente.

**Historia**

Como creador de una comunidad, quiero invitar deportistas para incorporar personas a mi grupo privado.

**Objetivo y alcance**

Comprende seleccionar deportistas y enviar invitaciones por el creador. No incorpora al destinatario hasta su aceptación.

**Precondiciones**

- Comunidad existente.
- La cuenta actual es su creador.

**Flujo principal**

1. Abre administración de integrantes.
2. Busca o selecciona deportistas.
3. Envía invitaciones.
4. El sistema registra invitaciones pendientes y notifica a los destinatarios.
5. Consulta el estado de cada invitación.

**Alternativas y errores**

- Destinatario ya integrante: no genera otra invitación.
- Invitación pendiente: muestra la existente.
- Persona sin rol de deportista: no la incorpora por este flujo.

**Reglas de negocio**

RN01, RN13. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un deportista externo, cuando el creador lo invita, entonces recibe una invitación pendiente.
- **CA-02:** Dado una invitación sin aceptar, cuando se consulta el grupo, entonces el invitado todavía no accede al chat privado.
- **CA-03:** Dado un miembro sin administración, cuando intenta invitar, entonces no puede realizar la acción.

- **CA-04:** Dado un integrante que ya pertenece al grupo, cuando el creador intenta invitarlo de nuevo, entonces no se crea otra membresía ni otra invitación pendiente.

**Resultado / poscondición**

Invitaciones pendientes; ninguna persona entra sin aceptar.

**Dependencias y relaciones**

[HU-D20](#hu-d20), [HU-D22](#hu-d22), [HU-C07](#hu-c07).

**Entrega 1: pantallas, navegación y simulación**

Selector de invitados y lista de invitaciones aceptadas/pendientes/rechazadas. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d22"></a>

### HU-D22 · Responder una invitación

**Módulo:** Comunicación y comunidades. **Actor principal:** deportista invitado. **Estado:** Revisada documentalmente.

**Historia**

Como deportista invitado, quiero aceptar o rechazar una comunidad para decidir a qué grupos pertenezco.

**Objetivo y alcance**

Comprende responder una invitación propia y crear membresía solo si se acepta. No permite aceptar invitaciones de otra cuenta.

**Precondiciones**

- Existe una invitación vigente dirigida a la cuenta.

**Flujo principal**

1. Abre la invitación.
2. Consulta nombre del grupo y quién invita.
3. Acepta o rechaza.
4. El sistema actualiza la invitación.
5. Si acepta, habilita la comunidad; si rechaza, no lo incorpora.

**Alternativas y errores**

- Invitación retirada o grupo no disponible: no permite incorporarse.
- Respuesta repetida: conserva un único resultado.
- Invitación ajena: no permite responder.

**Reglas de negocio**

RN13. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una invitación propia vigente, cuando acepta, entonces puede acceder a la comunidad.
- **CA-02:** Dado una invitación propia, cuando rechaza, entonces no figura como integrante.
- **CA-03:** Dado una invitación dirigida a otra cuenta, cuando intenta aceptarla, entonces no se permite la operación.

- **CA-04:** Dado una respuesta de aceptación ya procesada, cuando repite aceptar, entonces se conserva una sola membresía.

**Resultado / poscondición**

Invitación respondida y membresía creada solo ante aceptación.

**Dependencias y relaciones**

[HU-D21](#hu-d21), [HU-D23](#hu-d23).

**Entrega 1: pantallas, navegación y simulación**

Detalle de invitación con aceptar/rechazar y estado no vigente. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d23"></a>

### HU-D23 · Conversar en una comunidad

**Módulo:** Comunicación y comunidades. **Actor principal:** integrante de una comunidad. **Estado:** Revisada documentalmente.

**Historia**

Como integrante de una comunidad, quiero participar en el chat privado del grupo para coordinar actividades con sus integrantes.

**Objetivo y alcance**

Comprende conversación grupal restringida a integrantes vigentes. La administración y salida se tratan en HU-D24 y HU-D25.

**Precondiciones**

- Es integrante vigente de la comunidad.

**Flujo principal**

1. Abre su comunidad.
2. Consulta los mensajes permitidos.
3. Redacta y envía un mensaje.
4. El sistema muestra autor y estado de envío.
5. Consulta respuestas del grupo.

**Alternativas y errores**

- Ha sido retirado o salió: no puede enviar ni acceder al grupo privado.
- Mensaje vacío o envío fallido: se informa sin duplicar.
- Intento de acceso por enlace sin membresía: se deniega.

**Reglas de negocio**

RN13, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un miembro vigente, cuando envía texto, entonces los miembros autorizados pueden verlo.
- **CA-02:** Dado una cuenta sin membresía, cuando abre el grupo, entonces no accede a la conversación.
- **CA-03:** Dado un miembro retirado, cuando intenta enviar, entonces la operación no se acepta.

**Resultado / poscondición**

Mensaje visible a los integrantes autorizados.

**Dependencias y relaciones**

[HU-D20](#hu-d20), [HU-D22](#hu-d22), [HU-D24](#hu-d24).

**Entrega 1: pantallas, navegación y simulación**

Chat grupal con autores ficticios y acceso denegado. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Criterio de diseño de esta versión: integrantes vigentes acceden al historial del grupo; al salir pierden acceso, pero sus mensajes ya enviados permanecen en la conversación.

---

<a id="hu-d24"></a>

### HU-D24 · Administrar la comunidad

**Módulo:** Comunicación y comunidades. **Actor principal:** creador de una comunidad. **Estado:** Revisada documentalmente.

**Historia**

Como creador de una comunidad, quiero editar sus datos y gestionar integrantes para mantener organizado mi grupo.

**Objetivo y alcance**

Comprende editar nombre y descripción y retirar integrantes con confirmación. Incluye asignar a un integrante como sucesor y registrar su aceptación antes de la salida del creador.

**Precondiciones**

- Es el creador de una comunidad existente.

**Flujo principal**

1. Abre administración.
2. Edita nombre o descripción, o consulta integrantes.
3. Selecciona una modificación o retiro de integrante.
4. Confirma la acción.
5. El sistema actualiza el grupo y sus accesos.
6. Si desea ceder la administración, selecciona un integrante y envía la propuesta de sucesión.
7. El integrante acepta o rechaza desde el grupo; solo la aceptación transfiere la administración y permite la salida del creador anterior.

**Alternativas y errores**

- Actor sin permisos: no modifica el grupo.
- Datos inválidos: solicita corrección.
- Si el sucesor rechaza o todavía no acepta, el creador conserva su responsabilidad y no puede salir.

**Reglas de negocio**

RN13. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado el creador, cuando guarda un nombre válido, entonces el grupo muestra el nuevo nombre.
- **CA-02:** Dado el creador, cuando retira a un integrante, entonces ese integrante pierde acceso a las funciones privadas.
- **CA-03:** Dado un miembro normal, cuando intenta editar, entonces se rechaza el cambio.

- **CA-04:** Dado un retiro de integrante pendiente de confirmar, cuando el creador cancela la acción, entonces el integrante mantiene su acceso.

- **CA-05:** Dado un integrante propuesto como sucesor, cuando acepta, entonces pasa a administrar el grupo y el creador anterior puede salir.
- **CA-06:** Dado un sucesor que rechaza o no responde, cuando el creador intenta salir, entonces conserva la administración y se le informa que debe obtener aceptación.

**Resultado / poscondición**

Datos o integrantes actualizados con control de acceso.

**Dependencias y relaciones**

[HU-D20](#hu-d20), [HU-D21](#hu-d21), [HU-D25](#hu-d25).

**Entrega 1: pantallas, navegación y simulación**

Edición y gestión de miembros con confirmación de retiro. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Ratificado: el creador asigna un sucesor que debe aceptar antes de que pueda salir. La eliminación de comunidades no forma parte de este recorrido.

---

<a id="hu-d25"></a>

### HU-D25 · Salir de una comunidad

**Módulo:** Comunicación y comunidades. **Actor principal:** integrante de una comunidad. **Estado:** Revisada documentalmente.

**Historia**

Como integrante de una comunidad, quiero abandonar el grupo para dejar de participar en sus conversaciones.

**Objetivo y alcance**

Comprende salir voluntariamente y perder acceso privado. Si quien sale es el creador, incluye primero una sucesión aceptada por otro integrante.

**Precondiciones**

- Es integrante actual.
- Si es el creador, debe completar una sucesión aceptada antes de abandonar el grupo.

**Flujo principal**

1. Abre opciones de comunidad.
2. Si administra el grupo, asigna un sucesor y espera su aceptación; después selecciona Salir.
3. Consulta la consecuencia y confirma.
4. El sistema retira la membresía.
5. Regresa al listado sin acceso al grupo.

**Alternativas y errores**

- Cancela confirmación: permanece.
- Ya no es integrante: muestra estado actual.
- Es creador: informa que necesita resolver la administración antes de salir.

**Reglas de negocio**

RN13. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un miembro normal, cuando confirma salida, entonces ya no accede al chat privado.
- **CA-02:** Dado un miembro, cuando cancela el diálogo, entonces permanece en el grupo.
- **CA-03:** Dado el creador sin sucesor, cuando intenta salir, entonces no se deja una comunidad sin administración.

- **CA-04:** Dado un creador cuyo sucesor ya aceptó, cuando confirma salida, entonces deja de ser integrante y el sucesor conserva la administración.

**Resultado / poscondición**

Membresía terminada, sin borrar por esta acción el grupo de otros integrantes.

**Dependencias y relaciones**

[HU-D23](#hu-d23), [HU-D24](#hu-d24).

**Entrega 1: pantallas, navegación y simulación**

Diálogo de salida y listado actualizado. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Sucesión ratificada: el creador solo sale después de que el integrante seleccionado acepte la administración. La salida no borra la conversación compartida.

---

<a id="hu-d26"></a>

### HU-D26 · Invitar desde contactos

**Módulo:** Comunicación y comunidades. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero seleccionar contactos del teléfono para invitar personas a una actividad o comunidad.

**Objetivo y alcance**

Comprende seleccionar contactos explícitamente y revisar una invitación antes del envío simulado. No carga toda la agenda ni incorpora contactos automáticamente.

**Precondiciones**

- Cuenta activa.
- Existe un contexto de invitación permitido.

**Flujo principal**

1. Elige invitar desde contactos.
2. La aplicación explica el uso y solicita acceso cuando corresponda.
3. Selecciona explícitamente personas.
4. Revisa el contenido y confirma el envío simulado.
5. Consulta el resultado.

**Alternativas y errores**

- Permiso denegado: puede volver o usar búsqueda manual.
- Agenda vacía: muestra estado vacío.
- Contacto sin cuenta: representa una invitación externa ficticia, sin incorporarlo automáticamente al grupo.

**Reglas de negocio**

RN13, RN16, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un permiso denegado, cuando abre contactos, entonces no se lee la agenda y se ofrece alternativa.
- **CA-02:** Dado contactos seleccionados, cuando confirma la invitación, entonces solo se incluyen los seleccionados.
- **CA-03:** Dado una comunidad ajena que no administra, cuando intenta invitar, entonces se respetan los permisos de su creador.

- **CA-04:** Dado una invitación previsualizada, cuando cancela antes del envío, entonces no se genera invitación ni se contacta a terceros.

**Resultado / poscondición**

Invitación simulada a personas seleccionadas; sin acceso masivo ni envío real en la demo.

**Dependencias y relaciones**

[HU-D21](#hu-d21), [HU-D22](#hu-d22).

**Entrega 1: pantallas, navegación y simulación**

Selección con contactos ficticios, permiso denegado y vista previa. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

En esta entrega se muestra vista previa y resultado ficticio, sin envío real. Invitaciones a comunidades solo por su administrador; una invitación a actividad no reserva por el destinatario.

---

## Experiencia móvil e interacción

<a id="hu-d27"></a>

### HU-D27 · Consultar una ruta

**Módulo:** Experiencia móvil e interacción. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero ver una ruta hacia el establecimiento para orientarme para llegar a mi actividad.

**Objetivo y alcance**

Comprende elegir origen y consultar una ruta al destino del negocio. No registra llegada ni garantiza precisión de la ubicación.

**Precondiciones**

- El establecimiento tiene ubicación válida.

**Flujo principal**

1. Abre Cómo llegar.
2. Autoriza ubicación o elige origen manual.
3. Confirma destino.
4. Consulta la ruta y referencia del establecimiento.
5. Puede volver a la reserva o abrir la brújula.

**Alternativas y errores**

- Permiso denegado: admite origen manual.
- Ruta no disponible: conserva dirección y destino.
- Ubicación imprecisa: muestra la limitación sin afirmar llegada.

**Reglas de negocio**

RN16, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un origen y destino válidos, cuando solicita ruta, entonces se identifica el establecimiento como destino.
- **CA-02:** Dado ubicación denegada, cuando elige origen manual, entonces puede continuar el recorrido de demo.
- **CA-03:** Dado una ruta no calculable, cuando consulta destino, entonces conserva su dirección.

**Resultado / poscondición**

Orientación consultada sin alterar la reserva.

**Dependencias y relaciones**

[HU-D05](#hu-d05), [HU-D28](#hu-d28).

**Entrega 1: pantallas, navegación y simulación**

Ruta de demostración, origen manual y estado no disponible; proveedor pendiente. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d28"></a>

### HU-D28 · Orientarse con brújula

**Módulo:** Experiencia móvil e interacción. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero consultar una dirección orientativa hacia el establecimiento para complementar la ruta del mapa.

**Objetivo y alcance**

Comprende orientación hacia el destino y alternativa de mapa cuando no hay recursos. La brújula no sustituye el check-in.

**Precondiciones**

- Existe destino con coordenadas.
- Se dispone de origen válido y sensores de orientación o simulación.

**Flujo principal**

1. Abre Brújula desde la ruta.
2. La aplicación verifica recursos disponibles.
3. Muestra dirección orientativa hacia el destino.
4. El usuario consulta cambios de orientación.
5. Puede regresar al mapa.

**Alternativas y errores**

- Sensor no disponible: informa y permite usar el mapa.
- Sin ubicación: solicita definir origen o vuelve a ruta.
- Lectura imprecisa: muestra indicación de precisión limitada.

**Reglas de negocio**

RN16, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un destino y lectura disponibles, cuando abre la brújula, entonces muestra orientación al destino.
- **CA-02:** Dado un teléfono sin sensor compatible, cuando abre la función, entonces se ofrece el mapa como alternativa.
- **CA-03:** Dado sin ubicación válida, cuando consulta dirección, entonces no muestra una orientación como si fuera exacta.

**Resultado / poscondición**

Orientación visual consultada; no se confirma check-in automáticamente.

**Dependencias y relaciones**

[HU-D27](#hu-d27).

**Entrega 1: pantallas, navegación y simulación**

Brújula con valores simulados y estado sin sensor. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-d29"></a>

### HU-D29 · Registrar llegada por ubicación

**Módulo:** Experiencia móvil e interacción. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero hacer check-in en mi actividad para registrar mi llegada al establecimiento.

**Objetivo y alcance**

Comprende comprobar ubicación frente al radio y ventana configurados y registrar llegada una sola vez. Sin ubicación no confirma check-in; la función sigue siendo recomendada, no un requisito de reseña.

**Precondiciones**

- Es titular de una reserva confirmada.
- Existen ubicación del establecimiento y condiciones de check-in.

**Flujo principal**

1. Abre su reserva y elige check-in.
2. Autoriza ubicación cuando sea necesario.
3. El sistema compara su posición con el destino y la ventana aplicable.
4. Si cumple las condiciones, registra llegada.
5. Muestra resultado y opción de fotografía.

**Alternativas y errores**

- Fuera de rango: informa que no puede registrar llegada.
- Permiso denegado o ubicación no disponible: no registra un check-in ficticiamente exitoso.
- Check-in repetido: conserva el registro previo.

**Reglas de negocio**

RN14, RN16, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una ubicación dentro del rango configurado, cuando confirma check-in, entonces se registra llegada.
- **CA-02:** Dado una ubicación fuera de rango, cuando intenta confirmar, entonces no se registra llegada.
- **CA-03:** Dado una reserva sin pago confirmado, cuando intenta check-in, entonces no se trata como reserva confirmada.

- **CA-04:** Dado un check-in ya registrado, cuando repite confirmar llegada, entonces se conserva una sola llegada con su registro original.

**Resultado / poscondición**

Llegada registrada o rechazada con motivo; no sustituye pago ni cierre.

**Dependencias y relaciones**

[HU-D10](#hu-d10), [HU-D30](#hu-d30), [HU-E07](#hu-e07).

**Entrega 1: pantallas, navegación y simulación**

Check-in cercano/lejano y permiso denegado, con coordenadas ficticias. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Radio y ventana temporal se configuran para la demo. Si no comparte ubicación, se informa que no se registró check-in; esto no impide reseñar después del cierre.

---

<a id="hu-d30"></a>

### HU-D30 · Adjuntar fotografía de llegada

**Módulo:** Experiencia móvil e interacción. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero tomar una fotografía de check-in para acompañar el registro de mi llegada.

**Objetivo y alcance**

Comprende capturar, previsualizar y asociar una fotografía al check-in. La fotografía es recomendada y opcional; la conservación técnica se definirá antes de integrar almacenamiento real.

**Precondiciones**

- Existe reserva propia y acceso al flujo de check-in.

**Flujo principal**

1. Elige agregar fotografía.
2. Autoriza cámara si corresponde.
3. Toma una foto y la previsualiza.
4. Confirma o repite.
5. El sistema la vincula al check-in y muestra resultado.

**Alternativas y errores**

- Permiso denegado: permite volver.
- Cancela captura: no adjunta imagen.
- Fallo al guardar: informa y no muestra una imagen como almacenada.

**Reglas de negocio**

RN14, RN16, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una captura confirmada, cuando guarda la fotografía, entonces queda asociada a esa reserva.
- **CA-02:** Dado una captura cancelada, cuando regresa, entonces no se adjunta ninguna imagen.
- **CA-03:** Dado un permiso denegado, cuando abre cámara, entonces se informa la limitación sin cerrar la aplicación.

- **CA-04:** Dado una imagen cuya carga simulada falla, cuando consulta el check-in, entonces no aparece como fotografía guardada y puede reintentar.

- **CA-05:** Dado un check-in válido, cuando omite la fotografía recomendada, entonces el check-in se conserva y no se exige una imagen para reseñar después del cierre.

**Resultado / poscondición**

Fotografía vinculada al check-in correspondiente cuando se guarda exitosamente.

**Dependencias y relaciones**

[HU-D29](#hu-d29).

**Entrega 1: pantallas, navegación y simulación**

Captura y previsualización simuladas, cancelar y fallo; no se requiere foto real. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Fotografía recomendada y opcional. El almacenamiento de producción no se implementa en esta entrega.

---

<a id="hu-d31"></a>

### HU-D31 · Calificar después de asistir

**Módulo:** Experiencia móvil e interacción. **Actor principal:** deportista. **Estado:** Revisada documentalmente.

**Historia**

Como deportista, quiero escribir una reseña y calificación para compartir mi experiencia en un establecimiento.

**Objetivo y alcance**

Comprende publicar una opinión vinculada a una reserva elegible. La reserva debe estar cerrada por el establecimiento; no se exige check-in ni fotografía para reseñar.

**Precondiciones**

- Es titular de la reserva.
- La actividad figura cerrada por el establecimiento. El check-in y la fotografía son recomendados, pero no obligatorios.

**Flujo principal**

1. Abre la reserva terminada.
2. Selecciona Calificar.
3. Ingresa puntuación y comentario.
4. Revisa y envía.
5. El sistema valida elegibilidad y publica la reseña vinculada a la reserva.

**Alternativas y errores**

- Actividad sin cierre: explica que todavía no puede calificar.
- Puntuación fuera del rango: solicita corregir.
- Reseña ya existente: no duplica; edición queda sujeta a decisión posterior.

**Reglas de negocio**

RN15, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una actividad cerrada propia, cuando envía puntuación válida, entonces se registra su reseña.
- **CA-02:** Dado una reserva solo con horario vencido, cuando intenta reseñar, entonces espera el cierre del establecimiento.
- **CA-03:** Dado una puntuación fuera de 1 a 5, cuando envía, entonces se rechaza el dato.

- **CA-04:** Dado una reserva cerrada sin check-in ni fotografía, cuando su titular envía una reseña válida, entonces se admite la reseña.

**Resultado / poscondición**

Reseña asociada a experiencia elegible y visible en la ficha.

**Dependencias y relaciones**

[HU-D10](#hu-d10), [HU-E07](#hu-e07), [HU-E12](#hu-e12).

**Entrega 1: pantallas, navegación y simulación**

Formulario de 1 a 5, éxito, puntuación inválida y actividad no elegible. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Cierre del establecimiento requerido; check-in y fotografía opcionales. Para esta versión se define una reseña por reserva; la edición posterior no se incluye.

---

<a id="hu-c07"></a>

### HU-C07 · Consultar notificaciones

**Módulo:** Experiencia móvil e interacción. **Actor principal:** usuario autenticado. **Estado:** Revisada documentalmente.

**Historia**

Como usuario autenticado, quiero recibir y consultar avisos de mis operaciones para saber cuándo debo actuar y qué cambió.

**Objetivo y alcance**

Comprende bandeja, lectura y apertura del contexto vigente de cada aviso. Los eventos se originan en las historias de negocio relacionadas.

**Precondiciones**

- Sesión activa.
- Existen eventos propios o una bandeja vacía.

**Flujo principal**

1. Abre la bandeja o un aviso.
2. Consulta evento, fecha y operación relacionada.
3. Abre el detalle actual.
4. Marca el aviso como leído.
5. Regresa a la bandeja actualizada.

**Alternativas y errores**

- Notificación antigua: el detalle muestra el estado vigente.
- Permiso de notificación del sistema denegado: conserva bandeja interna.
- Evento repetido: evita avisos duplicados de la misma transición.

**Reglas de negocio**

RN08, RN10, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una solicitud aceptada, cuando se genera el evento, entonces el deportista recibe aviso con su plazo de pago.
- **CA-02:** Dado un pago exitoso, cuando se registra, entonces deportista y establecimiento reciben confirmación.
- **CA-03:** Dado un reembolso realizado, cuando se registra, entonces el deportista recibe aviso de devolución al origen.
- **CA-04:** Dado permiso de avisos denegado, cuando abre la bandeja, entonces consulta allí los cambios sin depender del push.

- **CA-05:** Dado un aviso no leído, cuando lo marca como leído, entonces su estado cambia y permanece leído al reabrir la bandeja.
- **CA-06:** Dado un evento de negocio ya notificado, cuando se procesa otra vez el mismo evento, entonces no crea un segundo aviso idéntico para el mismo destinatario.

**Resultado / poscondición**

Avisos consultados y estado de lectura actualizado por cuenta.

**Dependencias y relaciones**

[HU-D08](#hu-d08), [HU-D12](#hu-d12), [HU-D17](#hu-d17), [HU-E13](#hu-e13).

**Entrega 1: pantallas, navegación y simulación**

Bandeja con aceptación, pago, vencimiento, avance de fila y reembolso; avisos simulados. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-c08"></a>

### HU-C08 · Reportar una incidencia

**Módulo:** Experiencia móvil e interacción. **Actor principal:** usuario autenticado. **Estado:** Revisada documentalmente.

**Historia**

Como usuario autenticado, quiero reportar contenido o comportamiento inapropiado para solicitar revisión de la plataforma.

**Objetivo y alcance**

Comprende enviar una incidencia y recibir constancia de recepción. La investigación y la decisión pertenecen al administrador.

**Precondiciones**

- Existe contenido o interacción reportable accesible para la cuenta.

**Flujo principal**

1. Abre Reportar desde el elemento.
2. Selecciona motivo y describe la situación.
3. Revisa y envía.
4. El sistema registra el reporte y su contexto.
5. Muestra confirmación de recepción.

**Alternativas y errores**

- Descripción o motivo requerido ausente: solicita completar.
- Elemento retirado: permite informar o muestra estado, según contexto.
- Envío repetido: no crea duplicados de la misma acción.

**Reglas de negocio**

RN18, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un reporte completo, cuando lo envía, entonces recibe confirmación y queda pendiente.
- **CA-02:** Dado un reporte sin motivo, cuando lo envía, entonces se solicita completar.
- **CA-03:** Dado un reporte recibido, cuando se registra, entonces no se bloquea automáticamente al denunciado.

**Resultado / poscondición**

Reporte pendiente de revisión; no sanciona automáticamente a la persona reportada.

**Dependencias y relaciones**

[HU-A03](#hu-a03), [HU-A04](#hu-a04).

**Entrega 1: pantallas, navegación y simulación**

Formulario y confirmación con reporte ficticio; validación de campos. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Para la demo: motivos de información incorrecta, contenido inapropiado o problema de interacción; descripción obligatoria y vínculo al elemento. El mismo reenvío no duplica reporte.

---

## Gestión del establecimiento

<a id="hu-e01"></a>

### HU-E01 · Consultar y corregir la validación

**Módulo:** Gestión del establecimiento. **Actor principal:** establecimiento registrado. **Estado:** Revisada documentalmente.

**Historia**

Como establecimiento registrado, quiero conocer el resultado de mi validación y corregir datos para habilitar mi oferta cuando cumpla los requisitos.

**Objetivo y alcance**

Comprende consultar observaciones, corregir y reenviar el registro. No permite que el negocio se apruebe a sí mismo por la vía manual.

**Precondiciones**

- Cuenta de establecimiento activa.
- Existe un registro del negocio.

**Flujo principal**

1. Abre estado de validación.
2. Consulta resultado y observaciones.
3. Corrige los datos requeridos.
4. Reenvía a revisión o ejecuta la consulta simulada habilitada.
5. Consulta el nuevo estado.

**Alternativas y errores**

- Sin observaciones pendientes: muestra el estado actual.
- Datos aún incompletos: no finaliza reenvío.
- Consulta ficticia fallida: no declara aprobado el negocio.

**Reglas de negocio**

RN03, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un rechazo con observaciones, cuando consulta su registro, entonces ve qué debe corregir.
- **CA-02:** Dado datos corregidos, cuando reenvía, entonces queda pendiente de la nueva evaluación.
- **CA-03:** Dado validación pendiente, cuando intenta publicar, entonces no aparece oferta pública.

**Resultado / poscondición**

Datos corregidos y revisión actualizada; publicación condicionada a validación.

**Dependencias y relaciones**

[HU-C02](#hu-c02), [HU-A01](#hu-a01), [HU-A02](#hu-a02).

**Entrega 1: pantallas, navegación y simulación**

Estado pendiente, rechazado y validado; edición y reenvío. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

La demo compara nombre, NIT y datos de contacto/ubicación ficticios. Cambios de identidad requieren revisión; no se solicitan documentos legales reales.

---

<a id="hu-e02"></a>

### HU-E02 · Editar la ficha del negocio

**Módulo:** Gestión del establecimiento. **Actor principal:** establecimiento. **Estado:** Revisada documentalmente.

**Historia**

Como establecimiento, quiero actualizar información, ubicación y fotografías para presentar mi oferta con datos vigentes.

**Objetivo y alcance**

Comprende mantener información pública y fotografías del negocio propio. Los cambios de identidad sujetos a revalidación se detallarán en PV09.

**Precondiciones**

- Cuenta de establecimiento activa y acceso a su propia ficha.

**Flujo principal**

1. Abre Mi establecimiento.
2. Edita descripción, contacto y ubicación.
3. Selecciona o toma fotografías.
4. Previsualiza y guarda.
5. El sistema actualiza los datos permitidos y su visibilidad según validación.

**Alternativas y errores**

- Ubicación inválida: solicita corrección.
- Permiso de cámara denegado: permite conservar imágenes.
- Intento de cambiar el NIT desde la ficha: no se permite; se informa que exige revisión de identidad.

**Reglas de negocio**

RN01, RN03, RN16. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una ficha propia validada, cuando guarda una descripción, entonces la ficha pública la refleja.
- **CA-02:** Dado otra cuenta de establecimiento, cuando intenta editarla, entonces no se permite.
- **CA-03:** Dado una fotografía cancelada, cuando sale del selector, entonces se conserva la anterior.

**Resultado / poscondición**

Ficha actualizada sin acceder a negocios de otras cuentas.

**Dependencias y relaciones**

[HU-E01](#hu-e01), [HU-D03](#hu-d03).

**Entrega 1: pantallas, navegación y simulación**

Edición, galería de demo, selector de ubicación y errores. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Esta historia edita la ficha del negocio, no su NIT. La gestión de varias sedes y el cambio de identidad no tienen recorrido en esta versión y no alteran reservas existentes.

---

<a id="hu-e03"></a>

### HU-E03 · Gestionar servicios

**Módulo:** Gestión del establecimiento. **Actor principal:** establecimiento validado. **Estado:** Revisada documentalmente.

**Historia**

Como establecimiento validado, quiero crear y editar actividades o espacios para publicar lo que pueden reservar los deportistas.

**Objetivo y alcance**

Comprende crear y editar servicios de espacio o clase. Calendario y capacidad se gestionan en HU-E04.

**Precondiciones**

- Negocio validado.
- Existe acceso a su catálogo.

**Flujo principal**

1. Abre Servicios y elige crear o editar.
2. Define nombre, categoría, modalidad, descripción, precio y duración.
3. Configura espacio completo o clase con cupos.
4. Revisa y guarda.
5. Accede a horarios del servicio.

**Alternativas y errores**

- Precio o duración inválidos: no guarda.
- Negocio no validado: no publica.
- Cambio sobre servicio con reservas existentes: no altera compromisos sin tratamiento explícito.

**Reglas de negocio**

RN03, RN05, RN09. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un negocio validado y datos completos, cuando crea un servicio, entonces aparece en su catálogo.
- **CA-02:** Dado duración no positiva, cuando guarda, entonces se solicita corregir.
- **CA-03:** Dado un negocio pendiente, cuando intenta publicar, entonces se bloquea publicación.

**Resultado / poscondición**

Servicio propio guardado con modalidad y datos válidos.

**Dependencias y relaciones**

[HU-E02](#hu-e02), [HU-E04](#hu-e04).

**Entrega 1: pantallas, navegación y simulación**

Formulario de cancha y clase; error de precio y negocio pendiente. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Para esta versión, los cambios que afectan fechas, precios o capacidad comprometidos se rechazan con explicación; no se modifican reservas ya acordadas.

---

<a id="hu-e04"></a>

### HU-E04 · Gestionar horarios y capacidad

**Módulo:** Gestión del establecimiento. **Actor principal:** establecimiento. **Estado:** Revisada documentalmente.

**Historia**

Como establecimiento, quiero configurar disponibilidad y cupos para controlar qué puede reservarse sin sobreasignación.

**Objetivo y alcance**

Comprende publicar disponibilidad y ajustar capacidad sin borrar compromisos vigentes. Reprogramar reservas existentes requiere una regla adicional.

**Precondiciones**

- Servicio propio existente.

**Flujo principal**

1. Abre calendario del servicio.
2. Define fecha, inicio y fin.
3. Asigna capacidad si es una clase o disponibilidad del espacio.
4. Guarda y consulta el calendario.
5. Bloquea horarios no comprometidos cuando corresponda.

**Alternativas y errores**

- Fin anterior o igual al inicio: no guarda.
- Bloqueo que afecta reserva confirmada o turno retenido: advierte y no elimina el compromiso automáticamente.
- Capacidad inferior a compromisos actuales: no aplica la reducción.

**Reglas de negocio**

RN05, RN06, RN07. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un horario válido, cuando lo publica, entonces aparece en disponibilidad.
- **CA-02:** Dado una capacidad menor que cupos confirmados o retenidos, cuando intenta reducirla, entonces se rechaza la reducción.
- **CA-03:** Dado un espacio comprometido, cuando intenta bloquearlo, entonces no borra la reserva existente.

- **CA-04:** Dado un horario con inicio igual a fin, cuando intenta guardarlo, entonces el sistema rechaza el intervalo e identifica el error.

**Resultado / poscondición**

Horarios y capacidad válidos, respetando asignaciones existentes.

**Dependencias y relaciones**

[HU-E03](#hu-e03), [HU-D04](#hu-d04).

**Entrega 1: pantallas, navegación y simulación**

Calendario de establecimiento con horario libre, apartado, completo y bloqueado. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Un cupo por deportista y capacidad que incluye turnos retenidos. Esta versión no permite modificar horarios con compromisos vigentes; se informa el motivo.

---

<a id="hu-e05"></a>

### HU-E05 · Configurar condiciones

**Módulo:** Gestión del establecimiento. **Actor principal:** establecimiento. **Estado:** Revisada documentalmente.

**Historia**

Como establecimiento, quiero definir condiciones y plazo de pago para establecer reglas claras para mis reservas.

**Objetivo y alcance**

Comprende definir parámetros por servicio y mostrar condiciones antes de reservar. Guarda la versión aplicable a cada solicitud; no permite cambiar retroactivamente sus condiciones.

**Precondiciones**

- Cuenta del establecimiento activa.
- Servicio o ámbito de condiciones seleccionado.

**Flujo principal**

1. Abre Condiciones.
2. Configura plazo máximo de pago, cancelación, porcentaje y plazo de devolución y transferibilidad.
3. Añade otras condiciones visibles.
4. Revisa los datos y guarda.
5. Consulta cómo se presentan antes de reservar.

**Alternativas y errores**

- Plazo no positivo o devolución fuera de 0 a 100: no guarda.
- Reglas contradictorias: solicita corregir.
- Condiciones nuevas: se aplican a futuras solicitudes; las existentes conservan las condiciones que conoció el deportista al solicitar.

**Reglas de negocio**

RN07, RN09, RN10. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un plazo válido, cuando lo guarda, entonces los nuevos turnos aceptados usan ese plazo.
- **CA-02:** Dado un porcentaje superior a 100, cuando guarda, entonces se rechaza el valor.
- **CA-03:** Dado condiciones guardadas, cuando el deportista revisa el servicio, entonces puede leerlas antes de pagar.

- **CA-04:** Dado un plazo de pago cero o negativo, cuando intenta guardarlo, entonces no se acepta la configuración.

- **CA-05:** Dado una solicitud registrada con unas condiciones, cuando el negocio modifica condiciones para solicitudes nuevas, entonces la solicitud existente conserva su versión original.

**Resultado / poscondición**

Condiciones disponibles antes de solicitar y pagar.

**Dependencias y relaciones**

[HU-D03](#hu-d03), [HU-D09](#hu-d09), [HU-D11](#hu-d11).

**Entrega 1: pantallas, navegación y simulación**

Editor con plazo configurable y vista previa de condiciones. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se conservan las condiciones de cada solicitud. Para esta versión se editan por servicio, incluidos plazo de pago, cancelación, porcentaje y plazo de devolución y transferibilidad; las condiciones particulares adicionales se muestran como texto.

---

<a id="hu-e06"></a>

### HU-E06 · Aceptar o rechazar solicitudes

**Módulo:** Gestión del establecimiento. **Actor principal:** establecimiento. **Estado:** Revisada documentalmente.

**Historia**

Como establecimiento, quiero revisar la solicitud con prioridad para asignar mi disponibilidad de forma ordenada.

**Objetivo y alcance**

Comprende decidir sobre el solicitante elegible con prioridad. La aceptación habilita plazo de pago; no confirma un pago inexistente.

**Precondiciones**

- Existe solicitud con turno vigente para su servicio.
- Hay recurso o cupo que puede apartarse.

**Flujo principal**

1. Abre solicitudes y selecciona la que tiene prioridad.
2. Consulta deportista, horario y disponibilidad.
3. Acepta o rechaza indicando motivo cuando corresponda.
4. Si acepta, el sistema aparta el recurso e inicia el plazo configurado.
5. Notifica al deportista con la acción de pago.

**Alternativas y errores**

- Otro usuario está con turno vigente de pago: no se permite sobreasignar el recurso.
- Solicitud ya vencida o resuelta: muestra estado actual.
- Rechazo: no habilita pago.

**Reglas de negocio**

RN05, RN06, RN07, RN08. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una solicitud elegible, cuando la acepta, entonces se inicia el plazo configurado y se avisa al deportista.
- **CA-02:** Dado una solicitud rechazada, cuando guarda el motivo, entonces no se habilita pago.
- **CA-03:** Dado un recurso con turno de pago vigente, cuando acepta otra para ese recurso, entonces no se sobreasigna.

- **CA-04:** Dado una aceptación registrada, cuando llega la notificación al deportista, entonces el vencimiento corresponde a la aceptación y no a la lectura del aviso.

**Resultado / poscondición**

Solicitud aceptada pendiente de pago o rechazada; aceptación no equivale a pago.

**Dependencias y relaciones**

[HU-D06](#hu-d06), [HU-D07](#hu-d07), [HU-E05](#hu-e05), [HU-D09](#hu-d09).

**Entrega 1: pantallas, navegación y simulación**

Bandeja de solicitudes, aceptar/rechazar y recurso apartado. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Ratificado: rechazo, retiro o incompatibilidad liberan el turno y proponen al siguiente para nueva aceptación del establecimiento.

---

<a id="hu-e07"></a>

### HU-E07 · Consultar agenda y cerrar actividades

**Módulo:** Gestión del establecimiento. **Actor principal:** establecimiento. **Estado:** Revisada documentalmente.

**Historia**

Como establecimiento, quiero seguir mis reservas y confirmar la finalización para organizar la atención y liberar el espacio al terminar.

**Objetivo y alcance**

Comprende el seguimiento operativo de una reserva desde la agenda hasta su cierre. Se distinguen tres acciones: consultar, avisar al acabar el horario y confirmar cierre. El pago y la cancelación quedan en otras historias.

**Precondiciones**

- Cuenta del negocio activa.
- Reservas propias con horarios y estados.

**Flujo principal**

La consulta de agenda es el punto de entrada. El aviso por fin de horario puede producirse sin que el establecimiento abra la agenda; el cierre requiere una acción explícita suya. Los criterios verifican estas acciones por separado.

1. Abre agenda y consulta fecha y reserva.
2. Revisa pago, llegada y horario.
3. Al alcanzar la hora final, el sistema indica horario finalizado y avisa.
4. Si el deportista continúa, el establecimiento envía aviso de salida.
5. El establecimiento confirma el cierre de la actividad.
6. El sistema registra el cierre y actualiza historial.

**Alternativas y errores**

- Hora final no alcanzada: no presenta fin de horario automático.
- Horario finalizado sin cierre: mantiene ambos estados diferenciados.
- Cierre repetido: no genera cierres ni avisos duplicados.

**Reglas de negocio**

RN08, RN14, RN15. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una reserva de 14:00 a 16:00, cuando llega la hora 16:00, entonces se muestra fin de horario sin inventar un cierre manual.
- **CA-02:** Dado una actividad con tiempo cumplido, cuando el establecimiento confirma cierre, entonces se registra como cerrada sin pedir aceptación del deportista.
- **CA-03:** Dado un usuario aún en el espacio, cuando el negocio envía aviso, entonces recibe indicación de salida sin extender el horario.

- **CA-04:** Dado una actividad ya cerrada, cuando el establecimiento vuelve a confirmar cierre, entonces no se duplica el registro ni el aviso.
- **CA-05:** Dado una reserva de otro establecimiento, cuando intenta cerrarla, entonces se rechaza la operación.
- **CA-06:** Dado una actividad cuyo tiempo terminó, cuando el establecimiento envía aviso de salida, entonces el aviso se asocia a esa reserva sin modificar su hora final.

**Resultado / poscondición**

Actividad cerrada por el establecimiento; el deportista no debe confirmar su salida para cerrar.

**Dependencias y relaciones**

[HU-D10](#hu-d10), [HU-D29](#hu-d29), [HU-D31](#hu-d31), [HU-C07](#hu-c07).

**Entrega 1: pantallas, navegación y simulación**

Agenda, fin de horario, aviso de salida y cierre manual; reloj de demo controlable. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

La reseña requiere cierre del establecimiento, sin exigir check-in. El cierre anticipado y el registro específico de inasistencia quedan fuera del recorrido definido para esta versión.

---

<a id="hu-e08"></a>

### HU-E08 · Consultar pagos de reservas

**Módulo:** Gestión del establecimiento. **Actor principal:** establecimiento. **Estado:** Revisada documentalmente.

**Historia**

Como establecimiento, quiero ver los pagos simulados de mis actividades para distinguir reservas confirmadas de turnos pendientes.

**Objetivo y alcance**

Comprende consultar resultados financieros simulados de reservas propias. No cobra al deportista ni altera el resultado desde la consulta.

**Precondiciones**

- Existen solicitudes o reservas del negocio.

**Flujo principal**

1. Abre la reserva o panel de pagos.
2. Consulta importe, estado y referencia ficticia.
3. Distingue pendiente, exitoso, rechazado y vencido.
4. Accede al detalle de la reserva.
5. Consulta los avisos relacionados.

**Alternativas y errores**

- Pago fallido: no lo muestra como ingreso exitoso.
- No existe pago: muestra pendiente sin comprobante inventado.
- Negocio ajeno: restringe consulta.

**Reglas de negocio**

RN07, RN08, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un pago exitoso, cuando consulta la reserva, entonces ve confirmado el pago y su referencia.
- **CA-02:** Dado un pago rechazado, cuando consulta el panel, entonces no figura como exitoso.
- **CA-03:** Dado un pago pendiente, cuando abre comprobante, entonces no se inventa un comprobante de éxito.

**Resultado / poscondición**

Estado financiero simulado visible sin revelar credenciales de pago.

**Dependencias y relaciones**

[HU-D09](#hu-d09), [HU-E07](#hu-e07), [HU-C07](#hu-c07).

**Entrega 1: pantallas, navegación y simulación**

Listado de pagos y comprobante con datos ficticios enmascarados. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-e09"></a>

### HU-E09 · Gestionar reembolsos

**Módulo:** Gestión del establecimiento. **Actor principal:** establecimiento. **Estado:** Revisada documentalmente.

**Historia**

Como establecimiento, quiero registrar las devoluciones simuladas aplicables para cumplir las condiciones de cancelación o transferencia.

**Objetivo y alcance**

Comprende ejecutar una devolución ficticia elegible una sola vez y notificar el resultado. El importe debe corresponder a las condiciones aplicables.

**Precondiciones**

- Existe pago asociado a una reserva propia.
- Hay cancelación o transferencia que origina devolución.

**Flujo principal**

1. Abre devoluciones pendientes.
2. Consulta motivo, importe y condiciones aplicables.
3. Confirma el reembolso simulado al medio de origen.
4. El sistema registra éxito o fallo.
5. Si es exitoso, notifica al deportista e informa el resultado.

**Alternativas y errores**

- No corresponde devolución: muestra la condición.
- Reembolso fallido: sigue sin constar como realizado.
- Ya realizado: evita un segundo registro de devolución.

**Reglas de negocio**

RN09, RN10, RN11, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una devolución aplicable, cuando confirma un resultado exitoso, entonces se avisa al deportista que fue devuelta al origen.
- **CA-02:** Dado una devolución ya realizada, cuando repite la acción, entonces no duplica su importe.
- **CA-03:** Dado un fallo de devolución, cuando consulta estado, entonces figura fallida o pendiente, nunca realizada.

- **CA-04:** Dado una devolución simulada exitosa, cuando el deportista abre su aviso, entonces coinciden reserva, importe y medio de origen enmascarado.

- **CA-05:** Dado una reserva con condiciones conservadas y devolución aplicable, cuando se calcula la devolución, entonces importe y plazo corresponden a esa versión de condiciones, no a cambios posteriores.

**Resultado / poscondición**

Reembolso registrado una sola vez con aviso al beneficiario cuando se realiza.

**Dependencias y relaciones**

[HU-D11](#hu-d11), [HU-D12](#hu-d12), [HU-D16](#hu-d16), [HU-C07](#hu-c07).

**Entrega 1: pantallas, navegación y simulación**

Panel de devoluciones y confirmación simulada con fallo y éxito. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Ratificado: devolución según las condiciones conservadas de la solicitud, incluido su importe y el plazo configurado por el negocio, también tras una transferencia.

---

<a id="hu-e10"></a>

### HU-E10 · Aprobar transferencias

**Módulo:** Gestión del establecimiento. **Actor principal:** establecimiento. **Estado:** Revisada documentalmente.

**Historia**

Como establecimiento, quiero revisar el cambio de titular solicitado para autorizarlo según mis condiciones.

**Objetivo y alcance**

Comprende revisar y decidir sobre un destinatario de transferencia. La titularidad no debe cambiar por la sola aprobación.

**Precondiciones**

- Reserva del negocio con publicación e interesado que aceptó tomarla.

**Flujo principal**

1. Abre la solicitud de transferencia.
2. Consulta propietario, interesado, horario y condiciones.
3. Revisa elegibilidad.
4. Aprueba o rechaza con motivo.
5. El sistema notifica el resultado, aparta el turno de transferencia e inicia el plazo configurado para que el destinatario aprobado pague.

**Alternativas y errores**

- Condiciones incumplidas: rechaza con explicación.
- Transferencia ya completada: no permite otra aprobación.
- Aprobación concurrente para otro interesado: mantiene una sola asignación activa.

**Reglas de negocio**

RN04, RN09, RN11, RN12. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un interesado elegible, cuando aprueba, entonces el destinatario recibe aviso para continuar.
- **CA-02:** Dado una solicitud rechazada, cuando registra motivo, entonces el propietario conserva la reserva.
- **CA-03:** Dado una transferencia completada, cuando intenta aprobar otro interesado, entonces no se duplica la titularidad.

**Resultado / poscondición**

Aprobación o rechazo registrado; aún no cambia titular sin pago exitoso propuesto.

**Dependencias y relaciones**

[HU-D15](#hu-d15), [HU-D16](#hu-d16), [HU-D17](#hu-d17).

**Entrega 1: pantallas, navegación y simulación**

Bandeja y detalle de transferencias con aprobación/rechazo. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Ratificado: orden de llegada y plazo de pago configurable después de cada aprobación.

---

<a id="hu-e11"></a>

### HU-E11 · Responder consultas

**Módulo:** Gestión del establecimiento. **Actor principal:** establecimiento. **Estado:** Revisada documentalmente.

**Historia**

Como establecimiento, quiero contestar mensajes de deportistas para resolver dudas sobre mis servicios.

**Objetivo y alcance**

Comprende atención en conversaciones dirigidas al negocio propio. No permite consultar chats privados ajenos.

**Precondiciones**

- Cuenta del negocio activa.
- Existe conversación dirigida al establecimiento.

**Flujo principal**

1. Abre bandeja de atención.
2. Selecciona la conversación.
3. Consulta la pregunta y contexto de reserva si está disponible.
4. Redacta y envía respuesta.
5. Consulta estado de envío.

**Alternativas y errores**

- Mensaje vacío: no envía.
- Fallo de envío: permite reintentar sin duplicar.
- Conversación de otro negocio: deniega acceso.

**Reglas de negocio**

RN13, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una conversación propia, cuando envía respuesta, entonces el deportista la ve en ese canal.
- **CA-02:** Dado una conversación ajena, cuando intenta abrirla, entonces no accede.
- **CA-03:** Dado un mensaje fallido, cuando lo revisa, entonces se muestra el estado y opción de reintento.

**Resultado / poscondición**

Respuesta incorporada al canal de atención correcto.

**Dependencias y relaciones**

[HU-D19](#hu-d19).

**Entrega 1: pantallas, navegación y simulación**

Bandeja y chat del establecimiento con datos ficticios. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-e12"></a>

### HU-E12 · Consultar y responder reseñas

**Módulo:** Gestión del establecimiento. **Actor principal:** establecimiento. **Estado:** Revisada documentalmente.

**Historia**

Como establecimiento, quiero atender opiniones sobre mis servicios para dar respuesta a las experiencias de los deportistas.

**Objetivo y alcance**

Comprende consultar reseñas recibidas y agregar una respuesta identificada. No permite alterar el texto ni la puntuación del deportista.

**Precondiciones**

- Existe ficha del negocio.
- Puede haber reseñas elegibles publicadas.

**Flujo principal**

1. Abre Reseñas.
2. Consulta puntuación, comentario y servicio asociado.
3. Selecciona una reseña y redacta respuesta.
4. Envía.
5. La ficha muestra respuesta identificada como del establecimiento.

**Alternativas y errores**

- Sin reseñas: muestra estado vacío.
- Respuesta vacía: no guarda.
- No puede modificar la puntuación o texto del deportista.

**Reglas de negocio**

RN15, RN18. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado una reseña propia del negocio, cuando responde, entonces la respuesta aparece identificada como establecimiento.
- **CA-02:** Dado una opinión recibida, cuando consulta acciones, entonces no puede editar la puntuación del deportista.
- **CA-03:** Dado ninguna reseña, cuando abre el listado, entonces se muestra estado vacío.

**Resultado / poscondición**

Respuesta del negocio asociada a la reseña sin alterar la opinión original.

**Dependencias y relaciones**

[HU-D31](#hu-d31), [HU-C08](#hu-c08).

**Entrega 1: pantallas, navegación y simulación**

Listado y formulario de respuesta, sin reseñas y error. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-e13"></a>

### HU-E13 · Gestionar el siguiente turno

**Módulo:** Gestión del establecimiento. **Actor principal:** establecimiento. **Estado:** Revisada documentalmente.

**Historia**

Como establecimiento, quiero recibir automáticamente al siguiente solicitante para continuar la asignación cuando vence el pago anterior.

**Objetivo y alcance**

Comprende detectar el vencimiento, proponer al siguiente y gestionar su aceptación. La detección es automática y la nueva aceptación es manual.

**Precondiciones**

- Existe una fila ordenada.
- El turno aceptado anterior vence sin pago exitoso.

**Flujo principal**

1. El sistema detecta vencimiento, marca el turno vencido y libera su apartado.
2. Selecciona automáticamente al siguiente solicitante disponible.
3. Notifica al establecimiento quién perdió el turno y quién sigue.
4. El establecimiento revisa y acepta al nuevo solicitante.
5. Se aparta el recurso e inicia un nuevo plazo; se notifica al nuevo deportista.

**Alternativas y errores**

- Fila vacía: se notifica el vencimiento y queda disponibilidad sin asignar.
- Pago anterior ya confirmado: no avanza la fila.
- Nuevo solicitante con cruce: se marca incompatible, se le notifica y se propone al siguiente sin habilitar pago al incompatible.

**Reglas de negocio**

RN04, RN05, RN06, RN07, RN08. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un turno sin pago cuyo plazo vence, cuando se procesa vencimiento, entonces se notifica al negocio y se selecciona al siguiente.
- **CA-02:** Dado el siguiente seleccionado sin aceptación, cuando consulta su detalle, entonces no puede pagar ni corre su plazo.
- **CA-03:** Dado un turno anterior ya pagado, cuando se ejecuta revisión de vencimientos, entonces no se reasigna el recurso.
- **CA-04:** Dado una fila vacía, cuando vence el turno, entonces el recurso queda sin nuevo solicitante.

- **CA-05:** Dado el siguiente usuario aceptado, cuando comienza su plazo, entonces dispone del plazo configurado completo desde su propia aceptación.
- **CA-06:** Dado un pago previo fallido antes del vencimiento, cuando se revisa la fila, entonces no se adelanta automáticamente al siguiente mientras siga vigente el turno.

- **CA-07:** Dado un solicitante con conflicto de horario, cuando se intenta aceptar su turno, entonces se le informa la incompatibilidad y se propone al siguiente para aprobación.

**Resultado / poscondición**

Siguiente turno propuesto automáticamente y pago habilitado solo después de aceptación del establecimiento.

**Dependencias y relaciones**

[HU-E06](#hu-e06), [HU-E05](#hu-e05), [HU-D32](#hu-d32), [HU-D09](#hu-d09), [HU-C07](#hu-c07).

**Entrega 1: pantallas, navegación y simulación**

Escenario Juan Carlos vence y otro solicitante pasa a revisión; aviso y nueva aceptación. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Ratificado: la fila avanza tras rechazo, retiro, incompatibilidad o vencimiento. Cada siguiente necesita aceptación; no se habilita pago desde el inicio de la actividad.

---

## Administración

<a id="hu-a01"></a>

### HU-A01 · Revisar establecimientos pendientes

**Módulo:** Administración. **Actor principal:** administrador. **Estado:** Revisada documentalmente.

**Historia**

Como administrador, quiero consultar registros y datos de negocios para evaluar su validación.

**Objetivo y alcance**

Comprende consultar expedientes y sus datos disponibles. La consulta no constituye una decisión de aprobación.

**Precondiciones**

- Cuenta administradora habilitada.
- Hay registros o bandeja vacía.

**Flujo principal**

1. Abre validaciones.
2. Filtra por estado.
3. Selecciona un establecimiento.
4. Consulta datos enviados, NIT y resultado de consulta simulada si existe.
5. Continúa a decisión.

**Alternativas y errores**

- No hay pendientes: muestra estado vacío.
- Datos faltantes: los identifica sin asumir validez.
- Cuenta no administradora: deniega acceso.

**Reglas de negocio**

RN01, RN03, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un registro pendiente, cuando abre su detalle, entonces consulta datos y resultado simulado disponible.
- **CA-02:** Dado una bandeja vacía, cuando la consulta, entonces no se inventan registros.
- **CA-03:** Dado un deportista, cuando intenta abrir validaciones, entonces no accede.

**Resultado / poscondición**

Expediente consultado sin aprobarlo por el simple hecho de abrirlo.

**Dependencias y relaciones**

[HU-C02](#hu-c02), [HU-A02](#hu-a02).

**Entrega 1: pantallas, navegación y simulación**

Bandeja y expediente ficticio de validación. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-a02"></a>

### HU-A02 · Decidir validación de negocio

**Módulo:** Administración. **Actor principal:** administrador. **Estado:** Revisada documentalmente.

**Historia**

Como administrador, quiero aprobar o rechazar el registro con un motivo para controlar qué establecimientos pueden ofrecer servicios.

**Objetivo y alcance**

Comprende resolver una validación con motivo y comunicarla. Los requisitos de verificación siguen identificados en PV09.

**Precondiciones**

- Cuenta administradora.
- Registro revisable y datos consultados.

**Flujo principal**

1. Revisa el expediente.
2. Elige aprobar o rechazar.
3. Ingresa motivo y confirma.
4. El sistema registra decisión y notifica al negocio.
5. Habilita publicación únicamente cuando queda validado.

**Alternativas y errores**

- Datos insuficientes: no presenta verificación exitosa automática.
- Registro ya resuelto: muestra resultado actual y evita duplicación.
- Rechazo sin motivo: solicita completar.

**Reglas de negocio**

RN03, RN08, RN17. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un expediente revisado, cuando aprueba, entonces el negocio queda validado para publicar.
- **CA-02:** Dado un rechazo, cuando confirma con motivo, entonces el establecimiento recibe el motivo.
- **CA-03:** Dado un rechazo sin explicación, cuando envía, entonces se solicita completarla.

- **CA-04:** Dado una decisión manual exitosa, cuando se consulta su registro, entonces constan administrador, fecha, resultado y motivo.

**Resultado / poscondición**

Validación decidida y comunicada; la consulta ficticia no equivale a certificación legal.

**Dependencias y relaciones**

[HU-A01](#hu-a01), [HU-E01](#hu-e01), [HU-E03](#hu-e03).

**Entrega 1: pantallas, navegación y simulación**

Decisión, motivo y resultado aprobado/rechazado con mock. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Criterio de demo: expediente ficticio con nombre, NIT, contacto y ubicación; los resultados de consulta positivos, negativos e inconclusos se representan explícitamente.

---

<a id="hu-a03"></a>

### HU-A03 · Consultar reportes

**Módulo:** Administración. **Actor principal:** administrador. **Estado:** Revisada documentalmente.

**Historia**

Como administrador, quiero revisar incidencias y su contexto para evaluar si requieren una acción de moderación.

**Objetivo y alcance**

Comprende revisar contexto y estado de incidencias. No aplica una sanción por abrir un reporte.

**Precondiciones**

- Cuenta administradora habilitada.

**Flujo principal**

1. Abre reportes.
2. Filtra por estado o motivo.
3. Selecciona un reporte.
4. Consulta descripción y elemento relacionado.
5. Continúa a resolver.

**Alternativas y errores**

- Contenido ya retirado: muestra lo disponible sin inventar evidencia.
- Sin reportes: estado vacío.
- Acceso no autorizado: restringe la información.

**Reglas de negocio**

RN18. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un reporte pendiente, cuando abre detalle, entonces ve motivo y contexto disponible.
- **CA-02:** Dado un elemento eliminado, cuando abre su reporte, entonces se informa la ausencia de contenido.
- **CA-03:** Dado una cuenta sin rol administrador, cuando consulta la bandeja, entonces no accede.

**Resultado / poscondición**

Reporte consultado con contexto disponible, sin sanción automática.

**Dependencias y relaciones**

[HU-C08](#hu-c08), [HU-A04](#hu-a04).

**Entrega 1: pantallas, navegación y simulación**

Bandeja y detalle de reporte ficticio, incluido contenido no disponible. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Se aplican las reglas compartidas y los criterios de diseño de la sección 5; esta historia no introduce excepciones adicionales.

---

<a id="hu-a04"></a>

### HU-A04 · Resolver reportes

**Módulo:** Administración. **Actor principal:** administrador. **Estado:** Revisada documentalmente.

**Historia**

Como administrador, quiero registrar una decisión de moderación para atender incidencias con trazabilidad.

**Objetivo y alcance**

Comprende descartar un reporte o retirar el contenido reportado con motivo y notificar el resultado. No incorpora sanciones de cuenta ni apelaciones.

**Precondiciones**

- Cuenta administradora.
- Existe reporte consultado y pendiente.

**Flujo principal**

1. Revisa contexto.
2. Elige retirar el contenido reportado o descartar el reporte.
3. Registra justificación.
4. Confirma.
5. El sistema registra responsable, fecha y resultado; informa al reportante y, si retira contenido, a su autor.

**Alternativas y errores**

- Justificación ausente: no finaliza.
- Reporte ya resuelto: muestra decisión y evita repetir la acción.
- Acción fuera de permisos: no se ejecuta.

**Reglas de negocio**

RN18. Consulta las reglas compartidas y las decisiones de la sección 5.

**Criterios de aceptación**

- **CA-01:** Dado un reporte pendiente, cuando resuelve con justificación, entonces quedan decisión y responsable registrados.
- **CA-02:** Dado un reporte ya resuelto, cuando repite resolver, entonces no se duplica la acción.
- **CA-03:** Dado una justificación vacía, cuando confirma, entonces no cierra el reporte.

- **CA-04:** Dado una acción de moderación simulada que falla, cuando se consulta el reporte, entonces no figura como aplicada exitosamente.

- **CA-05:** Dado un retiro de contenido exitoso, cuando se abre la ficha pública, entonces el contenido retirado no se muestra y existe constancia de la decisión.

**Resultado / poscondición**

Reporte resuelto con decisión trazable y efecto definido.

**Dependencias y relaciones**

[HU-A03](#hu-a03), [HU-C08](#hu-c08).

**Entrega 1: pantallas, navegación y simulación**

Resolución con motivo; demo de descartar o retirar contenido. El recorrido se demuestra con mocks; no acredita integración real de servicios.

**Precisiones de alcance**

Para esta versión: descartar con motivo o retirar el contenido reportado. No se incluyen sanciones sobre cuentas ni apelaciones en este recorrido. Se notifica al reportante la resolución y al autor si se retira su contenido.

---

## 8. Verificación de cobertura

| Necesidad acordada | Historias principales |
|---|---|
| Tres roles y cuentas independientes | HU-C01, HU-C02, HU-C03, HU-E01, HU-A01, HU-A02 |
| Bogotá, adultos y doce categorías | HU-C01, HU-D01, HU-D02 |
| Espacios completos y clases | HU-D04, HU-D06, HU-D07, HU-E03, HU-E04 |
| Sin cruces de horarios | HU-D06, HU-D07, HU-D09, HU-D15, HU-D16 |
| Fila y plazo del establecimiento | HU-D08, HU-D32, HU-E05, HU-E06, HU-E13 |
| Aprobación antes de cada pago | HU-D09, HU-E06, HU-E13 |
| Pago, cancelación y devolución simulados | HU-D09, HU-D11, HU-D12, HU-E08, HU-E09 |
| Transferencia publicada y aprobada | HU-D13 a HU-D17, HU-E10 |
| Chats y atención del negocio | HU-D18, HU-D19, HU-E11 |
| Comunidades privadas | HU-D20 a HU-D26 |
| Mapas, sensores y permisos | HU-D05, HU-D26 a HU-D30, HU-C05, HU-C07 |
| Finalización por horario y cierre del establecimiento | HU-E07, HU-D10, HU-D31 |
| Avisos de aceptación, pago, vencimiento y reembolso | HU-C07, HU-E13, HU-D09, HU-E09 |
| Reseñas y moderación | HU-D31, HU-E12, HU-C08, HU-A03, HU-A04 |

## 9. Cierre documental y preparación de la exposición

### Resultado de la revisión

| Comprobación | Resultado |
|---|---|
| Inventario y roles | 57 identificadores únicos; 8 comunes, 32 de deportista, 13 de establecimiento y 4 de administrador |
| Formato | Las 57 historias incluyen actor, objetivo delimitado, precondiciones, flujo, alternativas, reglas, criterios, resultado, relaciones y demostración |
| Criterios | 227 escenarios especificados; numeración consecutiva dentro de cada historia |
| Acuerdos críticos | Fila, plazos, transferencias, sucesión y condiciones de devolución incorporados |
| Ambigüedades | Las decisiones de negocio y los criterios de diseño se distinguen; los flujos principales ya no remiten a un comportamiento indefinido |
| Alcance | Autenticación y backend con mocks; pagos y devoluciones ficticios; marcador y torneos excluidos |
| Implementación | No evaluada por este documento; pantallas y pruebas de recorridos aún deben realizarse |

### Cómo exponer las historias

No es necesario leer las 57 historias en los diez minutos de la sustentación completa. La wiki permite consultar el inventario; la exposición puede ilustrar el formato y la trazabilidad con tres recorridos:

1. **Reserva:** HU-D06 o HU-D07 → HU-E06 → HU-D09. Alternativa de vencimiento: HU-E13 y HU-D32.
2. **Transferencia:** HU-D13 → HU-D15 → HU-E10 → HU-D16 → HU-E09. Mostrar aceptación, pago y devolución como hechos distintos.
3. **Comunidad:** HU-D20 → HU-D21 → HU-D22 → HU-D23. Explicar sucesión y salida con HU-D24 y HU-D25.

El cierre por horario y confirmación del negocio se consulta en HU-E07. Para explicar un criterio basta tomar un escenario Dado / Cuando / Entonces y señalar qué resultado se comprobará en las pantallas.

### Límite del cierre

Esta revisión cierra la redacción de las historias para la entrega de diseño. No implica que estén implementadas ni que toda la entrega esté terminada: falta vincular prototipos, diagrama de clases y navegación Android, probar sus recorridos y revisar su coherencia con el resto de documentación técnica. La selección final del formato de sustentación se mantiene para cuando el equipo complete la entrega.
