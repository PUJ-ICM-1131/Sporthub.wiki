> Documento técnico pendiente de actualización. La propuesta actual se describe en [Alcance y reglas](Alcance-y-reglas).

# Documento de Requisitos (PRD) — SportHub

**Versión:** 0.2
**Fecha:** Agosto 2026

---

## 1. Resumen del producto

SportHub es una aplicación móvil multiusuario que centraliza el descubrimiento, comparación y reserva de actividades deportivas y de bienestar (canchas, gimnasios, academias, clases grupales, etc.), y añade una capa social y de comunidad que las apps existentes en el mercado no cubren.

Como diferenciador estructural, SportHub incorpora un módulo nativo de marcador en vivo para partidos de pádel y tenis, cerrando el ciclo completo: **reservar la cancha → jugar el partido → llevar el marcador → guardar el historial**, todo dentro de la misma app.

---

## 2. Principio de uso de IA en el desarrollo

Este proyecto se desarrolla con apoyo de IA bajo una regla fija para todo el equipo:

- **La IA se usa para implementaciones puntuales**: generar código de una función, un layout, un endpoint o una consulta específica — nunca para decidir la arquitectura completa de un módulo sin supervisión.
- **Toda decisión técnica la toma la persona responsable del módulo**, no la IA. Esto incluye: qué patrón de arquitectura usar, cómo se relacionan las entidades, qué librería se integra, y cómo se resuelve un error.
- Antes de aceptar código generado, quien lo pide debe poder explicarlo — si no puede, no se integra tal cual; se revisa hasta entenderlo.
- Este principio se documenta con más detalle operativo (diario de prompts, checkpoints cruzados, commits explicados) fuera de este documento, pero aplica a los 4 documentos base del proyecto: cualquier decisión reflejada aquí fue tomada por el equipo, con la IA como herramienta de redacción y generación, no como autora de las decisiones.

---

## 3. Problema identificado

- Las reservas deportivas están fragmentadas entre apps, webs, llamadas y WhatsApp.
- Es difícil encontrar disponibilidad y comparar calidad entre establecimientos.
- No existe interacción entre usuarios (no se puede coordinar partidos ni transferir reservas).
- La oferta de deporte y bienestar está separada en apps distintas.
- Los establecimientos carecen de herramientas modernas de gestión y visibilidad.
- **Específico de pádel/tenis:** una vez reservada la cancha, el registro del partido (sets, games, resultado) queda fuera de cualquier plataforma — vive en apps aparte o no se registra en absoluto.

---

## 4. Propuesta de valor

Centralizar en una sola app móvil toda la oferta deportiva y de bienestar de una ciudad, con funciones que construyen comunidad:

- Reserva de actividades deportivas y de bienestar.
- Calificaciones verificadas y fotografías reales.
- Rutas de navegación hacia el establecimiento.
- Historial de reservas.
- Notificaciones automáticas.
- Chat entre usuarios.
- Transferencia de reservas entre usuarios.
- **Marcador en vivo** para partidos de pádel y tenis, con historial de resultados asociado al perfil del usuario.

El objetivo no es solo reservar un espacio, sino acompañar toda la experiencia deportiva, desde la reserva hasta el resultado final del partido.

---

## 5. Alcance

### 5.1 Dentro del alcance — MVP

- Registro/login de usuarios y establecimientos.
- Catálogo de establecimientos con búsqueda y filtros (deporte, ubicación, precio, calificación).
- Ficha de establecimiento: fotos, horarios, disponibilidad, ubicación, reseñas.
- Flujo de reserva end-to-end (selección de horario, confirmación, historial).
- Panel básico de establecimiento (gestión de horarios y disponibilidad).
- Calificaciones y reseñas post-reserva.
- **Módulo de marcador en vivo integrado:** marcador para partidos de pádel/tenis, disponible desde una reserva activa de ese tipo de cancha; historial de partidos jugados en el perfil del usuario.
- Torneos: creación y gestión de torneos/ligas entre usuarios (inscripción, fixture, resultados apoyados en el marcador en vivo).
- Notificaciones: confirmación de reserva, recordatorio previo al partido, transferencias de reserva, resultado de partido/torneo.
- Check-in por geolocalización: validación de cercanía física en dos casos — encuentro coordinado entre dos usuarios y llegada al establecimiento (geofencing) para confirmar la reserva automáticamente.
- Brújula de navegación hacia el establecimiento (giroscopio + magnetómetro), como complemento a la ruta en el mapa.
- Selfie de check-in al llegar a la cancha (cámara), foto de perfil y fotos de establecimiento (galería).
- Invitar desde contactos para completar equipo o transferir una reserva.
- Caché local del marcador en curso (almacenamiento), para no perder el partido si se corta la conexión.

### 5.1.1 Bono — Wearable (Wear OS)
- Extensión del módulo de marcador en vivo a un reloj Wear OS: muestra el marcador del partido y un contador de pasos (acelerómetro/podómetro del wearable) mientras se juega.

### 5.1.2 Bono — Mapas
- Uso de OpenStreetMap en vez de Google Maps para el catálogo y las rutas.

### 5.2 Fase 2 (post-MVP)

- Chat entre usuarios.
- Transferencia de reservas entre usuarios.
- Búsqueda de jugadores / completar equipos.
- Extensión del marcador en vivo a otros deportes de raqueta (squash) si aplica.

