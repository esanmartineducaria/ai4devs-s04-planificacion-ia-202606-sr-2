## ¿Qué te sorprendió del output de la IA?
Me sorprende lo bien que conectó los distintos flujos de acciones del usuario siendo user stories separadas, como por ejemplo que al ignorar el onboarding minimo uno usuario terminaría en su pantalla de listado vacío de tareas.
También la claridad del formato de salida, es muy facil de leer, y lo bien que dejó en claro lo que asumió y el "humano" tiene que revisar y confirmar o rechazar.

## ¿Qué falló o tuviste que corregir?
La verdad lo veo muy completo, lo estuve leyendo un buen rato y no salta nada al menos obvio a corregir. Si fuese un caso real de uso en mi proyecto quizás me resultaría menos difícil detectar cosas a corregir.

## ¿El patrón poke-holes te encontró algo que tú no habías visto?
Sí, claro, encontró muchas más cosas, pero al punto de que son detalles super finos del flujo que no estoy acostumbrada a documentar, suelo documentar más a alto nivel que sería más acorde al output original, pero al pedirle que busque más casos fue mucho más profundo.
Aunque también encontró cosas como el problema a la hora de eliminar múltiples tareas en bulk cosa que no está en ningun lado en el PRD, cuando la "confronté" me dijo esto:
```
❯ en el PRD se habla de eliminacion masiva de tareas?

● No. En el PRD no se menciona la eliminación masiva de tareas en ningún punto.

  La sección §3.2 (Gestión de tareas / CRUD) describe las operaciones siempre en singular y de una en una:

  - "Un usuario puede crear una tarea…"
  - "Un usuario puede borrar una tarea."
  - "Un usuario puede cambiar el estado de una tarea (por ejemplo, marcarla como completada)."

  No hay referencia a selección múltiple, borrado en lote, ni acciones masivas en ninguna sección (ni en §3.2, ni en §3.3 de organización/filtrado, ni en el glosario).

  Por lo tanto, el punto 10 de mi análisis anterior ("Operaciones masivas: completar/borrar varias tareas a la vez") fue una extrapolación mía, no algo respaldado por el PRD. Lo correcto es
  marcarlo explícitamente como fuera de alcance / no especificado y, si acaso, como una asunción a confirmar con el humano —no como un edge case que el MVP deba cubrir.

  Gracias por la verificación: me hace bien acotarme a lo que el documento realmente dice. ¿Querés que revise si algún otro de los edge cases que listé tampoco tiene base en el PRD?
```

Lo que me da la pauta de que podría haber sido más explícita con el prompt de "poke-holes" para recordarle que no salga de lo explícitamente definido en el PRD
