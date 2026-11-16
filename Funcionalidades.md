## Funcionalidades principales

**F-01 Gestión de la propuesta de memoria**

- HU-01 Enviar propuesta de tema (rol: Memorista)
- HU-02 Revisar propuesta inicial (rol: Profesor Guía)
- HU-03 Autorizar inicio del proceso (rol: Jefe de Carrera)
- HU-14 Editar y reenviar propuesta de tema rechazada (rol: Memorista)

**F-02 Seguimiento de entregables y avances**

- HU-04 Subir documento de avance (rol: Memorista)
- HU-05 Registrar retroalimentación de avance (rol: Profesor Guía)
- HU-06 Emitir comentarios técnicos (rol: Co-guía / Mentor)
- HU-11 Eliminar documento subido por error (rol: Memorista)
- HU-12 Evaluar y calificar entregable de avance (rol: Profesor Guía)

**F-03 Evaluación final y cierre**

- HU-07 Evaluar trabajo escrito final (rol: Correferente)
- HU-08 Otorgar visto bueno para examen (rol: Profesor Guía)
- HU-09 Generar reporte de estado (rol: Secretarías)
- HU-10 Validar cierre del proceso (rol: Jefe de Carrera)
- HU-13 Registrar nota de defensa de título (rol: Secretaría)

---

### F-01 — Gestión de la propuesta de memoria

- **OBJETIVO DE NEGOCIO:** Formalizar el inicio del proceso, asegurando que el tema de memoria propuesto cumple con los estándares exigidos (problema complejo de ingeniería, referencias bibliográficas correctas) antes de dar paso al desarrollo formal del Trabajo de Título.
- **Por qué es principal:** Sin esta funcionalidad, el memorista no tiene un mecanismo oficial para proponer su tema, y ni el profesor guía ni el jefe de carrera podrían dar el visto bueno inicial que exige el reglamento antes de iniciar TT2.
- **Se relaciona con:** Objetivo 3 (revisión y aprobación manual de la propuesta).
- **Roles involucrados:** Memorista, Profesor Guía, Jefe de Carrera.
- **HU que la componen:** HU-01, HU-02, HU-03.

### F-02 — Seguimiento de entregables y avances

- **OBJETIVO DE NEGOCIO:** Facilitar la entrega continua de documentos durante el desarrollo de la memoria y centralizar la retroalimentación técnica de los distintos profesores a lo largo de las etapas del proceso.
- **Por qué es principal:** Es el núcleo del proceso de desarrollo; sin esta funcionalidad no es posible hacer seguimiento a las ~600 horas de trabajo del alumno ni evaluar sus etapas intermedias (definición del problema, estado, propuesta de solución, validación).
- **Se relaciona con:** Objetivo 4 (registro y evaluación de entregables parciales).
- **Roles involucrados:** Memorista, Profesor Guía, Co-guía / Mentor.
- **HU que la componen:** HU-04, HU-05, HU-06, HU-11, HU-12.

### F-03 — Evaluación final y cierre

- **OBJETIVO DE NEGOCIO:** Consolidar la evaluación del documento final escrito, coordinar la validación administrativa y certificar formalmente que el proceso completo (TT1, TT2 y examen) se cerró cumpliendo todos los hitos exigidos.
- **Por qué es principal:** Garantiza el cierre formal del ciclo académico. Sin ella no se puede convocar a la comisión evaluadora, emitir el reporte que autoriza la defensa, ni cerrar oficialmente el proceso del alumno.
- **Se relaciona con:** Objetivo 1 (evaluación y defensa del trabajo de título).
- **Roles involucrados:** Correferente, Profesor Guía, Secretarías, Jefe de Carrera.
- **HU que la componen:** HU-07, HU-08, HU-09, HU-10, HU-13.