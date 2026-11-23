# SportHub
### Descubre, reserva y conecta

**Deporte, bienestar y comunidad en una misma aplicación.**

SportHub es un proyecto académico de aplicación Android del equipo **Sportec**, orientado a personas de 18 años en adelante. Su punto de partida es Bogotá, con una visión de expansión a otras ciudades y pueblos.

## Documentación del proyecto

| Sección | Contenido |
|---|---|
| [Presentación](Presentación) | Problema, objetivos, propuesta de valor y equipo |
| [Alcance y reglas](Alcance-y-reglas) | Funcionalidades, roles y funcionamiento acordado |
| [Historias de usuario](Historias-de-usuario) | 57 historias con flujos, reglas y criterios de aceptación |
| [Diagrama de clases](Diagrama-de-clases) | Clases, relaciones y multiplicidades del modelo |
| [Diseño de interfaz](Diseno-de-UI) | Vistas por rol, interacción y descarga del prototipo |
| [Lean Canvas](Lean-Canvas) | Síntesis de la propuesta de producto |
| [Entrega final](Entrega-final) | Implementación multiusuario, tiempo real, notificaciones, guion de la demo y limitaciones |
| [Componentes del proyecto](Entregables) | Documentación, prototipo y aplicación Android |

## Aplicación e interfaces

SportHub cuenta con un prototipo navegable y una aplicación Android desarrollada con interfaces y navegación por rol. La autenticación usa Firebase y todos los datos (catálogo, reservas, chats, comunidades, avisos y encuentros) viven en Cloud Firestore y se sincronizan en tiempo real entre usuarios. Los pagos y reembolsos son simulados.

Esta wiki describe el producto, sus reglas de negocio, historias de usuario y modelo de clases. Consulta los [componentes del proyecto](Entregables).

---
**Sportec · Proyecto SportHub · Introducción a la Computación Móvil**

## Documentación técnica

[Requisitos de producto](PRD) · [Arquitectura móvil](Arquitectura) · [Modelo conceptual de datos](Modelo-de-datos)

## Código y uso

El [README del repositorio](https://github.com/PUJ-ICM-1131/Sporthub#readme) presenta la aplicación y enlaza su documentación. En [Diseño de interfaz](Diseno-de-UI) se encuentra la descarga del prototipo en ZIP y las instrucciones para abrirlo.

## Roles

- **Deportista:** descubre actividades, gestiona reservas y participa en comunidades.
- **Establecimiento:** administra servicios, horarios, condiciones y solicitudes.
- **Administrador:** valida negocios y atiende reportes.

Las cuentas mantienen un rol fijo. La especificación se organiza en 57 historias y 227 criterios de aceptación. Marcadores deportivos y torneos se consideran ampliaciones futuras.
