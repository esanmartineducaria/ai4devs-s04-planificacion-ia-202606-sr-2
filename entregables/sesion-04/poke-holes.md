## Mi prompt
 para la user story Eliminar/marcar el evento al completar o borrar la tarea quiero que identifiques mas edge cases, supuestos implícitos, escenarios faltantes y dependencias o riesgos no mencionados, NO reescribas nada, solo listame por acá lo que falta o lo que asumiste

## La salida cruda
```
Acá va el análisis de US-5.4 — Eliminar/marcar el evento al completar o borrar la tarea. No reescribo nada, solo te listo lo que falta o lo que está asumido implícitamente.

  Edge cases faltantes

  1. Tarea sin evento asociado (sin fecha límite o creada con Google desconectado) que se completa/borra: no hay evento que eliminar. ¿Es no-op silencioso o se intenta y falla?
  2. Google desconectado en el momento de completar/borrar (pero la tarea sí tiene evento creado antes): ¿se queda el evento "huérfano" en el calendario? ¿Se encola para cuando reconecte?
  Choca con US-5.5 (al desconectar no se borran eventos).
  3. El evento fue borrado manualmente por el usuario en Google Calendar antes de completar/borrar la tarea: al intentar eliminarlo, Google devuelve 404/410. ¿Se trata como éxito (ya está borrado) o como error?
  4. La API de Google falla justo al borrar/marcar el evento: el PRD §3.5 cubre el guardado de la tarea ante fallos, pero esta historia no dice qué pasa con la operación de borrado del evento. ¿Se reintenta como en US-5.6? ¿Y si la tarea ya se borró localmente, cómo se reintenta borrar su evento si ya no existe el registro local que lo enlazaba?
  5. Borrado local exitoso + borrado del evento fallido: estado inconsistente (tarea no existe en FlowSync, evento sigue en Calendar). No hay definición de cómo se resuelve.
  6. Completar una tarea ya completada / borrar una ya borrada (doble acción, doble click, reintento del cliente): idempotencia no especificada.
  7. completed → reabrir a pending (revertir): si al completar se borró el evento, ¿reabrir lo recrea? Esta transición inversa ni se menciona.
  8. archived → pending (desarchivar): ¿reaparece el evento? Sin definir.
  9. Completar/borrar una tarea cuya fecha límite ya pasó: ¿el evento histórico (en el pasado) se borra igual? Quizá no aporta valor borrar eventos pasados.
  10. Operaciones masivas: completar/borrar varias tareas a la vez (si existiera selección múltiple). El comportamiento de sincronización en lote no se contempla.

  Supuestos implícitos (no declarados en la historia)

  11. Se asume que existe un enlace persistente y fiable tarea↔evento (algún ID del evento de Google guardado en FlowSync). Sin él, no se puede saber qué evento borrar/marcar. Esta  dependencia no está nombrada en la historia.
  12. Se asume que "marcar" el evento tiene un significado concreto en Google Calendar — pero Calendar no tiene un estado nativo de "completado" para eventos. "Marcar" probablemente implique cambiar título/color/descripción, lo cual no está definido.
  13. Se asume que la transición de estado y la operación sobre el evento ocurren juntas, pero no se define si el evento se toca de forma síncrona (bloqueando la respuesta al usuario) o   asíncrona.
  14. Se asume que el evento que se va a borrar sigue siendo el mismo que FlowSync creó (no fue movido a otro calendario por el usuario, ni duplicado).

  Escenarios faltantes

  15. Confirmación al usuario: ¿se le avisa de que al completar/borrar también desaparecerá de su calendario? Impacto de UX no contemplado.
  16. Feedback de fallo: si el evento no se pudo eliminar, ¿el usuario se entera o es totalmente silencioso (solo log)?
  17. Diferencia explícita de comportamiento entre los tres disparadores: borrar (elimina), completar (¿elimina o marca?), archivar (sin definir). La historia los mezcla pero no da una matriz clara estado→acción-sobre-evento.
  18. Multi-calendario: si el usuario tiene varios calendarios en Google, ¿en cuál estaba el evento y de cuál se borra?

  Dependencias y riesgos no mencionados

  19. Dependencia de US-5.6 (resiliencia/reintentos): el borrado/marcado del evento debería seguir la misma política de reintento y logging, pero la historia no lo enlaza explícitamente.
  20. Dependencia de US-5.5 (desconexión): conflicto directo — desconectar no borra eventos, pero completar/borrar sí. ¿Qué pasa con una tarea completada estando desconectado y luego se reconecta?
  21. Zonas horarias / eventos recurrentes / de todo el día (PRD §7): si un evento terminó siendo recurrente o de todo el día, borrarlo/marcarlo tiene casos especiales (borrar una instancia vs toda la serie) que el MVP da por fuera de alcance, pero la interacción con esta historia no se aclara.
  22. Rate limits de Google (PRD §7): ráfagas de completar/borrar muchas tareas pueden chocar con límites de la API.
  23. Consistencia eventual visible al usuario: si el borrado del evento es asíncrono, el evento puede seguir visible un rato en Calendar tras completar la tarea — expectativa del usuario no gestionada.
  24. Privacidad/seguridad (PRD §4): la operación de borrado debe usar el token del usuario correcto; riesgo de borrar evento del calendario equivocado si el enlace tarea↔evento↔usuario no está bien aislado.
```