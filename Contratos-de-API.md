> Documento técnico pendiente de actualización. La propuesta actual se describe en [Alcance y reglas](Alcance-y-reglas).

# Diseño de API / Contratos — SportHub

**Versión:** 0.1 (borrador)
**Fecha:** Agosto 2026

---

## 1. Objetivo del documento

Definir los endpoints principales de la API REST, sus formatos de request/response, autenticación y códigos de error, para que el desarrollo de frontend (app móvil) y backend (Spring Boot) puedan avanzar en paralelo contra un contrato fijo.

---

## 2. Convenciones generales

- Base URL: `https://api.sporthub.app/v1`
- Formato: JSON en request y response.
- Autenticación: `Authorization: Bearer <token>` (Supabase Auth).
- Fechas en formato ISO 8601 (`2026-08-15T19:00:00Z`).
- Paginación en listados: `?page=1&size=20`, respuesta con `{ data: [...], page, size, total }`.

### Códigos de error estándar
| Código | Significado |
|---|---|
| 400 | Solicitud inválida (datos faltantes o mal formados) |
| 401 | No autenticado |
| 403 | Sin permisos para la acción |
| 404 | Recurso no encontrado |
| 409 | Conflicto (ej. horario ya reservado) |
| 500 | Error interno |

---

## 3. Autenticación

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/auth/registro` | Crea usuario o establecimiento |
| POST | `/auth/login` | Retorna token |
| POST | `/auth/logout` | Invalida sesión |

**POST `/auth/registro`**
```json
// Request
{ "nombre": "Diego", "email": "diego@mail.com", "password": "***", "rol": "usuario" }

// Response 201
{ "id": "uuid", "nombre": "Diego", "email": "diego@mail.com", "rol": "usuario" }
```

---

## 4. Establecimientos y servicios

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/establecimientos` | Lista con filtros (`?deporte=padel&ciudad=Bogota`) |
| GET | `/establecimientos/{id}` | Detalle |
| POST | `/establecimientos` | Crear (rol establecimiento) |
| PUT | `/establecimientos/{id}` | Editar |
| GET | `/establecimientos/{id}/servicios` | Servicios ofrecidos |
| POST | `/establecimientos/{id}/servicios` | Crear servicio |
| GET | `/servicios/{id}/horarios` | Horarios disponibles (`?fecha=2026-08-15`) |

**GET `/establecimientos/{id}` — Response 200**
```json
{
  "id": "uuid",
  "nombre": "Club Pádel Norte",
  "categoria": "deporte",
  "direccion": "Calle 100 #15-20",
  "latitud": 4.711,
  "longitud": -74.072,
  "calificacionPromedio": 4.6,
  "servicios": [ { "id": "uuid", "tipo": "padel", "precio": 45000 } ]
}
```

---

## 5. Reservas

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/reservas` | Crear reserva sobre un horario disponible |
| GET | `/reservas/mias` | Historial del usuario autenticado |
| PUT | `/reservas/{id}/cancelar` | Cancelar reserva |
| POST | `/reservas/{id}/checkin` | Confirmar llegada (geofencing) |

**POST `/reservas`**
```json
// Request
{ "horarioId": "uuid" }

// Response 201
{ "id": "uuid", "estado": "confirmada", "horario": { "fecha": "2026-08-15", "horaInicio": "19:00" } }

// Response 409 (horario ya tomado)
{ "error": "HORARIO_NO_DISPONIBLE" }
```

**POST `/reservas/{id}/checkin`**
```json
// Request
{ "latitud": 4.711, "longitud": -74.072 }

// Response 200
{ "confirmado": true, "distanciaMetros": 12 }

// Response 400 (fuera de rango)
{ "error": "FUERA_DE_RANGO", "distanciaMetros": 350 }
```

**POST `/encuentros/{id}/checkin`** — valida cercanía física entre dos usuarios (ej. antes de confirmar una transferencia de reserva).
```json
// Request
{ "latitud": 4.711, "longitud": -74.072 }

// Response 200
{ "confirmado": true, "distanciaMetros": 8, "otroUsuarioConfirmado": true }

// Response 202 (esperando al otro usuario)
{ "confirmado": true, "distanciaMetros": 8, "otroUsuarioConfirmado": false }
```

---

## 6. Calificaciones

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/reservas/{id}/calificacion` | Calificar tras reserva completada |
| GET | `/establecimientos/{id}/calificaciones` | Listado de reseñas |

---

## 6.1 Fotos e imágenes

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/usuarios/{id}/foto-perfil` | Subir foto de perfil (multipart/form-data) |
| POST | `/establecimientos/{id}/fotos` | Subir foto(s) de establecimiento |
| POST | `/reservas/{id}/checkin-selfie` | Adjuntar selfie de check-in |

**POST `/establecimientos/{id}/fotos` — Response 201**
```json
{ "id": "uuid", "url": "https://storage.sporthub.app/establecimientos/uuid.jpg" }
```

---

## 7. Módulo de marcador en vivo

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/partidos` | Iniciar partido asociado a una reserva |
| GET | `/partidos/{id}` | Estado actual del partido |
| POST | `/partidos/{id}/sets` | Registrar resultado de un set |
| POST | `/partidos/{id}/finalizar` | Cerrar partido y guardar resultado |
| GET | `/usuarios/{id}/partidos` | Historial de partidos del usuario |

**POST `/partidos/{id}/finalizar`**
```json
// Request
{ "ganadorId": "uuid", "sets": [ { "gamesA": 6, "gamesB": 4 }, { "gamesA": 3, "gamesB": 6 }, { "gamesA": 7, "gamesB": 5 } ] }

// Response 200
{ "id": "uuid", "estado": "finalizado", "resumen": "6-4, 3-6, 7-5" }
```

---

## 8. Torneos

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/torneos` | Crear torneo (establecimiento) |
| POST | `/torneos/{id}/inscripcion` | Inscribir usuario |
| GET | `/torneos/{id}/partidos` | Partidos del torneo |

---

## 9. Notificaciones

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/notificaciones` | Notificaciones del usuario autenticado |
| PUT | `/notificaciones/{id}/leida` | Marcar como leída |

Las notificaciones push (confirmación de reserva, recordatorio, resultado) se disparan desde el backend vía Firebase Cloud Messaging cuando ocurre el evento correspondiente (nueva reserva, 1h antes del horario, partido finalizado).

---

## 10. Administración

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/admin/establecimientos/pendientes` | Establecimientos por validar |
| PUT | `/admin/establecimientos/{id}/validar` | Aprobar o rechazar |
| GET | `/admin/reportes` | Reportes de contenido |
