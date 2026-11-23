# Presentación del proyecto

**SportHub · Descubre, reserva y conecta**

## ¿Qué es SportHub?

SportHub es una aplicación móvil que reúne el descubrimiento y la reserva de actividades deportivas y de bienestar con herramientas de comunicación entre personas y establecimientos. Permitirá consultar servicios, disponibilidad y condiciones, solicitar reservas y organizar actividades mediante conversaciones y comunidades privadas.

La propuesta inicia en Bogotá para personas de 18 años en adelante. Su diseño contempla organizar la oferta por ubicación para permitir su extensión a otras ciudades y pueblos.

## Problema que buscamos resolver

Organizar una actividad puede exigir consultar distintos sitios, contactar establecimientos por separado y coordinar a los participantes por otros canales. Esto dificulta comparar horarios y condiciones, conocer la disponibilidad y mantener organizada la información de la reserva.

Cuando una persona no puede asistir, también necesita una forma clara de cancelar o transferir su reserva bajo las condiciones del establecimiento. SportHub busca reunir esas interacciones en una experiencia común.

Estas necesidades constituyen la hipótesis de problema del proyecto; no se presentan como resultados de un estudio de mercado.

## Objetivo general

Diseñar y desarrollar una aplicación Android multiusuario que facilite el descubrimiento y la gestión de reservas deportivas y de bienestar, integrando comunicación, comunidades privadas y transferencia de reservas, con interfaces diferenciadas por rol.

## Objetivos específicos

- Centralizar la consulta de actividades, establecimientos, precios, ubicación y disponibilidad.
- Permitir reservar espacios completos o cupos en clases, evitando cruces de horarios y respetando la capacidad disponible.
- Gestionar solicitudes con confirmación del establecimiento y pago posterior simulado.
- Facilitar cancelaciones, transferencias y reembolsos según condiciones visibles antes de reservar.
- Ofrecer chat entre deportistas, comunidades privadas y un canal de ayuda con establecimientos.
- Incorporar mapas, ubicación y funciones del teléfono, gestionando los permisos correspondientes.
- Proporcionar herramientas diferenciadas para deportistas, establecimientos y administradores.

## Propuesta de valor

**Encontrar una actividad, coordinar con otras personas y gestionar su reserva desde una sola aplicación.**

| Pilar | Valor para el usuario |
|---|---|
| Descubrimiento | Consultar actividades deportivas y de bienestar con sus condiciones y disponibilidad |
| Reservas | Solicitar, pagar de forma simulada y consultar reservas en un mismo flujo |
| Comunidad | Conversar y organizarse en grupos privados administrados por sus creadores |
| Transferencias | Publicar una reserva para que otra persona la tome con aprobación del establecimiento |

La combinación de estas funciones es el diferenciador propuesto. No se afirma exclusividad frente a otras plataformas sin una comparación verificada.

## Público y oferta

**Demanda:** adultos de 18 años en adelante interesados en practicar deporte o actividades de bienestar, de forma individual o en grupo.

**Oferta:** establecimientos que administran espacios deportivos o actividades con cupos. El administrador de SportHub es un rol operativo de la plataforma.

| Deportes | Bienestar |
|---|---|
| Fútbol | Gimnasios |
| Pádel | CrossFit |
| Tenis | Yoga |
| Baloncesto | Pilates |
| Natación | Boxeo |
| Squash | Entrenamiento funcional |

Se mantienen las doce categorías. Los servicios concretos determinarán si se reserva el espacio completo o un cupo.

## Roles

| Rol | Responsabilidad |
|---|---|
| Deportista | Descubrir, reservar, conversar, crear comunidades, transferir y calificar |
| Establecimiento | Gestionar oferta, condiciones, disponibilidad, solicitudes y atención al usuario |
| Administrador | Validar establecimientos y atender moderación y reportes |

Cada cuenta tiene un único rol y una interfaz correspondiente. Un deportista necesita una cuenta independiente de establecimiento para gestionar un negocio. El rol administrador no se ofrece como registro público.

## Equipo Sportec

| Integrante | Participación |
|---|---|
| Diego Fernando Zabala | Desarrollador |
| Juan Carlos Santamaria | Desarrollador |
| Diego Alejandro Negro | Desarrollador |
| Juan Sebastian Velasquez | Desarrollador |

Los cuatro integrantes participan como desarrolladores. La distribución de tareas de la entrega final está en [Entrega final](Entrega-final).

## Enfoque de desarrollo

La aplicación utiliza **Kotlin con Jetpack Compose y Material 3 en Android**, con separación entre interfaz, lógica y datos. La autenticación usa Firebase Authentication y todos los datos (catálogo, reservas, chats, comunidades, avisos y encuentros) se guardan en Cloud Firestore y se sincronizan en tiempo real entre usuarios. Los mapas y rutas usan Mapbox. Los pagos y reembolsos son simulados. El prototipo web conserva datos de demostración.

El marcador deportivo y los torneos quedan como ampliaciones futuras. Se procurará separar las responsabilidades de cuentas, actividades y reservas para facilitar su incorporación, sin incluir sus pantallas en el alcance actual.

**Continúa en:** [Alcance y reglas](Alcance-y-reglas) · [Lean Canvas](Lean-Canvas) · [Componentes del proyecto](Entregables)
