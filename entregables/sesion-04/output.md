# Backlog de FlowSync MVP — User Stories

> **Documento generado a partir de**: `docs/PRD.md` (FlowSync MVP, v1.0 · Q3 2026)
> **Rol del autor**: Software Manager
> **Propósito**: decomponer el PRD en user stories accionables, con criterios de aceptación verificables, definition of done y non-goals.
> **Alcance**: solo se incluyen historias que se desprenden explícitamente del PRD. No se estiman tiempos, no se propone arquitectura ni decisiones técnicas.

---

## Cómo leer este documento

- Las user stories están **agrupadas por épica**, siguiendo la estructura de requisitos funcionales del PRD (sección 3).
- Cada historia incluye: **descripción** (formato "Como rol, quiero acción, para beneficio"), **criterios de aceptación** (Given-When-Then, con happy paths y edge cases), **definition of done** y **non-goals** explícitos.
- Las **asunciones** que el humano debe rechequear antes de implementar están marcadas con ⚠️ y recopiladas también al final.

---

## Épica 1 — Autenticación y gestión de cuenta

*(PRD §3.1)*

### US-1.1 — Registro de cuenta con email y contraseña

**Descripción**
Como visitante de FlowSync quiero crear una cuenta con mi email y contraseña para tener un espacio propio y privado donde gestionar mis tareas.

**Criterios de aceptación**
- **Given** un visitante en la pantalla de registro, **when** introduce un email no registrado y una contraseña de al menos 8 caracteres y confirma, **then** la cuenta se crea y queda autenticado.
- **Given** un visitante que introduce un email ya registrado, **when** intenta crear la cuenta, **then** el sistema indica que el email ya existe y ofrece un enlace/acción para ir al inicio de sesión.
- **Given** un visitante que introduce una contraseña de menos de 8 caracteres, **when** intenta crear la cuenta, **then** el sistema muestra un mensaje de validación comprensible y no crea la cuenta.
- **Given** un visitante que introduce un email con formato inválido, **when** intenta crear la cuenta, **then** el sistema muestra un error de validación claro y no crea la cuenta.
- **Given** un registro exitoso, **when** la cuenta queda creada, **then** el usuario es llevado a la pantalla de bienvenida (onboarding mínimo).

**Definition of Done**
- El email y la contraseña se validan en backend (no solo en frontend).
- La contraseña nunca se almacena en texto plano.
- Los datos del usuario quedan aislados de otros usuarios (no visibles entre cuentas).
- Mensajes de error visibles en español y no técnicos.
- Cubierto por pruebas de happy path y de email duplicado / contraseña corta.

**Non-goals**
- No hay verificación de email por enlace (fuera de alcance MVP, PRD §3.1).
- No hay "recordar contraseña" ni recuperación de contraseña.
- No hay registro vía proveedores sociales (Google login) — la conexión con Google es solo para Calendar (ver Épica 5).

---

### US-1.2 — Inicio de sesión

**Descripción**
Como usuario registrado de FlowSync quiero iniciar sesión con mi email y contraseña para acceder a mis tareas de forma segura.

**Criterios de aceptación**
- **Given** un usuario registrado en la pantalla de inicio de sesión, **when** introduce su email y contraseña correctos, **then** queda autenticado y accede a su listado de tareas.
- **Given** un usuario que introduce una contraseña incorrecta, **when** intenta iniciar sesión, **then** el sistema muestra un error comprensible sin revelar si el fallo fue por el email o la contraseña.
- **Given** un email que no corresponde a ninguna cuenta, **when** se intenta iniciar sesión, **then** el sistema muestra un error de credenciales inválidas y no autentica.
- **Given** un usuario que inicia sesión correctamente, **when** se completa la autenticación, **then** se emite un token de acceso que mantiene la sesión.

**Definition of Done**
- La autenticación se basa en tokens de acceso (PRD §3.1).
- Los mensajes de error no filtran qué credencial falló.
- Cubierto por pruebas de credenciales válidas e inválidas.

**Non-goals**
- No hay autenticación de dos factores.
- No hay "recordar contraseña".

---

