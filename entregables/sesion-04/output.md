# User stories FlowSync MVP

### Modulo: Autenticacion y cuenta

#### Story A1 - Registro con email y contrasena

**Como visitante, quiero crear una cuenta con email y contrasena, para poder gestionar mis tareas personales en FlowSync.**

Criterios de aceptacion:

- Given que soy un visitante sin cuenta, When ingreso un email valido y una contrasena de al menos 8 caracteres, Then el sistema crea mi cuenta.
- Given que soy un visitante, When intento registrarme con una contrasena de menos de 8 caracteres, Then el sistema muestra un error de validacion comprensible.
- Given que soy un visitante, When intento registrarme con un email ya registrado, Then el sistema indica que el email ya esta registrado y ofrece ir al inicio de sesion.
- Given que mi registro fue exitoso, When finaliza el proceso, Then llego a una pantalla de bienvenida con una invitacion a crear mi primera tarea.

#### Story A2 - Inicio de sesion

**Como usuario registrado, quiero iniciar sesion con mi email y contrasena, para acceder a mis tareas personales.**

Criterios de aceptacion:

- Given que tengo una cuenta registrada, When ingreso mi email y contrasena correctos, Then el sistema inicia mi sesion.
- Given que ingreso credenciales incorrectas, When intento iniciar sesion, Then el sistema muestra un error comprensible sin revelar informacion sensible (asumido).
- Given que inicio sesion correctamente, When accedo a FlowSync, Then puedo ver solo los datos asociados a mi cuenta.

#### Story A3 - Cierre de sesion

**Como usuario autenticado, quiero cerrar sesion, para proteger el acceso a mis tareas personales.**

Criterios de aceptacion:

- Given que tengo una sesion activa, When selecciono cerrar sesion, Then el sistema termina mi sesion.
- Given que cerre sesion, When intento acceder al listado de tareas, Then el sistema me solicita iniciar sesion.
- Given que cerre sesion, When otra persona usa el mismo navegador, Then no puede ver mis tareas sin autenticarse.

### Modulo: Onboarding

#### Story O1 - Pantalla de bienvenida

**Como usuario recien registrado, quiero ver una bienvenida breve, para entender rapidamente que hace FlowSync y crear mi primera tarea.**

Criterios de aceptacion:

- Given que complete el registro correctamente, When entro por primera vez a FlowSync, Then veo una pantalla de bienvenida.
- Given que estoy en la bienvenida, When leo el contenido, Then el sistema explica en una frase que FlowSync sincroniza tareas con Google Calendar.
- Given que estoy en la bienvenida, When quiero empezar, Then tengo una invitacion visible para crear mi primera tarea.

### Modulo: Gestion de tareas

#### Story T1 - Crear tarea

**Como usuario autenticado, quiero crear una tarea con titulo, descripcion opcional y fecha limite opcional, para registrar mis pendientes en FlowSync.**

Criterios de aceptacion:

- Given que estoy autenticado, When creo una tarea indicando solo un titulo, Then la tarea se guarda correctamente.
- Given que estoy autenticado, When creo una tarea con descripcion y fecha limite, Then la tarea se guarda con esos campos.
- Given que creo una tarea nueva, When se guarda correctamente, Then su estado inicial es `pending`.
- Given que intento crear una tarea sin titulo, When envio el formulario, Then el sistema muestra un error de campo obligatorio.

#### Story T2 - Ver listado de tareas

**Como usuario autenticado, quiero ver el listado de mis tareas, para saber que pendientes tengo registrados.**

Criterios de aceptacion:

- Given que tengo tareas creadas, When abro el listado, Then veo mis tareas.
- Given que otro usuario tiene tareas en FlowSync, When abro mi listado, Then no veo las tareas de ese otro usuario.
- Given que tengo hasta 200 tareas, When abro el listado, Then el listado carga en menos de 1 segundo.
- Given que tengo tareas con diferentes fechas o estados, When veo el listado, Then las tareas mas relevantes para hoy aparecen primero (asumido segun criterio pendiente de refinamiento).

#### Story T3 - Editar tarea

**Como usuario autenticado, quiero editar una tarea existente, para mantener actualizada su informacion.**

Criterios de aceptacion:

- Given que tengo una tarea creada, When cambio su titulo, Then el nuevo titulo queda guardado.
- Given que tengo una tarea creada, When cambio su descripcion, Then la nueva descripcion queda guardada.
- Given que tengo una tarea creada, When cambio su fecha limite, Then la nueva fecha limite queda guardada.
- Given que intento dejar una tarea sin titulo, When guardo los cambios, Then el sistema muestra un error de campo obligatorio.

#### Story T4 - Cambiar estado de tarea

**Como usuario autenticado, quiero cambiar el estado de una tarea, para reflejar si esta pendiente, completada o archivada.**