### 5.3 Fuera de alcance (explícitamente, por ahora)

- Pagos dentro de la app (se define en fase posterior; el MVP puede operar con reserva + pago en sitio).
- Recomendaciones por IA / personalización avanzada.
- Programas de fidelización.
- Web app (el MVP es solo móvil).

---

## 6. Tipos de usuario y roles

| Rol | Capacidades principales |
|---|---|
| **Usuario deportivo** | Buscar, reservar, calificar, ver historial, usar el marcador en vivo |
| **Establecimiento** | Registrar negocio, gestionar horarios/disponibilidad, publicar fotos, responder reseñas |
| **Administrador** | Validar establecimientos, moderar contenido, supervisar reportes y funcionamiento general |

*Nota: el rol Administrador puede implementarse en su versión mínima (aprobar/rechazar establecimiento) si el tiempo del equipo se ajusta; no es el módulo prioritario del proyecto.*

---

## 7. Funcionalidades por módulo

### 7.1 Descubrimiento y reservas
- Búsqueda por deporte/actividad, ubicación y disponibilidad.
- Comparación entre establecimientos (precio, calificación, distancia).
- Reserva con confirmación inmediata.

### 7.2 Comunidad
- Chat asociado a una reserva o actividad.
- Transferencia de reservas entre usuarios (Fase 2), con aprobación de la plataforma y del establecimiento.

### 7.3 Módulo de marcador en vivo
- Se activa desde una reserva confirmada de pádel/tenis.
- Registro de sets, games y resultado final.
- El resultado queda asociado a la reserva y al historial del usuario.
- Las views del módulo ya están trabajadas siguiendo un sistema de diseño de 5 reglas; el detalle técnico de integración se define en el documento de arquitectura.

### 7.4 Panel de establecimiento
- Gestión de horarios y disponibilidad.
- Publicación de fotos y datos del lugar.
- Respuesta a reseñas.

### 7.5 Administración
- Validación de establecimientos nuevos.
- Moderación de reseñas y reportes.

### 7.6 Hardware y ubicación
- **GPS en tiempo real:** check-in de encuentro entre dos usuarios y geofencing de llegada al establecimiento.
- **Sensores (giroscopio + magnetómetro):** brújula de dirección hacia el establecimiento.
- **Cámara:** selfie de check-in.
- **Galería:** foto de perfil y fotos de establecimiento.
- **Contactos:** invitar para completar equipo o coordinar partido.
- **Almacenamiento local:** caché del marcador en curso.
- **Notificaciones:** confirmación de reserva, recordatorio, resultado de partido/torneo.
- **Wearable (bono):** marcador y podómetro en Wear OS durante el partido.

---

## 8. Cronograma y entregas intermedias (13 semanas)

| Semanas | Entrega | Contenido |
|---|---|---|
| 1–2 | Preparación | Documentos base (PRD, arquitectura, modelo de datos, API), setup de repositorio, entorno y CI, autenticación funcionando. |
| 3–5 | Entrega 1 | Catálogo de establecimientos, servicios, horarios y flujo de reserva end-to-end. Panel básico de establecimiento. |
| 6–8 | Entrega 2 | Módulo de marcador en vivo completo (sets, games, resultado) y torneos con inscripción básica. Calificaciones post-reserva. |
| 9–11 | Entrega 3 | Hardware: GPS/geofencing, check-in de encuentro, brújula (giroscopio+magnetómetro), cámara, galería, contactos, notificaciones. |
| 12–13 | Entrega final | Bonos (Wear OS, mapas OSM), pruebas unitarias, pulido general, preparación de sustentación (diario de prompts, checkpoints de entendimiento cruzado). |

Cada entrega intermedia debe llegar con lo construido hasta ese punto en estado demostrable, no solo código — esto facilita las preguntas técnicas en vivo mencionadas en la metodología del curso.

---

## 9. Criterios de evaluación del proyecto

Al ser un proyecto académico, se prioriza esto sobre métricas de producto real:

- Cobertura completa de los requisitos mínimos del curso (multiusuario, hardware, GPS+mapas, notificaciones, backend).
- Bonos logrados (Wear OS, mapas OSM).
- Calidad de arquitectura y separación de capas.
- Capacidad del equipo de explicar y defender cualquier parte del código en preguntas en vivo.
- Cumplimiento del cronograma de entregas intermedias.

---

## 10. Riesgos y supuestos

- **Riesgo:** onboarding de establecimientos (oferta) puede ser más lento que la demanda de usuarios — riesgo típico de marketplace de dos lados. Para el proyecto académico se mitiga con un set de establecimientos de prueba (seed data) para demos y sustentación, en vez de depender de datos reales.
- **Riesgo:** el alcance del MVP es amplio; si alguna entrega intermedia se atrasa, el cronograma de la sección 8 sirve como referencia para priorizar (hardware y bonos son lo último en sacrificarse).
- **Supuesto:** el MVP no maneja pagos in-app.

---

## 11. Referencias — competencia directa

- easycancha, HayCancha, RevanchApp — reserva de escenarios deportivos, sin capa social ni marcador integrado.
- ClassPass, Mindbody — clases de bienestar, sin deportes de cancha ni comunidad.

**Diferenciador de SportHub:** integración de deporte + bienestar + comunidad + marcador en vivo en una sola app, cerrando el ciclo completo de la experiencia deportiva.