### US-1.3 — Cierre de sesión

**Descripción**
Como usuario autenticado de FlowSync quiero cerrar sesión para proteger mi cuenta cuando dejo de usar la aplicación.

**Criterios de aceptación**
- **Given** un usuario autenticado, **when** selecciona la opción de cerrar sesión, **then** su sesión se invalida y es redirigido a la pantalla de inicio de sesión.
- **Given** un usuario que ha cerrado sesión, **when** intenta acceder a una ruta protegida con el token anterior, **then** el acceso es denegado y se le pide autenticarse de nuevo.

**Definition of Done**
- El token de acceso deja de ser válido tras el cierre de sesión.
- Las rutas protegidas rechazan peticiones no autenticadas.

**Non-goals**
- No se gestiona el cierre de sesión en múltiples dispositivos de forma diferenciada (no especificado en el PRD). ⚠️ *Asunción a confirmar.*

---

### US-1.4 — Onboarding mínimo tras el registro

**Descripción**
Como nuevo usuario de FlowSync quiero ver una pantalla de bienvenida que me explique brevemente qué hace la aplicación para entender su valor y crear mi primera tarea.

**Criterios de aceptación**
- **Given** un usuario que acaba de registrarse, **when** llega a la pantalla de bienvenida, **then** ve una frase que explica qué hace FlowSync y una invitación a crear su primera tarea.
- **Given** un usuario en la pantalla de bienvenida, **when** acepta la invitación a crear una tarea, **then** es llevado al flujo de creación de tarea (US-2.1).
- **Given** un usuario en la pantalla de bienvenida, **when** decide omitir el onboarding, **then** accede igualmente a su listado de tareas (vacío, ver US-3.3).

**Definition of Done**
- La pantalla aparece solo tras el registro exitoso, no en cada inicio de sesión. ⚠️ *Asunción a confirmar: el PRD dice "tras el registro exitoso".*
- El copy explica el valor en una frase.

**Non-goals**
- No es un tour guiado multi-paso ni un tutorial interactivo (el PRD pide "onboarding mínimo").

---

## Épica 2 — Gestión de tareas (CRUD)

*(PRD §3.2)*

### US-2.1 — Crear una tarea

**Descripción**
Como usuario de FlowSync quiero crear una tarea indicando al menos un título para registrar mis pendientes en un único lugar.

**Criterios de aceptación**
- **Given** un usuario autenticado, **when** crea una tarea con un título válido (y opcionalmente descripción y fecha límite), **then** la tarea se guarda y aparece en su listado con estado `pending`.
- **Given** un usuario que intenta crear una tarea sin título, **when** confirma la creación, **then** el sistema muestra un error de validación y no crea la tarea.
- **Given** un usuario que crea una tarea solo con título (sin descripción ni fecha), **when** confirma, **then** la tarea se crea correctamente con los campos opcionales vacíos.
- **Given** un usuario que crea una tarea **con** fecha límite y tiene Google Calendar conectado, **when** la tarea se guarda, **then** se dispara la sincronización para crear el evento correspondiente (ver US-5.2).

**Definition of Done**
- El título es obligatorio; descripción y fecha límite son opcionales (PRD §3.2).
- Toda tarea nueva nace en estado `pending`.
- La tarea queda asociada únicamente al usuario que la creó.
- Validación de campos en backend.

**Non-goals**
- No hay subtareas, etiquetas, proyectos ni jerarquías (PRD §, out of scope MVP).
- No hay recordatorios configurables propios de FlowSync.

---

### US-2.2 — Ver el listado de tareas

**Descripción**
Como usuario de FlowSync quiero ver el listado de mis tareas para saber qué tengo pendiente de un vistazo.

**Criterios de aceptación**
- **Given** un usuario autenticado con tareas, **when** abre su listado, **then** ve sus tareas con al menos título, estado y fecha límite (si la tiene).
- **Given** un usuario sin ninguna tarea, **when** abre su listado, **then** ve un estado vacío con invitación a crear la primera (ver US-3.3).
- **Given** un usuario con tareas, **when** se carga el listado, **then** las tareas se muestran ordenadas con las más relevantes para "hoy" primero. ⚠️ *El criterio exacto de ordenación queda a definir en refinamiento (PRD §3.3).*
- **Given** un usuario con hasta 200 tareas, **when** abre su listado, **then** la carga se completa en menos de 1 segundo (PRD §4).

