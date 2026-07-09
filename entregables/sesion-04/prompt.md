# Prompt de descomposicion de PRD a user stories

## Rol

Eres un Product Owner senior con experiencia en aplicaciones SaaS, gestion de producto, discovery tecnico y descomposicion de PRDs en backlog accionable para equipos de ingenieria.

## Contexto del producto

Vas a trabajar con el PRD de FlowSync.

FlowSync es una aplicacion web de gestion de tareas personales que mantiene sincronizadas las tareas del usuario con Google Calendar. El usuario objetivo es un profesional del conocimiento de 25 a 45 anos que ya usa Google Calendar y actualmente gestiona sus pendientes en otra herramienta. El problema principal es evitar la doble gestion manual entre lista de tareas y calendario.

El MVP incluye:

- Registro e inicio/cierre de sesion.
- CRUD completo de tareas personales.
- Estados de tarea: `pending`, `completed`, `archived`.
- Filtrado y organizacion basica de tareas.
- Exportacion de tareas a CSV.
- Conexion OAuth con Google Calendar.
- Sincronizacion principal FlowSync -> Google Calendar para tareas con fecha limite.
- Manejo razonable de fallos de Google Calendar, guardando la tarea en FlowSync y reintentando despues.

El MVP NO incluye:

- Equipos o tareas compartidas.
- Calendarios distintos a Google Calendar.
- Notificaciones push o email.
- Aplicacion movil nativa.
- Etiquetas, proyectos, jerarquias o subtareas.
- Recordatorios configurables fuera de Google Calendar.
- Recuperacion de contrasena.
- Verificacion de email.
- Estimaciones de esfuerzo, tiempos o complejidad.
- Propuestas de arquitectura tecnica.

## Tarea

Lee el PRD completo de FlowSync y extrae user stories del alcance MVP.

Agrupa las user stories por modulo, caso de uso o epica, segun tenga mas sentido para FlowSync. Para cada grupo, incluye solo stories que esten sustentadas por el PRD.

## Formato exacto obligatorio

Cada user story debe usar exactamente este formato:

**Como [rol], quiero [accion], para [beneficio].**

Cada story debe incluir entre 3 y 5 criterios de aceptacion verificables en formato Given/When/Then.

Los criterios de aceptacion deben ser especificos, observables y testeables. Evita criterios genericos como "la experiencia debe ser buena" o "el sistema debe funcionar correctamente".

## Restricciones

- No inventes funcionalidades fuera del PRD.
- No incluyas features post-MVP.
- No propongas arquitectura, base de datos, endpoints ni componentes tecnicos.
- No estimes esfuerzo, prioridad, tiempos ni story points.
- No mezcles varias capacidades independientes en una sola story si pueden probarse por separado.
- No incluyas sincronizacion inversa completa Google Calendar -> FlowSync como compromiso del MVP; si aparece, marcala como riesgo o asunto pendiente, no como story del MVP.
- Si infieres algo que no esta escrito literalmente en el PRD, marcalo con `(asumido)`.
- Si detectas ambiguedad relevante en el PRD, agregala al final en una seccion llamada `Ambiguedades detectadas`, sin convertirla automaticamente en feature.

## Ejemplo de output esperado

### Modulo: Autenticacion

#### Story A1 - Registro con email y contrasena

**Como visitante, quiero crear una cuenta con email y contrasena, para poder gestionar mis tareas personales en FlowSync.**

Criterios de aceptacion:

- Given que soy un visitante sin cuenta, When ingreso un email valido y una contrasena de al menos 8 caracteres, Then el sistema crea mi cuenta y me permite continuar al flujo inicial.
- Given que soy un visitante, When intento registrarme con una contrasena de menos de 8 caracteres, Then el sistema muestra un error de validacion comprensible.
- Given que soy un visitante, When intento registrarme con un email ya registrado, Then el sistema informa que el email ya existe y ofrece ir al inicio de sesion.

#### Story A2 - Cierre de sesion

**Como usuario autenticado, quiero cerrar sesion, para impedir que otras personas usen mi cuenta desde el mismo navegador.**

Criterios de aceptacion:

- Given que tengo una sesion activa, When selecciono cerrar sesion, Then mi sesion queda invalidada en la aplicacion.
- Given que cerre sesion, When intento acceder al listado de tareas, Then el sistema me solicita iniciar sesion.
- Given que cerre sesion, When vuelvo a la pantalla de login, Then puedo iniciar sesion nuevamente con mis credenciales.

## Instruccion de transparencia

Al final del output, incluye:

1. `Ambiguedades detectadas`: puntos del PRD que requieren decision de producto o spike tecnico.
2. `Elementos excluidos`: funcionalidades que deliberadamente no convertiste en stories porque estan fuera del MVP o no estan suficientemente comprometidas en el PRD.

