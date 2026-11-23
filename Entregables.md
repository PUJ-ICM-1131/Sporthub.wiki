# Componentes del proyecto

SportHub reúne documentación funcional y técnica, un prototipo navegable y una aplicación Android.

| Componente | Descripción |
|---|---|
| Propuesta del producto | Problema, objetivos, público, roles y propuesta de valor en [Presentación](Presentación) y [Lean Canvas](Lean-Canvas). |
| Reglas y requisitos | Funcionamiento del producto en [Alcance y reglas](Alcance-y-reglas) y [PRD](PRD). |
| Historias de usuario | [57 historias](Historias-de-usuario) con 227 criterios de aceptación que especifican los recorridos y resultados esperados. |
| Modelo de clases | [Diagrama y documentación](Diagrama-de-clases), con imagen PNG y explicación del modelo de dominio. |
| Prototipo de interfaz | Prototipo navegable desarrollado para representar las pantallas y los flujos de interacción. |
| Aplicación Android | Aplicación con interfaces y navegación para los roles de deportista, establecimiento y administrador, con autenticación y datos compartidos en Firebase, chats y comunidades en tiempo real, posición compartida (Encontrarnos), mapa y ruta, brújula, fotografías, contactos y notificaciones entre usuarios. Ver [Entrega final](Entrega-final). |

## Funcionamiento simulado

La autenticación usa Firebase Authentication y todos los datos del dominio viven en Cloud Firestore. Los pagos y reembolsos son ficticios; los estados y condiciones se describen en las historias de usuario. Estas simulaciones permiten recorrer la aplicación sin operar con dinero real.

## Organización

La wiki mantiene la especificación del producto. El [repositorio principal](https://github.com/PUJ-ICM-1131/Sporthub) concentra el trabajo de desarrollo y los issues permiten gestionar su seguimiento. El prototipo se descarga desde [Diseño de interfaz](Diseno-de-UI).