**Definition of Done**
- Solo se muestran tareas del propio usuario.
- Se cumple el requisito de rendimiento (<1s para hasta 200 tareas).

**Non-goals**
- No hay paginación ni búsqueda por texto especificadas en el PRD. ⚠️ *Asunción: no se incluyen en MVP salvo confirmación.*

---

### US-2.3 — Editar una tarea

**Descripción**
Como usuario de FlowSync quiero editar cualquier campo de una tarea existente para mantener mi información actualizada.

**Criterios de aceptación**
- **Given** un usuario con una tarea existente, **when** edita su título, descripción, estado o fecha límite y guarda, **then** los cambios se persisten y se reflejan en el listado.
- **Given** un usuario que edita una tarea y borra el título, **when** intenta guardar, **then** el sistema muestra un error de validación y no guarda (el título sigue siendo obligatorio).
- **Given** un usuario con Google Calendar conectado que **cambia la fecha límite** de una tarea, **when** guarda, **then** el evento correspondiente en Google Calendar se actualiza (ver US-5.3).
- **Given** un usuario con Google Calendar conectado que **añade una fecha límite** a una tarea que antes no la tenía, **when** guarda, **then** se crea el evento correspondiente en Google Calendar.

**Definition of Done**
- Todos los campos de la tarea son editables (PRD §3.2).
- El título sigue siendo obligatorio tras la edición.
- Los cambios que afectan a la fecha disparan la sincronización correspondiente.

**Non-goals**
- No hay historial de versiones ni "deshacer" de ediciones.

---

### US-2.4 — Borrar una tarea

**Descripción**
Como usuario de FlowSync quiero borrar una tarea para eliminar pendientes que ya no son relevantes.

**Criterios de aceptación**
- **Given** un usuario con una tarea existente, **when** la borra, **then** la tarea deja de aparecer en su listado.
- **Given** un usuario con Google Calendar conectado que borra una tarea con evento asociado, **when** confirma el borrado, **then** el evento correspondiente en Google Calendar se elimina (ver US-5.4).
- **Given** un usuario que borra una tarea, **when** confirma la acción, **then** el sistema solicita o no una confirmación previa según el diseño. ⚠️ *Asunción: el PRD no especifica si el borrado es directo o requiere confirmación; definir en refinamiento.*

**Definition of Done**
- El borrado afecta solo a tareas del propio usuario.
- Si hay evento asociado y Google está conectado, se intenta eliminar el evento.

**Non-goals**
- No hay papelera ni recuperación de tareas borradas (distinto del estado `archived`, ver US-2.5).

---

### US-2.5 — Cambiar el estado de una tarea

**Descripción**
Como usuario de FlowSync quiero cambiar el estado de una tarea (pendiente, completada, archivada) para reflejar su situación real y enfocarme en lo que importa.

**Criterios de aceptación**
- **Given** una tarea en estado `pending`, **when** el usuario la marca como `completed`, **then** la tarea pasa a estado `completed` y se refleja en el listado y filtros.
- **Given** una tarea, **when** el usuario la marca como `archived`, **then** la tarea pasa a `archived` y deja de aparecer en la vista por defecto de pendientes.
- **Given** una tarea con evento en Google Calendar, **when** el usuario la marca como `completed`, **then** el evento correspondiente se elimina o se marca según corresponda (ver US-5.4). ⚠️ *El comportamiento exacto sobre el evento al completar (eliminar vs marcar) debe definirse; el PRD dice "se elimina o se marca según corresponda".*
- **Given** una tarea en cualquier estado, **when** el usuario la cambia a otro estado válido (`pending`/`completed`/`archived`), **then** la transición se permite y persiste.

**Definition of Done**
- Los tres estados (`pending`, `completed`, `archived`) están soportados.
- El cambio de estado interactúa correctamente con la sincronización cuando aplica.

