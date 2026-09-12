> Documento técnico pendiente de actualización. La propuesta actual se describe en [Alcance y reglas](Alcance-y-reglas).

# Modelo de Datos — SportHub

**Versión:** 0.1 (borrador)
**Fecha:** Agosto 2026

---

## 1. Objetivo del documento

Definir las entidades principales del sistema, sus atributos, relaciones y restricciones, como base para la implementación de la base de datos (PostgreSQL / Supabase) y el backend (Spring Boot).

---

## 2. Entidades principales

### 2.1 usuario
| Campo | Tipo | Notas |
|---|---|---|
| id | UUID (PK) | |
| nombre | text | |
| email | text | único |
| password_hash | text | manejado por Supabase Auth |
| rol | enum | usuario, establecimiento, admin |
| fecha_registro | timestamp | |

### 2.2 establecimiento
| Campo | Tipo | Notas |
|---|---|---|
| id | UUID (PK) | |
| usuario_id | UUID (FK → usuario) | cuenta que administra el establecimiento |
| nombre | text | |
| descripcion | text | |
| direccion | text | |
| latitud / longitud | numeric | para mapa/rutas |
| categoria | enum | deporte, bienestar |
| estado_validacion | enum | pendiente, aprobado, rechazado |

### 2.3 servicio
| Campo | Tipo | Notas |
|---|---|---|
| id | UUID (PK) | |
| establecimiento_id | UUID (FK → establecimiento) | |
| tipo | enum | fútbol, pádel, tenis, yoga, gimnasio, etc. |
| nombre | text | |
| precio | numeric | |
| duracion_minutos | int | |

### 2.4 horario_disponible
| Campo | Tipo | Notas |
|---|---|---|
| id | UUID (PK) | |
| servicio_id | UUID (FK → servicio) | |
| fecha | date | |
| hora_inicio / hora_fin | time | |
| estado | enum | disponible, reservado, bloqueado |

### 2.5 reserva
| Campo | Tipo | Notas |
|---|---|---|
| id | UUID (PK) | |
| usuario_id | UUID (FK → usuario) | |
| horario_id | UUID (FK → horario_disponible) | |
| estado | enum | confirmada, cancelada, completada |
| fecha_creacion | timestamp | |

### 2.6 calificacion
| Campo | Tipo | Notas |
|---|---|---|
| id | UUID (PK) | |
| reserva_id | UUID (FK → reserva) | solo se puede calificar tras una reserva completada |
| usuario_id | UUID (FK → usuario) | |
| establecimiento_id | UUID (FK → establecimiento) | |
| puntuacion | int | 1–5 |
| comentario | text | |
| fecha | timestamp | |

### 2.7 partido (módulo de marcador en vivo)
| Campo | Tipo | Notas |
|---|---|---|
| id | UUID (PK) | |
| reserva_id | UUID (FK → reserva) | partido asociado a una reserva de pádel/tenis |
| jugador_a_id | UUID (FK → usuario) | |
| jugador_b_id | UUID (FK → usuario) | |
| estado | enum | en curso, finalizado |
| fecha | timestamp | |

### 2.8 set_partido
| Campo | Tipo | Notas |
|---|---|---|
| id | UUID (PK) | |
| partido_id | UUID (FK → partido) | |
| numero_set | int | |
| games_jugador_a | int | |
| games_jugador_b | int | |

### 2.9 resultado_partido
| Campo | Tipo | Notas |
|---|---|---|
| id | UUID (PK) | |
| partido_id | UUID (FK → partido, único) | |
| ganador_id | UUID (FK → usuario) | |
| resumen | text | ej. "6-4, 3-6, 7-5" |

### 2.10 torneo
| Campo | Tipo | Notas |
|---|---|---|
| id | UUID (PK) | |
| establecimiento_id | UUID (FK → establecimiento) | |
| nombre | text | |
| fecha_inicio / fecha_fin | date | |
| estado | enum | planeado, en curso, finalizado |

### 2.11 participante_torneo
| Campo | Tipo | Notas |
|---|---|---|
| id | UUID (PK) | |
| torneo_id | UUID (FK → torneo) | |
| usuario_id | UUID (FK → usuario) | |
| fecha_inscripcion | timestamp | |

### 2.12 partido_torneo
| Campo | Tipo | Notas |
|---|---|---|
| id | UUID (PK) | |
| torneo_id | UUID (FK → torneo) | |
| partido_id | UUID (FK → partido) | vincula el registro básico de torneo con el marcador |

### 2.13 notificacion
| Campo | Tipo | Notas |
|---|---|---|
| id | UUID (PK) | |
| usuario_id | UUID (FK → usuario) | destinatario |
| tipo | enum | confirmacion_reserva, recordatorio, transferencia, resultado_partido, resultado_torneo |
| titulo | text | |
| mensaje | text | |
| leida | boolean | default false |
| fecha_creacion | timestamp | |

---

## 3. Relaciones clave

- Un **usuario** puede tener muchas **reservas**.
- Una **reserva** pertenece a un **horario_disponible**, que pertenece a un **servicio**, que pertenece a un **establecimiento**.
- Una **reserva** de pádel/tenis puede generar un **partido**, que tiene varios **set_partido** y un único **resultado_partido**.
- Un **torneo** tiene varios **participante_torneo**, cada uno vinculado a un **usuario** inscrito.
- Un **torneo** agrupa varios **partido_torneo**, cada uno vinculado a un **partido** ya existente.
- Una **calificacion** siempre depende de una **reserva** completada (no se puede calificar sin haber reservado).
- Una **notificacion** siempre pertenece a un **usuario**; se genera a partir de eventos de reserva, partido o torneo, sin relación de llave foránea directa a esas entidades (se referencia en `mensaje`/`tipo`).

---

## 4. Notas de implementación

- Los `enum` pueden implementarse como tipos nativos de PostgreSQL o como tablas de referencia, según preferencia del equipo.
- El módulo de marcador en vivo (partido, set_partido, resultado_partido) se sincroniza desde la app móvil hacia el backend al finalizar cada partido; durante el partido puede mantenerse estado local temporal.
- Las entidades de Fase 2 (chat, transferencia de reservas) no se modelan aún en este documento — se agregarán cuando esas funcionalidades entren a alcance.
