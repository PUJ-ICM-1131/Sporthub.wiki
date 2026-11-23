# Entrega final · Implementación multiusuario

Esta página describe la versión final de SportHub (rama `develop`, commit `8fddf86`): qué se implementó para la entrega multiusuario, dónde está en el código, cómo se demuestra con dos dispositivos y qué limitaciones se declaran. El detalle técnico de cada parte está en `docs/Persona-A-Entrega3.md` (Firebase y multiusuario) y `docs/Persona-C-Entrega3.md` (localización y encuentros) del repositorio.

## 1. Qué cambió respecto a la segunda entrega

En la segunda entrega solo la identidad era real (Firebase Authentication y la colección `usuarios`); el catálogo, las reservas, los chats y las comunidades vivían en memoria. En la versión final **todos los datos del dominio se guardan en Cloud Firestore y se sincronizan en tiempo real entre dispositivos**:

- Los almacenes del paquete `domain` (`Reservas`, `Transferencias`, `Mensajes`, `Comunidades`, `Notificaciones`, `Resenas`, `Reportes`, `Negocios`) conservan sus funciones públicas y sus `StateFlow`, de modo que las pantallas no cambiaron; ahora leen de Firestore y escriben en él. `DatosMock` dejó de ser la fuente de datos.
- Se agregó el paquete `data` con la capa de nube: escrituras atómicas (`Nube`), conversión entre modelo y documento (`Mapeos`), escucha por rol (`Sincronizacion`), fotografías compartidas (`FotosRemotas`), encuentros en tiempo real (`Encuentros`) y carga inicial del catálogo (`Semilla`).
- Se agregó la pantalla **Encontrarnos**: los participantes de un chat o de una comunidad comparten su posición en vivo sobre un mapa y acuerdan un punto de reunión.
- Los avisos ya no son locales: cada evento escribe un documento en `notificaciones` para su destinatario, que lo recibe en su propio dispositivo como notificación del sistema.
- `firestore.rules` controla el acceso por rol, propietario, miembro o participante, y valida estados y cupos. Se prueba con 42 casos en el emulador de Firestore (`tools/reglas`).

## 2. Cumplimiento de la rúbrica

| Criterio | Peso | Implementación | Código principal |
|---|---|---|---|
| Base de datos dinámica y múltiples usuarios | 20 % | Cloud Firestore con listeners por colección, limitados a lo que cada rol puede leer. Chats individuales y de comunidad, invitaciones, solicitudes, reservas, pagos, transferencias, reseñas y reportes se ven en todos los dispositivos sin reiniciar. Operaciones concurrentes con lotes atómicos y transacciones (sin reservas duplicadas ni sobreventa de cupos). | `data/Nube.kt`, `data/Sincronizacion.kt`, `data/Mapeos.kt`, `domain/*.kt`, `firestore.rules` |
| Seguimiento de posición en tiempo real | 20 % | Pantalla Encontrarnos: cada participante publica su posición en `encuentros/{id}/sesiones/{sesion}/posiciones/{uid}` y ve las de los demás con su nombre, estado en vivo o desactualizado y punto de reunión. Además, seguimiento propio con ruta por calles, recálculo al desviarse y distancia y tiempo restantes. | `ui/screens/comun/EncontrarnosScreen.kt`, `data/Encuentros.kt`, `utils/LogicaEncuentro.kt`, `ui/screens/deportista/RutaScreen.kt`, `utils/RastreadorUbicacion.kt` |
| Notificaciones | 15 % | Los eventos de un usuario generan un aviso para otro: mensaje nuevo, invitación a una comunidad y su respuesta, solicitud recibida, aprobada o rechazada, pago recibido, reserva confirmada o cancelada, reembolsos, turnos de transferencia y punto de reunión propuesto. El destinatario lo recibe por Firestore y se muestra como notificación del sistema en el canal «actividad»; al tocarla abre la pantalla correspondiente. | `domain/Notificaciones.kt`, `ui/components/AvisosSistema.kt`, `navigation/DestinoNotificacion.kt` |
| Consumo de servicios externos (REST) | 10 % | Mapbox Directions API (`api.mapbox.com/directions/v5`) con Ktor para calcular rutas a pie, en bicicleta y en carro; Firebase Authentication y Cloud Firestore como servicios en la nube. | `utils/DireccionesMapbox.kt`, `domain/Trayectos.kt` |
| Acceso a hardware | 10 % | Cámara, galería (Photo Picker), almacenamiento interno, GPS, acelerómetro y magnetómetro (brújula) y contactos del teléfono (para invitar a una comunidad). | `ui/components/SelectorFoto.kt`, `utils/FotosLocales.kt`, `utils/SensoresBrujula.kt`, `utils/RastreadorUbicacion.kt`, `utils/Agenda.kt` |