**Non-goals**
- No hay estados personalizados más allá de los tres definidos.

---

## Épica 3 — Organización y filtrado

*(PRD §3.3)*

### US-3.1 — Filtrar tareas por estado

**Descripción**
Como usuario de FlowSync quiero filtrar mis tareas por estado para concentrarme solo en las que me interesan (por ejemplo, solo las pendientes).

**Criterios de aceptación**
- **Given** un usuario con tareas en varios estados, **when** aplica el filtro "pendientes", **then** solo ve las tareas en estado `pending`.
- **Given** un usuario con tareas en varios estados, **when** aplica el filtro "completadas", **then** solo ve las tareas en estado `completed`.
- **Given** un usuario con un filtro aplicado, **when** quita el filtro, **then** vuelve a ver todas sus tareas según la ordenación por defecto.
- **Given** un usuario que aplica un filtro sin coincidencias (p. ej. no tiene completadas), **when** se aplica el filtro, **then** ve un estado vacío específico para ese filtro y no un error.

**Definition of Done**
- Se puede filtrar por cada uno de los estados definidos.
- El filtro vacío muestra un mensaje adecuado, no un error.

**Non-goals**
- No hay filtros combinados complejos, búsqueda por texto ni filtros por etiquetas (sin etiquetas en MVP).

---

### US-3.2 — Ordenación del listado por relevancia

**Descripción**
Como usuario de FlowSync quiero que mis tareas se muestren por defecto con las más relevantes para "hoy" primero para ver lo importante sin tener que ordenar manualmente.

**Criterios de aceptación**
- **Given** un usuario con varias tareas con y sin fecha límite, **when** abre el listado sin filtros, **then** las tareas se presentan en un orden que prioriza lo relevante para hoy. ⚠️ *El criterio exacto de ordenación queda a decisión del equipo durante el refinamiento (PRD §3.3).*
- **Given** un usuario con tareas vencidas y futuras, **when** ve el listado, **then** el orden es consistente y determinista entre cargas (no aleatorio).

**Definition of Done**
- La regla de ordenación está documentada y acordada en refinamiento antes de implementar.
- El orden es estable y reproducible.

**Non-goals**
- No hay ordenación manual (drag & drop) ni ordenación configurable por el usuario en el MVP. ⚠️ *Asunción a confirmar.*

---

### US-3.3 — Estado vacío cuando no hay tareas

**Descripción**
Como usuario de FlowSync sin tareas quiero ver un estado vacío que me invite a crear la primera para saber cómo empezar.

**Criterios de aceptación**
- **Given** un usuario con una cuenta nueva y sin tareas, **when** abre su listado, **then** ve un estado vacío con una invitación a crear su primera tarea.
- **Given** un usuario que ha archivado todas sus tareas, **when** abre la vista por defecto, **then** ve el estado vacío correspondiente.
- **Given** un usuario en el estado vacío, **when** acepta la invitación, **then** es llevado al flujo de creación de tarea (US-2.1).

**Definition of Done**
- El estado vacío aparece tanto para cuentas nuevas como cuando todas las tareas están archivadas (PRD §3.3).
- La invitación enlaza con la creación de tareas.

**Non-goals**
- No incluye plantillas de tareas ni ejemplos precargados.

---

## Épica 4 — Exportación

*(PRD §3.4)*

### US-4.1 — Exportar tareas a CSV

**Descripción**
Como usuario de FlowSync quiero exportar mis tareas a un archivo CSV para llevarme mis datos y poder usarlos fuera de la herramienta.

**Criterios de aceptación**
- **Given** un usuario con tareas, **when** solicita la exportación, **then** descarga un archivo CSV que incluye, como mínimo, título, descripción, estado y fecha límite de cada tarea.
- **Given** un usuario sin tareas, **when** solicita la exportación, **then** obtiene un CSV con solo la cabecera (o un aviso claro de que no hay datos). ⚠️ *Asunción a confirmar: comportamiento exacto con cero tareas.*
- **Given** una tarea con caracteres especiales (comas, comillas, saltos de línea en la descripción), **when** se exporta, **then** el CSV los escapa correctamente y sigue siendo válido.
- **Given** un usuario, **when** exporta, **then** el CSV contiene únicamente sus propias tareas y ninguna de otro usuario.

