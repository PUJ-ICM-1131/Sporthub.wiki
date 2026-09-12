> Documento técnico pendiente de actualización. La propuesta actual se describe en [Alcance y reglas](Alcance-y-reglas).

# Documento de Arquitectura Técnica — SportHub

**Versión:** 0.1 (borrador)
**Fecha:** Agosto 2026

---

## 1. Objetivo del documento

Definir el stack tecnológico, los componentes principales del sistema, cómo se comunican entre sí, las decisiones clave con sus trade-offs, y en particular, cómo se integra el módulo de marcador en vivo dentro de la arquitectura general de SportHub.

---

## 2. Visión general de componentes

```
[App móvil]  <-->  [API Backend]  <-->  [Base de datos]
     |                    |
     |                    +--> [Almacenamiento de imágenes]
     |
     +--> [Módulo de marcador en vivo]
```

- **App móvil:** cliente único para usuarios deportivos y establecimientos (posible diferenciación por rol dentro de la misma app o apps separadas — a decidir con el equipo).
- **API Backend:** expone los endpoints de reservas, catálogo, usuarios, calificaciones y torneos.
- **Base de datos:** almacena usuarios, establecimientos, reservas, calificaciones, partidos y torneos.
- **Módulo de marcador en vivo:** lógica de puntuación de partidos, integrado nativamente en Kotlin/Android con XML Views.

---

## 3. Módulo de marcador en vivo

Este módulo (pádel/tenis) ya tiene las views trabajadas siguiendo un sistema de diseño de 5 reglas, listas para integrarse dentro de SportHub.

La lógica de negocio (reglas de sets, games, tie-break, manejo de estado del marcador) se implementa dentro de SportHub con el equipo teniendo claridad completa de cómo funciona, para que cualquiera de los 4 integrantes pueda explicarla en sustentación.

**Stack:** el módulo se integra de forma nativa en Kotlin/Android dentro de la misma app de SportHub — no es una app independiente ni un servicio externo.

**Persistencia:** los resultados de partidos se persisten en la base de datos central (compartida con reservas y usuarios), para que el historial quede disponible en el perfil del usuario.

---

## 4. Stack propuesto (a validar)

| Capa | Tecnología propuesta | Nota |
|---|---|---|
| App móvil | Kotlin + XML Views (Android nativo) | Consistente con las views ya trabajadas para el módulo de marcador |
| Arquitectura de app | MVVM | ViewModel + StateFlow/LiveData |
| Backend | Spring Boot (Kotlin) | Mismo lenguaje que la app móvil |
| Base de datos | PostgreSQL (Supabase) | |
| Almacenamiento de imágenes | Supabase Storage o Cloudflare | Fotos de establecimientos |
| Autenticación | Supabase Auth | Roles: usuario, establecimiento, admin |

---

## 5. Comunicación entre componentes

- La app móvil consume la API vía REST (JSON).
- El módulo de marcador en vivo se comunica directamente con la capa de datos local/remota sin pasar por una API externa adicional — reduce complejidad.
- Los resultados de partidos se sincronizan con el backend para quedar asociados al historial de la reserva y al perfil del usuario.

---

## 6. Hardware, ubicación y wearable

| Funcionalidad | Componente Android | Nota técnica |
|---|---|---|
| GPS en tiempo real | FusedLocationProviderClient (Google Play Services) | Usado para check-in de encuentro entre usuarios y geofencing de llegada al establecimiento |
| Geofencing | Geofencing API | Radio configurable alrededor de cada establecimiento |
| Brújula de dirección | Sensor.TYPE_GYROSCOPE + Sensor.TYPE_MAGNETIC_FIELD | Combinados para calcular orientación hacia el establecimiento |
| Cámara | CameraX | Selfie de check-in |
| Galería | Photo Picker / MediaStore | Foto de perfil y fotos de establecimiento |
| Contactos | ContactsContract | Invitar contacto para completar equipo |
| Almacenamiento local | Room o DataStore | Caché del marcador en curso mientras no hay conexión |
| Notificaciones | Firebase Cloud Messaging | Confirmación, recordatorio, resultado |
| Mapas (bono) | OpenStreetMap (osmdroid) | En vez de Google Maps SDK |
| Wearable (bono) | Wear OS + Health Services (podómetro) | Marcador y contador de pasos durante el partido |

---

## 7. Consideraciones de calidad para evaluación académica

- Separación clara de capas (UI / lógica de negocio / datos) para que cada integrante pueda defender su parte.
- Pruebas unitarias sobre la lógica de negocio del marcador (reglas de sets, games, tie-break) y sobre los endpoints críticos del backend.
- Documentación de decisiones de arquitectura dentro del repositorio (ADRs cortos), no solo en este documento externo.