## 3. Datos compartidos y concurrencia

`Nube.agrupar { … }` reúne todas las escrituras de una operación y las confirma en un lote atómico, o en una transacción cuando la operación tiene condiciones. Pagar una solicitud y pagar una transferencia usan `Nube.confirmarOperacion`, que espera la respuesta del servidor antes de mostrar el resultado. Si una escritura falla, el error se muestra en un `Snackbar` y `Sincronizacion.reiniciar()` vuelve a leer el estado real.

| Situación | Cómo se resuelve |
|---|---|
| Pulsar «Pagar» dos veces o desde dos dispositivos | Transacción que exige que la solicitud siga en `PAGO`; la reserva y el pago tienen ids deterministas (`r{solicitudId}`, `p{solicitudId}`). |
| Aprobar más solicitudes que cupos | La colección `ocupacion` lleva un contador por actividad, fecha y hora; la transacción y las reglas impiden superar la capacidad. |
| Dos personas se unen a la vez a una transferencia | Cada transferencia tiene un campo `version`; la segunda operación recibe «otra persona modificó esto» y la pantalla se resincroniza. |
| Invitaciones y chats duplicados | Ids deterministas: `{comunidadId}_{invitadoId}` para invitaciones y `uidMenor_uidMayor` para chats individuales. |
| Avisos sin evento | El aviso se escribe en el mismo lote que el hecho que lo origina: si el hecho no se guarda, el aviso tampoco. |

Las colecciones y sus campos se describen en [Modelo de datos](Modelo-de-datos).

## 4. Encuentros en tiempo real

- Un encuentro por chat o comunidad (`e_<origenId>`). Solo entran deportistas activos que participen en ese chat o comunidad; la pantalla, `AccesoEncuentros` y las reglas repiten la comprobación.
- **Consentimiento:** el interruptor «Compartir mi ubicación» empieza apagado cada vez que se abre la pantalla. Conceder el permiso de Android no lo enciende.
- **Envío:** al moverse 10 m o más (mínimo 3 s entre envíos) y una renovación cada 15 s aunque no haya movimiento. Solo con la pantalla visible: al salir, pasar a segundo plano o perder el permiso, la posición propia se borra.
- **Vigencia:** una posición está «en vivo» durante 60 s; después se muestra atenuada como «desactualizada» y a los 300 s desaparece. Se usa la hora del servidor.
- **Punto de reunión:** se marca manteniendo presionado el mapa (o con «Usar mi ubicación actual») y se confirma con «Nos encontramos aquí». Los demás participantes reciben un aviso.
- **Sesiones:** cada apertura del encuentro crea una sesión nueva, así que al reabrirlo no reaparece ninguna posición anterior.
- **Finalizar:** lo hace quien abrió el encuentro o el administrador de la comunidad.

## 5. Guion de la demostración

La demo se hace con dos emuladores (o un emulador y un teléfono). En el emulador, la posición se mueve desde *Extended controls → Location*.

**Antes de la clase**
1. Publicar `firestore.rules` en la consola de Firebase (Firestore → Reglas).
2. Tener `MAPBOX_ACCESS_TOKEN` en `local.properties`; sin token no hay mapa interactivo ni rutas por calles.
3. Iniciar sesión una vez con `admin@demo.test` para cargar el catálogo inicial (7 negocios con sus servicios).
4. Cuentas de demostración (contraseña `Demo1234`): `juan@demo.test` y `camila@demo.test` (deportistas), `negocio@demo.test` (establecimiento) y `admin@demo.test` (administrador).