**Definition of Done**
- El CSV incluye al menos los campos: título, descripción, estado, fecha límite (PRD §3.4).
- El formato CSV es válido y maneja caracteres especiales.
- La exportación respeta el aislamiento de datos entre usuarios.

**Non-goals**
- No hay exportación a otros formatos (PDF, JSON, Excel) en el MVP.
- No hay importación de tareas.

---

## Épica 5 — Sincronización con Google Calendar

*(PRD §3.5)*

> **Nota del Software Manager**: esta épica es, según el PRD (§7), el **mayor riesgo técnico del MVP**. El PRD recomienda un **spike técnico** antes de comprometer la decomposición fina, especialmente para zonas horarias, rate limits y la sincronización inversa. Las historias siguientes recogen lo que el PRD afirma explícitamente; los puntos no resueltos están marcados como asunciones a rechequear.

### US-5.1 — Conectar la cuenta de Google (OAuth)

**Descripción**
Como usuario de FlowSync quiero conectar mi cuenta de Google mediante OAuth para que mis tareas puedan sincronizarse con mi Google Calendar.

**Criterios de aceptación**
- **Given** un usuario autenticado sin Google conectado, **when** inicia la conexión y completa el flujo OAuth de Google autorizando los permisos, **then** la cuenta queda conectada y FlowSync puede escribir en su calendario.
- **Given** un usuario que inicia el flujo OAuth, **when** cancela o deniega los permisos en Google, **then** vuelve a FlowSync sin cuenta conectada y con un mensaje claro de que la conexión no se completó.
- **Given** un usuario que completa OAuth, **when** se obtienen los tokens de Google, **then** estos se almacenan de forma segura y no quedan accesibles para otros usuarios (PRD §4).
- **Given** un usuario ya conectado, **when** vuelve a la configuración de conexión, **then** ve que su cuenta de Google está conectada (estado visible).

**Definition of Done**
- Flujo OAuth 2.0 con Google funcional (PRD §3.5, §5).
- Tokens de Google almacenados de forma segura (PRD §4).
- Manejo explícito del caso de permisos denegados/cancelados.

**Non-goals**
- No se conectan calendarios que no sean Google (Outlook, iCal: post-MVP).
- La conexión de Google no sustituye al login de FlowSync (no es social login).

> ⚠️ **Para rechequear (humano)**: el setup de Google Cloud Console y la revisión de permisos OAuth (PRD §7) es una dependencia de configuración que puede llevar más tiempo del esperado. Debe completarse antes de poder probar esta historia end-to-end.

---

### US-5.2 — Reflejar tareas con fecha límite como eventos

**Descripción**
Como usuario de FlowSync con Google conectado quiero que mis tareas con fecha límite aparezcan como eventos en mi Google Calendar para no tener que copiarlas a mano y ver todo en un solo sitio.

**Criterios de aceptación**
- **Given** un usuario con Google conectado, **when** crea o pasa a tener fecha límite una tarea, **then** se crea un evento correspondiente en su Google Calendar.
- **Given** una tarea **sin** fecha límite, **when** se guarda, **then** no se crea ningún evento en el calendario.
- **Given** un usuario **sin** Google conectado, **when** crea una tarea con fecha límite, **then** la tarea se guarda en FlowSync sin intentar sincronizar.
- **Given** una tarea con fecha límite, **when** se crea el evento, **then** la hora del evento se determina con una regla de zona horaria definida y coherente con la fecha límite. ⚠️ *La relación fecha límite → hora del evento debe definirse con cuidado (PRD §7); pendiente de spike.*

**Definition of Done**
- Solo las tareas con fecha límite generan eventos (PRD §3.5).
- Se respeta el estado de conexión (sin conexión → sin sincronización).
- La regla de zona horaria está definida y documentada antes de implementar.

