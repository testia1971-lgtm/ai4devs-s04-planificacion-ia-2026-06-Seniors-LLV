# AI as poke-holes

## Story elegida

#### Story S1 - Crear evento al crear tarea con fecha limite

**Como usuario autenticado con Google conectado, quiero que una tarea con fecha limite aparezca como evento en Google Calendar, para no copiar manualmente mis pendientes al calendario.**

Criterios de aceptacion:

- Given que tengo Google conectado, When creo una tarea con fecha limite, Then FlowSync crea un evento correspondiente en mi Google Calendar.
- Given que creo una tarea sin fecha limite, When se guarda la tarea, Then FlowSync no crea un evento en Google Calendar.
- Given que se crea el evento en Google Calendar, When reviso el calendario, Then el evento corresponde a la tarea creada en FlowSync.
- Given que la API de Google falla al crear el evento, When guardo la tarea, Then la tarea queda guardada en FlowSync y la sincronizacion queda pendiente de reintento.

## Hallazgos genuinos

1. Falta definir como se traduce una fecha limite a evento de calendario: evento de todo el dia, evento con hora fija, duracion por defecto o zona horaria del usuario. Sin esta decision, el AC "evento correspondiente" no es completamente verificable.

2. La story asume que el usuario tiene un calendario destino unico, pero el PRD no aclara si FlowSync escribe en el calendario principal de Google o si el usuario puede elegir uno. Para MVP probablemente sea el calendario principal, pero deberia marcarse como decision explicita.

3. No se cubre el caso de credenciales de Google vencidas o revocadas. El usuario puede estar "conectado" en FlowSync, pero el token ya no ser valido al intentar crear el evento.

4. El criterio de fallo dice que la sincronizacion queda pendiente de reintento, pero no define que debe ver el usuario. Falta decidir si la tarea muestra un estado de "pendiente de sincronizar", un aviso temporal o si el fallo queda invisible para el usuario.

5. No se menciona idempotencia: si se reintenta despues de un error parcial, podria crearse un evento duplicado si Google creo el evento pero FlowSync no recibio o no guardo la respuesta correctamente.

