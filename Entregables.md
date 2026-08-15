# Entregables

En esta sección se presenta el material correspondiente a la propuesta inicial del proyecto **SportHub**, desarrollado por el equipo **Sportec**.

---

## 1. Propuesta del proyecto — Lean Canvas

SportHub es una aplicación móvil que busca centralizar el descubrimiento, comparación y reserva de actividades deportivas y de bienestar, como canchas, gimnasios, academias y clases grupales.

La propuesta también incorpora una capa social y comunitaria, junto con un **marcador en vivo para partidos de pádel y tenis**, permitiendo integrar en una misma aplicación la experiencia de reservar, jugar, registrar resultados y conservar un historial deportivo.

### Lean Canvas

| Elemento | Descripción |
|---|---|
| **Problema** | Las reservas deportivas se encuentran fragmentadas entre aplicaciones, páginas web, llamadas y WhatsApp. También existe dificultad para encontrar disponibilidad y comparar establecimientos. |
| **Segmentos de clientes** | Usuarios que practican actividades deportivas o de bienestar y establecimientos que ofrecen estos servicios. |
| **Propuesta de valor única** | Centralizar en una sola aplicación la oferta deportiva y de bienestar, las reservas y la experiencia posterior al partido mediante funcionalidades de comunidad y marcador en vivo. |
| **Solución** | Catálogo de establecimientos, búsqueda y filtros, reservas, calificaciones, historial, notificaciones, torneos y marcador en vivo para pádel y tenis. |
| **Canales** | Aplicación móvil y presencia digital del proyecto. |
| **Fuentes de ingresos** | El MVP no contempla pagos dentro de la aplicación. Este aspecto se plantea para una fase posterior. |
| **Estructura de costos** | Desarrollo y mantenimiento de la aplicación, infraestructura backend, base de datos, almacenamiento y servicios tecnológicos. |
| **Métricas clave** | Número de usuarios, establecimientos registrados, reservas realizadas, actividades reservadas y partidos registrados. |
| **Ventaja diferencial** | Integración de deporte, bienestar, comunidad y marcador en vivo dentro de una misma aplicación. |

---

## 2. Diagrama de casos de uso inicial

El sistema SportHub contempla tres actores principales:

- **Usuario deportivo**
- **Establecimiento**
- **Administrador**

### Casos de uso principales

#### Usuario deportivo

- Registrarse / iniciar sesión.
- Buscar y reservar actividades.
- Administrar sus reservas.
- Transferir una reserva.
- Chatear con otros usuarios.
- Calificar establecimientos.
- Recibir notificaciones.

#### Establecimiento

- Gestionar reservas y horarios.
- Publicar servicios y fotografías.

#### Administrador

- Validar establecimientos.
- Controlar reportes.
- Supervisar la plataforma.

### Diagrama

**Diagrama de casos de uso inicial**

<img width="1326" height="1600" alt="DIagrama de casos de uso" src="https://github.com/user-attachments/assets/96f4f81d-428c-40f5-b9a2-5470e99b5900" />

---

## 3. Diagrama de clases inicial

El diagrama de clases inicial representa las principales entidades y relaciones del sistema SportHub.

Entre las principales clases se encuentran:

- `Usuario`
- `UsuarioDeportivo`
- `UsuarioEstablecimiento`
- `Administrador`
- `Sede`
- `ActividadReservable`
- `EspacioDeportivo`
- `ClaseBienestar`
- `HorarioDisponible`
- `Reserva`
- `TransferenciaReserva`
- `Pago`
- `Calificacion`
- `Conversacion`
- `Mensaje`
- `Notificacion`
- `Reporte`
- `Categoria`

También se representan las relaciones de herencia entre los diferentes tipos de usuario y las relaciones entre reservas, establecimientos, actividades y espacios deportivos.

### Diagrama

**Diagrama de clases inicial**

<img width="1600" height="696" alt="Diagrama de clases" src="https://github.com/user-attachments/assets/c3e186c2-9385-4469-b1ed-7f200f815d99" />

---

## 4. Presentación de la propuesta

La presentación de la propuesta de **SportHub** se encuentra disponible en Canva:

### [Ver presentación de SportHub](https://canva.link/pg5b4jw5ayow7fg)

---

## 5. Documentación del proyecto

La propuesta inicial de SportHub se complementa con documentación relacionada con los requisitos, arquitectura, modelo de datos y contratos de la API.

### Documentos de apoyo

- **PRD:** requisitos y alcance del producto.
- **Arquitectura:** estructura técnica y componentes del sistema.
- **Modelo de datos:** entidades, atributos y relaciones.
- **Contratos de API:** endpoints y estructuras de comunicación del backend.

---

## 6. Tecnologías propuestas

| Componente | Tecnología |
|---|---|
| **Aplicación móvil** | Kotlin + Android nativo |
| **Interfaz** | XML Views |
| **Arquitectura** | MVVM |
| **Backend** | Spring Boot + Kotlin |
| **Base de datos** | PostgreSQL / Supabase |
| **Autenticación** | Supabase Auth |
| **Almacenamiento** | Supabase Storage / Cloudflare |
| **Notificaciones** | Firebase Cloud Messaging |
| **Geolocalización** | FusedLocationProviderClient + Geofencing API |

---

## 7. Estado de los entregables

| Entregable | Estado |
|---|---|
| Lean Canvas | ✅ Completado |
| Diagrama de casos de uso inicial | ✅ Completado |
| Diagrama de clases inicial | ✅ Completado |
| Presentación de la propuesta | ✅ Disponible en Canva |

---

**Equipo Sportec — Proyecto SportHub**