**Non-goals**
- No se sincronizan eventos recurrentes ni eventos de todo el día como caso especial gestionado (PRD §7 los señala como riesgo de inflado de alcance). ⚠️ *A confirmar fuera de alcance MVP.*

---

### US-5.3 — Actualizar el evento al cambiar la fecha de la tarea

**Descripción**
Como usuario de FlowSync con Google conectado quiero que al cambiar la fecha de una tarea se actualice su evento en Google Calendar para que ambos sigan alineados sin esfuerzo manual.

**Criterios de aceptación**
- **Given** una tarea con evento asociado, **when** el usuario cambia su fecha límite en FlowSync, **then** el evento correspondiente en Google Calendar se actualiza a la nueva fecha.
- **Given** una tarea con fecha límite a la que se le **quita** la fecha, **when** se guarda, **then** el evento asociado se elimina del calendario. ⚠️ *Asunción a confirmar: el PRD no detalla este caso explícitamente.*
- **Given** una tarea sin evento (nunca tuvo fecha) a la que se **añade** fecha, **when** se guarda, **then** se crea un nuevo evento (coherente con US-5.2).

**Definition of Done**
- El cambio de fecha se propaga al evento existente (PRD §3.5).
- Los casos de añadir/quitar fecha tienen comportamiento definido.

**Non-goals**
- No se gestiona la edición del evento desde Google reflejándose en la tarea (ver US-5.6, sincronización inversa, fuera de compromiso MVP).

---

### US-5.4 — Eliminar/marcar el evento al completar o borrar la tarea

**Descripción**
Como usuario de FlowSync con Google conectado quiero que al completar o borrar una tarea su evento en Google Calendar se elimine o marque para que mi calendario no muestre pendientes que ya resolví.

**Criterios de aceptación**
- **Given** una tarea con evento asociado, **when** el usuario la borra, **then** el evento correspondiente en Google Calendar se elimina.
- **Given** una tarea con evento asociado, **when** el usuario la marca como `completed`, **then** el evento se elimina o se marca según la regla definida. ⚠️ *El PRD dice "se elimina o se marca según corresponda"; definir comportamiento exacto en refinamiento.*
- **Given** una tarea con evento asociado, **when** el usuario la marca como `archived`, **then** el comportamiento sobre el evento está definido. ⚠️ *Asunción a confirmar: el PRD no especifica el efecto de `archived` sobre el evento.*

**Definition of Done**
- Borrar la tarea elimina el evento (PRD §3.5).
- El comportamiento al completar y al archivar está definido y documentado.

**Non-goals**
- No se conserva un histórico de eventos eliminados en FlowSync.

---

### US-5.5 — Desconectar la cuenta de Google

**Descripción**
Como usuario de FlowSync quiero poder desconectar mi cuenta de Google en cualquier momento para dejar de sincronizar sin perder mis tareas.

**Criterios de aceptación**
- **Given** un usuario con Google conectado, **when** desconecta su cuenta, **then** FlowSync deja de sincronizar y el estado pasa a "no conectado".
- **Given** un usuario que desconecta Google, **when** se completa la desconexión, **then** sus tareas ya creadas en FlowSync se conservan intactas.
- **Given** un usuario que desconectó Google, **when** crea o edita tareas con fecha, **then** no se intenta crear ni actualizar eventos en el calendario.
- **Given** un usuario que se desconecta, **when** se procesa la desconexión, **then** los tokens de Google dejan de usarse para ese usuario. ⚠️ *Asunción a confirmar: si los tokens se eliminan o solo se invalidan; el PRD no lo detalla.*

**Definition of Done**
- La desconexión detiene la sincronización pero no borra tareas (PRD §3.5).
- El estado de conexión queda reflejado correctamente tras desconectar.

**Non-goals**
- La desconexión no elimina los eventos ya creados en Google Calendar. ⚠️ *Asunción a confirmar.*

---

### US-5.6 — Resiliencia de la sincronización ante fallos de la API de Google

**Descripción**
Como usuario de FlowSync quiero que mis tareas se guarden aunque la sincronización con Google falle, y que el sistema reintente más tarde, para no perder información cuando la API de Google no está disponible.