**Recorrido sugerido**

| Paso | Dispositivo 1 | Dispositivo 2 | Criterio |
|---|---|---|---|
| 1 | Juan envía un mensaje a Camila. | El mensaje aparece sin reiniciar y llega la notificación. | Multiusuario, notificaciones |
| 2 | Juan invita a Camila a una comunidad (puede buscarla entre sus contactos). | Camila acepta; Juan recibe el aviso y ambos usan el chat de la comunidad. | Multiusuario, notificaciones, hardware |
| 3 | Juan solicita un servicio. | El establecimiento la aprueba; Juan recibe el aviso y paga. | Multiusuario, notificaciones |
| 4 | Juan abre **Encontrarnos** desde el chat y activa el interruptor. | Camila lo activa; cada uno ve moverse el marcador del otro. | Tiempo real |
| 5 | Juan propone un punto de reunión. | Camila recibe el aviso y ve el punto. | Tiempo real, notificaciones |
| 6 | Juan traza la ruta a un establecimiento y se desplaza. | — | Rutas, REST (Mapbox Directions) |
| 7 | Juan toma la foto de llegada y usa la brújula. | El establecimiento ve la foto de llegada. | Hardware |

## 6. Pruebas

- **Pruebas unitarias:** 75 en `app/src/test` (`./gradlew :app:testDebugUnitTest`), entre ellas `LogicaEncuentroTest`, `AccesoEncuentrosTest`, `PosicionCompartidaTest`, `DestinoNotificacionTest`, `LogicaReservasTest` y `CoincidenciaContactosTest`.
- **Pruebas de reglas:** 42 sobre `firestore.rules` en el emulador de Firestore (`cd tools/reglas && npm test`). No tocan el proyecto real.
- **Pruebas con dos dispositivos:** las de multiusuario (A-01 a A-11) y las de encuentros (ENC-01 a ENC-12) están descritas, con su resultado esperado, en los documentos de `docs/`.

## 7. Limitaciones declaradas

1. **Sin servidor propio.** Las reglas validan estados, propietarios y cupos, pero no toda la lógica de negocio (por ejemplo, que un monto sea correcto). Con Cloud Functions (plan Blaze) esa lógica pasaría al servidor.
2. **Pagos simulados.** No se opera con dinero real.
3. **Notificaciones sin FCM.** Llegan mientras la aplicación está abierta o su proceso sigue vivo; con la aplicación cerrada del todo no hay avisos. Los avisos los escribe el cliente.
4. **Fotos en Firestore.** Cada imagen se comprime a menos de 700 KB y se guarda en las colecciones `fotos` y `fotosPrivadas` (no se usa Firebase Storage, que exige plan de pago).
5. **Ubicación compartida solo en primer plano.** Compartir exige tener abierta la pantalla Encontrarnos; al girar la pantalla el interruptor vuelve a apagarse.
6. **Operaciones críticas con conexión.** Aprobar, pagar, cancelar y transferir requieren conexión; los mensajes y demás escrituras se encolan y se envían al reconectar.
7. **Reloj del dispositivo.** Las fechas límite de pago usan el reloj del teléfono; la vigencia de posiciones y la hora de los avisos usan la del servidor.

## 8. Organización del trabajo

| Persona | Responsabilidad en la entrega final | Rama |
|---|---|---|
| A | Firebase y multiusuario: capa `data`, almacenes en Firestore, reglas y sus pruebas, contrato de encuentros | `entrega3/integracion-firebase-localizacion-hardware` |
| B | Hardware y notificaciones | `entrega3/integracion-firebase-localizacion-hardware` |
| C | Localización, mapas y pantalla Encontrarnos | `entrega3/localizacion-encuentros` |
| D | Documentación en la wiki y diagrama de clases | Wiki |

Las ramas se integraron en `develop`.