Criterios de aceptacion:

- Given que tengo una tarea en estado `pending`, When la marco como completada, Then su estado cambia a `completed`.
- Given que tengo una tarea, When la archivo, Then su estado cambia a `archived`.
- Given que tengo una tarea completada o archivada, When cambio su estado a pendiente, Then su estado cambia a `pending` (asumido).
- Given que cambio el estado de una tarea, When vuelvo al listado, Then el nuevo estado se muestra correctamente.

#### Story T5 - Borrar tarea

**Como usuario autenticado, quiero borrar una tarea, para eliminar pendientes que ya no necesito conservar.**

Criterios de aceptacion:

- Given que tengo una tarea creada, When la borro, Then la tarea deja de aparecer en mi listado.
- Given que intento borrar una tarea, When confirmo la accion (asumido), Then el sistema elimina la tarea.
- Given que otro usuario tiene una tarea, When intento acceder a ella, Then no puedo borrarla.

### Modulo: Organizacion y filtrado

#### Story F1 - Filtrar tareas por estado

**Como usuario autenticado, quiero filtrar mis tareas por estado, para concentrarme en las tareas pendientes, completadas o archivadas.**

Criterios de aceptacion:

- Given que tengo tareas en distintos estados, When filtro por `pending`, Then solo veo tareas pendientes.
- Given que tengo tareas en distintos estados, When filtro por `completed`, Then solo veo tareas completadas.
- Given que tengo tareas en distintos estados, When filtro por `archived`, Then solo veo tareas archivadas.
- Given que quito el filtro de estado, When vuelvo al listado general, Then veo nuevamente las tareas que correspondan al listado general (asumido).

#### Story F2 - Estado vacio

**Como usuario autenticado, quiero ver un estado vacio cuando no tengo tareas visibles, para entender que puedo crear una primera tarea.**

Criterios de aceptacion:

- Given que soy un usuario nuevo sin tareas, When abro el listado, Then veo un estado vacio con invitacion a crear una tarea.
- Given que todas mis tareas estan archivadas, When el listado principal no tiene tareas visibles, Then veo un estado vacio con invitacion a crear una tarea.
- Given que estoy en el estado vacio, When selecciono la invitacion a crear tarea, Then puedo iniciar la creacion de una tarea.

### Modulo: Exportacion

#### Story E1 - Exportar tareas a CSV

**Como usuario autenticado, quiero exportar mis tareas a un archivo CSV, para llevarme mis datos fuera de FlowSync.**

Criterios de aceptacion:

- Given que tengo tareas registradas, When solicito la exportacion, Then el sistema genera un archivo CSV.
- Given que se genera el CSV, When lo reviso, Then incluye como minimo titulo, descripcion, estado y fecha limite de cada tarea.
- Given que exporto mis tareas, When otro usuario tiene tareas en FlowSync, Then esas tareas no aparecen en mi CSV.
- Given que no tengo tareas, When solicito la exportacion, Then el sistema genera un CSV sin filas de tareas o muestra un estado comprensible (asumido).

### Modulo: Conexion con Google Calendar

#### Story G1 - Conectar cuenta de Google

**Como usuario autenticado, quiero conectar mi cuenta de Google, para permitir que FlowSync sincronice mis tareas con Google Calendar.**

Criterios de aceptacion:

- Given que estoy autenticado, When inicio la conexion con Google, Then el sistema me dirige al flujo de autorizacion OAuth de Google.
- Given que autorizo los permisos solicitados, When regreso a FlowSync, Then mi cuenta queda conectada a Google Calendar.
- Given que rechazo la autorizacion en Google, When regreso a FlowSync, Then mi cuenta permanece sin conectar y veo un mensaje comprensible.
- Given que otro usuario conecta Google, When reviso mi cuenta, Then no tengo acceso a su conexion ni a sus tokens.

#### Story G2 - Desconectar cuenta de Google

**Como usuario autenticado, quiero desconectar mi cuenta de Google, para detener la sincronizacion con Google Calendar sin perder mis tareas.**

Criterios de aceptacion:

- Given que tengo Google conectado, When desconecto mi cuenta, Then FlowSync deja de sincronizar nuevas operaciones con Google Calendar.
- Given que desconecto Google, When reviso mis tareas en FlowSync, Then mis tareas siguen disponibles.
- Given que Google esta desconectado, When creo o edito una tarea con fecha limite, Then la tarea se guarda en FlowSync sin sincronizarse con Google Calendar.

### Modulo: Sincronizacion FlowSync a Google Calendar

#### Story S1 - Crear evento al crear tarea con fecha limite

**Como usuario autenticado con Google conectado, quiero que una tarea con fecha limite aparezca como evento en Google Calendar, para no copiar manualmente mis pendientes al calendario.**

Criterios de aceptacion:

- Given que tengo Google conectado, When creo una tarea con fecha limite, Then FlowSync crea un evento correspondiente en mi Google Calendar.
- Given que creo una tarea sin fecha limite, When se guarda la tarea, Then FlowSync no crea un evento en Google Calendar.
- Given que se crea el evento en Google Calendar, When reviso el calendario, Then el evento corresponde a la tarea creada en FlowSync.
- Given que la API de Google falla al crear el evento, When guardo la tarea, Then la tarea queda guardada en FlowSync y la sincronizacion queda pendiente de reintento.

#### Story S2 - Actualizar evento al cambiar fecha limite

**Como usuario autenticado con Google conectado, quiero que el evento de calendario se actualice cuando cambio la fecha limite de una tarea, para mantener alineado mi calendario con mis tareas.**

Criterios de aceptacion:

- Given que tengo una tarea con fecha limite sincronizada, When cambio su fecha limite en FlowSync, Then el evento correspondiente en Google Calendar se actualiza.
- Given que tengo una tarea sin fecha limite, When agrego una fecha limite, Then FlowSync crea un evento correspondiente en Google Calendar.
- Given que tengo una tarea con fecha limite, When elimino la fecha limite, Then el evento correspondiente deja de aparecer en Google Calendar (asumido).
- Given que Google Calendar no esta disponible durante la actualizacion, When guardo el cambio en FlowSync, Then el cambio queda guardado y la sincronizacion queda pendiente de reintento.

#### Story S3 - Reflejar completado o borrado en Google Calendar

**Como usuario autenticado con Google conectado, quiero que completar o borrar una tarea actualice su evento de calendario, para que Google Calendar no conserve pendientes obsoletos.**

Criterios de aceptacion:

- Given que tengo una tarea pendiente sincronizada con Google Calendar, When marco la tarea como completada, Then el evento correspondiente se elimina o se marca segun la decision de producto definida.
- Given que tengo una tarea sincronizada con Google Calendar, When borro la tarea en FlowSync, Then el evento correspondiente se elimina de Google Calendar.
- Given que Google Calendar falla al eliminar o marcar el evento, When completo o borro la tarea, Then el cambio queda guardado en FlowSync y la sincronizacion queda pendiente de reintento.
- Given que la tarea no tiene evento asociado, When la completo o borro, Then no se intenta modificar Google Calendar.

### Modulo: Errores, privacidad y observabilidad

#### Story R1 - Mensajes de validacion comprensibles

**Como usuario, quiero recibir errores claros de validacion, para entender como corregir mis entradas sin ver mensajes tecnicos.**

Criterios de aceptacion:

- Given que ingreso un email invalido, When envio el formulario correspondiente, Then el sistema muestra un mensaje comprensible sobre el email.
- Given que ingreso una contrasena corta, When intento registrarme, Then el sistema muestra un mensaje comprensible sobre la longitud minima.
- Given que omito un campo obligatorio como el titulo de tarea, When intento guardar, Then el sistema indica que el campo es obligatorio.

#### Story R2 - Registro de operaciones de sincronizacion

**Como equipo de FlowSync, quiero que las operaciones de sincronizacion con Google se registren, para diagnosticar fallos de integracion.**

Criterios de aceptacion:

- Given que FlowSync intenta crear un evento en Google Calendar, When la operacion se ejecuta, Then queda registrado el resultado de la sincronizacion.
- Given que Google Calendar devuelve un error, When FlowSync maneja el fallo, Then queda registrado el error con informacion suficiente para diagnosticarlo.
- Given que una sincronizacion queda pendiente de reintento, When se registra la operacion, Then el registro permite identificar la tarea afectada sin exponer datos sensibles (asumido).

## Ambiguedades detectadas

- El PRD no define el criterio exacto para ordenar las tareas mas relevantes para "hoy".
- El PRD no define si una tarea completada debe eliminar el evento de Google Calendar o marcarlo de alguna manera.
- El PRD no define como representar la fecha limite como evento: hora especifica, evento de todo el dia o duracion por defecto.
- El PRD no define el mecanismo ni frecuencia de reintentos cuando falla Google Calendar.
- El PRD menciona lectura y escritura de Google Calendar, pero tambien aclara que la sincronizacion inversa completa requiere spike tecnico antes de comprometerse.

## Elementos excluidos

- Equipos, tareas compartidas y colaboracion.
- Sincronizacion con Outlook, iCal u otros calendarios.
- Notificaciones push o por email.
- Aplicacion movil nativa.
- Etiquetas, proyectos, subtareas o jerarquias.
- Recuperacion de contrasena y verificacion de email.
- Sincronizacion inversa completa Google Calendar -> FlowSync como funcionalidad comprometida del MVP.
- Estimaciones, prioridades, story points o propuesta de arquitectura tecnica.