**Criterios de aceptación**
- **Given** un usuario con Google conectado y la API de Google no disponible, **when** crea o edita una tarea con fecha, **then** la tarea se guarda en FlowSync aunque la sincronización falle.
- **Given** una operación de sincronización que falló por error transitorio de Google, **when** el sistema reintenta más tarde, **then** la sincronización se completa sin intervención del usuario.
- **Given** una operación de sincronización con Google, **when** se ejecuta (con éxito o fallo), **then** queda registrada en logs para diagnóstico (PRD §4, observabilidad).
- **Given** una operación que falla de forma no recuperable, **when** se agotan los reintentos, **then** el fallo queda registrado y el sistema no bloquea el uso de FlowSync. ⚠️ *Política exacta de reintentos (número, backoff) pendiente de definición técnica/spike (PRD §7).*

**Definition of Done**
- La persistencia de la tarea es independiente del éxito de la sincronización (PRD §3.5).
- Existe un mecanismo de reintento.
- Las operaciones de sincronización se registran en logs.

**Non-goals**
- **Sincronización inversa completa (editar un evento en Google → reflejarlo en la tarea) NO está comprometida en el MVP.** El PRD (§3.5 nota) la marca como deseable pero sujeta a un spike técnico previo por el coste de gestionar conflictos y polling/webhooks. ⚠️ *Decisión de alcance pendiente del humano + spike.*
- No se gestionan eventos recurrentes ni de todo el día como casos especiales (PRD §7).

---

## Resumen de asunciones a rechequear antes de implementar ⚠️

El PRD deja varios puntos abiertos o sin especificar. El humano debe validarlos en refinamiento **antes** de comprometer la implementación:

1. **Ordenación del listado** (US-2.2, US-3.2): el criterio exacto de "relevancia para hoy" queda explícitamente a decisión del equipo (PRD §3.3).
2. **Zonas horarias** (US-5.2): la regla que relaciona la fecha límite de una tarea con la hora del evento debe definirse con cuidado (PRD §7). Riesgo alto.
3. **Sincronización inversa** (US-5.6): NO está comprometida; requiere spike técnico antes de decidir alcance (PRD §3.5 nota, §7).
4. **Comportamiento del evento al completar/archivar** (US-2.5, US-5.4): el PRD dice "se elimina o se marca según corresponda"; falta la regla concreta. El efecto de `archived` sobre el evento no está especificado.
5. **Quitar fecha a una tarea con evento** (US-5.3): comportamiento no detallado en el PRD.
6. **Eventos recurrentes y de todo el día** (US-5.2, US-5.6): señalados como riesgo de inflado de alcance (PRD §7); asumidos fuera de MVP salvo confirmación.
7. **Gestión de tokens al desconectar Google** (US-5.5): si se eliminan o solo se invalidan, y si se eliminan los eventos ya creados, no está especificado.
8. **Confirmación al borrar tarea** (US-2.4): no especificado si el borrado es directo o pide confirmación.
9. **Onboarding** (US-1.4): se asume que aparece solo tras el registro, no en cada login.
10. **Exportación con cero tareas** (US-4.1): comportamiento exacto (CSV solo con cabecera vs aviso) a confirmar.
11. **Paginación/búsqueda del listado** (US-2.2): no mencionadas en el PRD; se asumen fuera de MVP.
12. **Cierre de sesión multi-dispositivo** (US-1.3): no especificado.
13. **Dependencia de setup**: configuración de Google Cloud Console y revisión de permisos OAuth (PRD §7) debe completarse antes de probar la Épica 5 end-to-end.

---

## Non-goals globales del MVP (recordatorio del PRD §1)

Aplican transversalmente a todo el backlog:

- Equipos o tareas compartidas (FlowSync MVP es estrictamente individual).
- Sincronización con calendarios que no sean Google (Outlook, iCal: post-MVP).
- Notificaciones push o por email.
- Aplicación móvil nativa (solo web responsive).
- Etiquetas, proyectos o jerarquías de tareas / subtareas (post-MVP).
- Recordatorios configurables más allá de los del propio Google Calendar.
