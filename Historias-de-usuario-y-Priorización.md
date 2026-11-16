### F-01 — Gestión de la propuesta de memoria (TT1)

**HU-01: Enviar propuesta de tema**

- **Descripción:** Como Pre-memorista, quiero enviar mi ficha de propuesta de tema, para iniciar formalmente el proceso de Trabajo de Título 1 (TT1).
- **Valor para el negocio:** Formaliza el inicio del proceso, proporcionando el documento base necesario para que los profesores y directivos evalúen la pertinencia del problema de ingeniería propuesto.
- **Criterios de Aceptación:**
    - Dado un Pre-memorista con una propuesta redactada, cuando envía la ficha con el problema complejo de ingeniería y las referencias, entonces el sistema registra la propuesta en estado "En revisión".
    - Dado un envío de propuesta en proceso, cuando el sistema evalúa los datos ingresados, entonces verifica que todos los campos obligatorios (resumen, objetivos, bibliografía) estén completos antes de guardar el registro.
    - Dado el envío de una propuesta, cuando faltan campos obligatorios, entonces el sistema deniega el registro y notifica al estudiante sobre la información faltante.

**HU-02: Revisar propuesta inicial**

- **Descripción:** Como Profesor Guía, quiero revisar la propuesta pre-evaluada, para verificar mediante la rúbrica que cumple con los estándares exigidos.
- **Valor para el negocio:** Actúa como un filtro de calidad académico temprano, evitando que el alumno invierta tiempo en un tema que no cumple con los requisitos del Departamento.
- **Criterios de Aceptación:**
    - Dado un Profesor Guía evaluando una propuesta en estado "En revisión", cuando accede al registro del memorista, entonces el sistema despliega el documento de la propuesta junto con la rúbrica de evaluación manual.
    - Dado un Profesor Guía conforme con la propuesta, cuando registra su aprobación, entonces el sistema actualiza el estado del documento a "Aprobada por Guía".
    - Dado un Profesor Guía que detecta deficiencias, cuando rechaza la propuesta, entonces el sistema exige obligatoriamente el registro de observaciones y notifica al memorista.

**HU-03: Autorizar inicio del proceso**

- **Descripción:** Como Jefe de Carrera, quiero poner la firma final a las propuestas visadas por el guía, para autorizar formalmente el desarrollo de la memoria (TT2).
- **Valor para el negocio:** Otorga la validación administrativa final que el reglamento exige para reconocer al alumno oficialmente como memorista en etapa de desarrollo (TT2).
- **Criterios de Aceptación:**
    - Dado un Jefe de Carrera revisando propuestas aprobadas por los guías, cuando autoriza el inicio, entonces el sistema actualiza el registro oficial del estudiante para el semestre en curso.
    - Dado un Jefe de Carrera intentando autorizar un proceso, cuando la propuesta aún no tiene el estado "Aprobada por Guía", entonces el sistema bloquea la acción.
    - Dada la autorización exitosa de una propuesta, cuando se registra la firma final, entonces el sistema asocia oficialmente al estudiante con su Profesor Guía y habilita el entorno de TT2 cambiando el estado a "Autorizada".

**HU-14: Editar y reenviar propuesta de tema rechazada**

- **Descripción:** Como Memorista, quiero editar la información de mi propuesta de tema previamente rechazada, para subsanar las observaciones dejadas por el Profesor Guía y volver a someterla a revisión sin tener que llenar el formulario desde cero.
- **Valor para el negocio:** Agiliza el proceso de iteración inicial (TT1), mejorando la experiencia del estudiante y manteniendo la trazabilidad del mismo registro en lugar de generar propuestas duplicadas en la base de datos.
- **Criterios de Aceptación:**
    - Dado un Memorista con una propuesta en estado "Rechazada por Guía", cuando accede al detalle de su propuesta, entonces el sistema habilita la edición de los campos (título, problema, objetivos, etc.) y muestra las observaciones previas del profesor.
    - Dada la edición de una propuesta rechazada, cuando el Memorista guarda y envía los cambios, entonces el sistema actualiza el estado de la propuesta nuevamente a "En revisión".
    - Dado un Memorista con una propuesta en estado "Aprobada por Guía" o "Autorizada", cuando intenta modificar los datos, entonces el sistema bloquea el formulario manteniéndolo estrictamente en modo de solo lectura.

---

### F-02 — Seguimiento de entregables y avances (TT2)

**HU-04: Subir documento de avance**

- **Descripción:** Como Memorista, quiero subir mis entregables de forma asincrónica, para evidenciar mi progreso en las etapas del desarrollo (definición, estado del arte, solución, validación).
- **Valor para el negocio:** Permite la trazabilidad de las ~600 horas de trabajo del estudiante y centraliza los entregables para su evaluación continua, evitando la pérdida de información en correos.
- **Criterios de Aceptación:**
    - Dado un Memorista con propuesta en estado Autorizada en TT2, cuando sube un documento al sistema, entonces el sistema asocia dicho archivo a la etapa correspondiente.
    - Dado un documento de avance subido exitosamente, cuando el sistema lo procesa, entonces registra y persiste la fecha y hora exacta de la entrega en el historial del memorista.
    - Dado un Memorista realizando una entrega, cuando finaliza la carga del archivo, entonces el sistema actualiza el estado del entregable a "Pendiente de Revisión" y alerta al Profesor Guía y al Co-guía/Mentor.

**HU-05: Registrar retroalimentación de avance**

- **Descripción:** Como Profesor Guía, quiero registrar retroalimentación sobre los documentos, para orientar al memorista a lo largo de los semestres de trabajo.
- **Valor para el negocio:** Garantiza el acompañamiento académico obligatorio del profesor, dejando registro auditable de las correcciones solicitadas en cada etapa.
- **Criterios de Aceptación:**
    - Dado un Profesor Guía evaluando un avance en estado "Pendiente de Revisión", cuando ingresa su retroalimentación, entonces el sistema enlaza los comentarios directamente a la iteración del entregable específico.
    - Dado el registro exitoso de una retroalimentación, cuando esta se guarda, entonces el sistema actualiza el estado del entregable a "Revisado".
    - Dado un Profesor Guía interactuando con el sistema, cuando intenta comentar un entregable perteneciente a un memorista que no tiene asignado, entonces el sistema deniega los permisos de escritura.

**HU-06: Emitir comentarios técnicos**

- **Descripción:** Como Co-guía o Mentor, quiero emitir comentarios técnicos, para aportar una perspectiva complementaria al desarrollo.
- **Valor para el negocio:** Enriquece la calidad de la memoria al integrar la visión de especialistas externos o de otras áreas, sin interrumpir el flujo de aprobación principal.
- **Criterios de Aceptación:**
    - Dado un Co-guía o Mentor asignado oficialmente a una memoria, cuando ingresa al sistema, entonces el sistema le otorga permisos de lectura sobre todos los avances de ese memorista.
    - Dado un Co-guía emitiendo retroalimentación, cuando guarda su comentario, entonces el sistema lo registra y lo etiqueta con su rol para diferenciarlo de las directrices del Profesor Guía.
    - Dado un Co-guía intentando cambiar el estado de un entregable a "Revisado", cuando ejecuta la acción, entonces el sistema la rechaza alertando que solo el Profesor Guía tiene los permisos para realizar esta acción.

**HU-11: Eliminar documento subido por error**

- **Descripción:** Como Memorista, quiero eliminar un documento de avance que acabo de subir, para poder reemplazarlo por el archivo correcto en caso de haberme equivocado.
- **Valor para el negocio:** Evita reprobaciones injustas y confusiones al permitir que el estudiante corrija un error de carga antes de que el profesor comience a evaluar.
- **Criterios de Aceptación:**
    - Dado un Memorista en la vista de sus entregables, cuando el documento recién subido está en estado "Pendiente de Revisión", entonces el sistema muestra un botón para eliminar el archivo.
    - Dado un Memorista que presiona eliminar, cuando el sistema pide confirmación y el usuario acepta, entonces el archivo se borra de la base de datos y se habilita nuevamente la opción de subida.
    - Dado un documento que ya fue evaluado por el profesor (estado "Revisado"), cuando el Memorista visualiza el entregable, entonces el sistema oculta el botón de eliminar y bloquea cualquier intento de borrado.

**HU-12: Evaluar y calificar entregable de avance**

- **Descripción:** Como Profesor Guía, quiero registrar la evaluación formal (Aprobado/Rechazado/Con observaciones) de un documento de avance, para determinar si el alumno cumple con los requisitos de la etapa.
- **Valor para el negocio:** Formaliza la evaluación de los entregables, permitiendo que el sistema determine si el memorista puede avanzar a la siguiente fase o debe repetir la entrega.
- **Criterios de Aceptación:**
    - Dado un Profesor Guía revisando un avance, cuando emite su retroalimentación, entonces el sistema le exige seleccionar un estado de evaluación final.
    - Dado un entregable calificado como "Rechazado", cuando se guarda la evaluación, entonces el sistema notifica al Memorista que debe subir una nueva versión.
    - Dado un entregable calificado como "Aprobado", cuando el sistema registra el estado, entonces habilita visualmente la siguiente fase del desarrollo.

---

### F-03 — Evaluación final y cierre

**HU-07: Evaluar trabajo escrito final**

- **Descripción:** Como Correferente, quiero evaluar el documento escrito final, para emitir mi calificación y observaciones de forma previa a la defensa de título.
- **Valor para el negocio:** Provee la evaluación independiente, objetiva y calificada que requiere el reglamento antes de permitir que un alumno se presente al examen de título.
- **Criterios de Aceptación:**
    - Dado un Correferente habilitado para un memorista, cuando ingresa la evaluación del trabajo final, entonces el sistema persiste su calificación y retroalimentación en la ficha del proceso.
    - Dado el proceso de inicio de TT2, cuando el guía principal está catalogado como Mentor externo, entonces el sistema fuerza la asignación obligatoria del Correferente antes de permitir avances.
    - Dado un Correferente registrando su evaluación, cuando la calificación ingresada es menor a 70, entonces el sistema despliega una alerta de reprobación que requiere confirmación explícita.

**HU-08: Otorgar visto bueno para examen**

- **Descripción:** Como Profesor Guía, quiero otorgar el visto bueno final al trabajo, para autorizar que se convoque a la comisión evaluadora.
- **Valor para el negocio:** Es el hito de control final del responsable académico del alumno, asegurando que todas las correcciones previas fueron subsanadas antes de la presentación pública.
- **Criterios de Aceptación:**
    - Dado un Profesor Guía evaluando el cierre, cuando intenta otorgar el visto bueno, entonces el sistema verifica internamente que existan las evaluaciones aprobadas del Guía y del Correferente.
    - Dado el otorgamiento del visto bueno, cuando este se confirma, entonces el sistema cambia el estado global de la memoria a "Habilitado para Defensa".
    - Dado un trabajo con estado "Habilitado para Defensa", cuando cambia su estado, entonces el sistema notifica automáticamente a Secretaría.

**HU-09: Generar reporte de estado**

- **Descripción:** Como Secretaría, quiero consolidar las calificaciones y antecedentes, para generar el reporte final que exige la reglamentación.
- **Valor para el negocio:** Automatiza la consolidación de notas y estados, reduciendo la carga administrativa de las secretarías al momento de preparar las comisiones evaluadoras.
- **Criterios de Aceptación:**
    - Dada una Secretaría ingresando notas para un proceso "Habilitado para Defensa", cuando registra las calificaciones oral y escrita, entonces el sistema calcula automáticamente la ponderación final.
    - Dada una memoria con las notas ingresadas, cuando la Secretaría genera el reporte de estado, entonces el sistema emite un documento consolidado con el historial académico del proceso.
    - Dada una Secretaría intentando cerrar el proceso, cuando intenta cambiar el estado a "Cerrado", entonces el sistema bloquea la acción indicando que es potestad exclusiva del Jefe de Carrera.

**HU-10: Validar cierre del proceso**

- **Descripción:** Como Jefe de Carrera, quiero validar formalmente el ciclo completo del alumno, para cerrar oficialmente su proceso de titulación.
- **Valor para el negocio:** Certifica administrativamente que el estudiante ha cumplido todos los hitos (TT1, TT2 y Defensa), bloqueando modificaciones futuras y permitiendo el inicio del trámite de titulación.
- **Criterios de Aceptación:**
    - Dado un Jefe de Carrera revisando un proceso con reporte generado por Secretaría, cuando aprueba la finalización, entonces el sistema permite cambiar el estado de la memoria a "Cerrado".
    - Dado un proceso en estado "Cerrado", cuando cualquier rol intenta modificar documentos o notas, entonces el sistema mantiene el registro en modo de solo lectura.
    - Dado un Jefe de Carrera intentando cerrar un proceso, cuando faltan firmas de la comisión, entonces el sistema bloquea la acción de cierre y alerta sobre los pasos pendientes.

**HU-13: Registrar nota de defensa de título**

- **Descripción:** Como Secretaría, quiero ingresar la calificación obtenida por el alumno en su examen de defensa oral, para que el sistema calcule la nota final ponderada antes del cierre.
- **Valor para el negocio:** Garantiza que la plataforma refleje el modelo de evaluación institucional (40% oral, 60% escrito) necesario para determinar la aprobación definitiva.
- **Criterios de Aceptación:**
    - Dada una memoria en estado "Habilitado para Defensa", cuando la Secretaría ingresa la nota del examen oral, entonces el sistema calcula automáticamente la calificación final ponderada.
    - Dada una calificación final calculada, cuando esta es menor a 70, entonces el sistema bloquea la opción de aprobar el proceso y emite una alerta de reprobación.
    - Dada una nota de defensa registrada exitosamente, cuando se guarda en el sistema, entonces se habilita la opción para que el Jefe de Carrera realice el cierre oficial.

<h2>Matriz valor/esfuerzo</h2>
<p>Para la priorización se utilizaron los siguientes cuadrantes:</p>
<ol>
<li><strong>Hacer primero:</strong> alto valor y bajo esfuerzo.</li>
<li><strong>Planificar:</strong> alto valor y alto esfuerzo.</li>
<li><strong>Si existe capacidad:</strong> bajo valor y bajo esfuerzo.</li>
<li><strong>Postergar:</strong> bajo valor y alto esfuerzo.</li>
</ol>

HU | Funcionalidad | Rol | Valor | Esfuerzo | Cuadrante | Justificación
-- | -- | -- | -- | -- | -- | --
HU-01 Enviar propuesta de tema | F-01 | Memorista | Alto | Bajo | 1 | Permite iniciar formalmente el proceso de memoria y dejar registrada la propuesta. Es un registro inicial directo. Se relaciona con el Objetivo 3 del Hito 1.
HU-02 Revisar propuesta inicial | F-01 | Profesor Guía | Alto | Bajo | 1 | Crucial para que el estudiante avance. Su implementación es de bajo esfuerzo ya que actualiza el estado de un documento existente. Se relaciona con el Objetivo 3.
HU-03 Autorizar inicio del proceso | F-01 | Jefe de Carrera | Alto | Alto | 2 | Crítica para habilitar el entorno de TT2, pero requiere mayor esfuerzo lógico al cambiar ciclos académicos y generar notificaciones. Forma parte del flujo asociado al Objetivo 3.
HU-04 Subir documento de avance | F-02 | Memorista | Alto | Bajo | 1 | Es la acción central del desarrollo (TT2). A nivel técnico es una subida de archivo estándar con registro de fecha y hora. Se relaciona con el Objetivo 4 del Hito 1.
HU-05 Registrar retroalimentación de avance | F-02 | Profesor Guía | Alto | Alto | 2 | Aporta alto valor al seguimiento, pero exige esfuerzo al enlazar comentarios a iteraciones específicas de archivos y manejar permisos de escritura. Se relaciona con el Objetivo 4.
HU-06 Emitir comentarios técnicos | F-02 | Co-guía / Mentor | Bajo | Bajo | 3 | Aporta una perspectiva complementaria útil, pero el proceso puede continuar sin ella. Implementar permisos de lectura es de bajo esfuerzo. Se relaciona con el Objetivo 4.
HU-07 Evaluar trabajo escrito final | F-03 | Correferente | Alto | Alto | 2 | Necesaria para habilitar la defensa. Involucra validaciones complejas como alertas de reprobación y confirmaciones explícitas. Se relaciona con el Objetivo 1 del Hito 1.
HU-08 Otorgar visto bueno para el examen | F-03 | Profesor Guía | Alto | Alto | 2 | Vital para el cierre. Requiere que el sistema valide internamente que las evaluaciones previas estén completas. Se relaciona con el Objetivo 1.
HU-09 Generar reporte de estado | F-03 | Secretaría | Alto | Alto | 2 | Permite reunir calificaciones en un reporte final. Requiere esfuerzo para calcular ponderaciones automáticamente. Se relaciona con el Objetivo 1.
HU-10 Validar cierre del proceso | F-03 | Jefe de Carrera | Alto | Alto | 2 | Cierra formalmente el proceso. Alto esfuerzo por requerir bloqueo de escritura global para auditar el sistema. Se relaciona con el Objetivo 1.
HU-11 Eliminar documento subido por error | F-02 | Memorista | Bajo | Bajo | 3 | Evita reprobaciones por equivocaciones del usuario. Implementar el borrado del archivo es de bajo esfuerzo técnico.
HU-12 Evaluar y calificar entregable de avance | F-02 | Profesor Guía | Alto | Bajo | 1 | Formaliza la revisión. De alto valor para el negocio y bajo esfuerzo técnico (actualizar estado).
HU-13 Registrar nota de defensa de título | F-03 | Secretaría | Alto | Bajo | 1 | Vital para ponderar la nota final antes del cierre. Registro de bajo esfuerzo.
HU-14 Editar y reenviar propuesta de tema rechazada | F-01 | Memorista | Alto | Bajo | 1 | Agiliza el proceso de TT1 y permite corregir errores sin rehacer registros desde cero. Su implementación es de bajo esfuerzo (un endpoint PUT/PATCH).


<p>Sobre la línea de corte quedan las tres historias seleccionadas para la etapa siguiente. Esta selección cubre las tres funcionalidades principales del sistema, asegurando que se diseñe el ciclo de vida completo del proceso de memoria (desde el inicio hasta la evaluación previa a la defensa).</p>
<hr>
<h2>Historias seleccionadas para la etapa siguiente</h2>
<p>A partir de la matriz valor/esfuerzo y del mapa de historias se seleccionaron las siguientes HU:</p>
<ul>
<li><strong>HU-01: Enviar propuesta de tema</strong></li>
<li><strong>HU-04: Subir documento de avance</strong></li>
<li><strong>HU-07: Evaluar trabajo escrito final</strong></li>
</ul>
<p>Se seleccionó una historia de cada funcionalidad principal para cubrir las distintas etapas del proceso: el inicio de la memoria (F-01), el seguimiento del desarrollo de TT2 (F-02) y la evaluación previa a la defensa (F-03).</p>
<p>Las historias HU-01 y HU-04 presentan un valor alto para el negocio y un esfuerzo relativo bajo, ubicándose en el Cuadrante 1 de la matriz. Por su parte, la HU-07 se ubica en el Cuadrante 2 (Planificar) al requerir mayor esfuerzo, pero su selección para esta etapa se justifica por ser una acción crítica y estrictamente necesaria para validar el flujo del cierre del proceso.</p>
<h3>HU-01 — Enviar propuesta de tema</h3>
<p>Corresponde al inicio absoluto del proceso dentro del sistema. Sin una propuesta registrada no es posible realizar su revisión, aprobación ni continuar posteriormente con TT2. Tiene un valor alto porque habilita las acciones subsecuentes y su esfuerzo técnico es bajo, siendo un registro directo. Es la historia fundacional de F-01.</p>
<h3>HU-04 — Subir documento de avance</h3>
<p>Corresponde a la acción principal e iterativa durante el desarrollo de TT2. Permite que el memorista registre sus entregables para que puedan ser revisados posteriormente. Tiene un valor alto por ser el núcleo del seguimiento del trabajo, y su esfuerzo inicial se considera bajo en relación con funcionalidades que cruzan y calculan datos. Es el pilar inicial de F-02.</p>
<h3>HU-07 — Evaluar trabajo escrito final</h3>
<p>Representa una de las acciones críticas antes de que el trabajo pueda avanzar hacia la defensa. Permite al Correferente evaluar el documento final y dejar registrada su calificación. Tiene un valor alto porque su evaluación es estrictamente necesaria para las validaciones posteriores, y su esfuerzo se considera bajo frente a las historias de cierre administrativo que consolidan el proceso completo. Es la historia de mayor prioridad dentro de F-03.</p>
<h3>Historias de alta prioridad no seleccionadas</h3>
<p>Historias como HU-02, HU-03, HU-05 y HU-08 también poseen un alto valor para el proceso.</p>
<p>Si bien la HU-02 se ubica en el Cuadrante 1, no fue seleccionada para la etapa siguiente, ya que se optó por elegir una historia representativa de cada funcionalidad. De este modo, se busca abarcar el proceso completo, desde la propuesta hasta el cierre, en lugar de concentrar el alcance en una sola parte del flujo.</p>
<p>Por otro lado, historias críticas como HU-03, HU-08, HU-09 y HU-10 fueron ubicadas en el Cuadrante 2 (Planificar) debido a que su esfuerzo de implementación es significativamente mayor. Involucran complejas reglas de negocio, cruce de notas, cálculos automáticos de ponderación y bloqueos de auditoría. Todas estas historias seguirán formando parte fundamental del backlog y se planificarán para las iteraciones siguientes.</p>
<h2>LINK Matriz y Mapa</h2>
<ul>
<li><a href="https://miro.com/welcomeonboard/elhIUkdKY2pZMzBUSGQ1OHZYdTVFVWFEZUJiMUlkK2lTcEJTd0hTek4vdUhLQ1ZLeHY2OEZReVBTNitSY1pwdUdJYWFHYkgrVjZMVEloN052ellESmN0OEdNcG03MDczYkVJZWk5TTVWTS9nR0hHaUlBSjUrOUU5a0hkYTlJR3lzVXVvMm53MW9OWFg5bkJoVXZxdFhRPT0hdjE=?share_link_id=815681843060">Matriz</a></li>
</ul>
<!-- notionvc: ec91e390-04c6-4a17-a19b-35bbbf934826 --><!--EndFragment-->
</body>
</html># **Priorización**

## Matriz valor/esfuerzo

Para la priorización se utilizaron los siguientes cuadrantes:

1. **Hacer primero:** alto valor y bajo esfuerzo.
2. **Planificar:** alto valor y alto esfuerzo.
3. **Si existe capacidad:** bajo valor y bajo esfuerzo.
4. **Postergar:** bajo valor y alto esfuerzo.

| HU | Funcionalidad | Rol | Valor | Esfuerzo | Cuadrante | Justificación |
| --- | --- | --- | --- | --- | --- | --- |
| HU-01 Enviar propuesta de tema | F-01 | Memorista | Alto | Bajo | 1 | Permite iniciar formalmente el proceso de memoria y dejar registrada la propuesta. Es un registro inicial directo. Se relaciona con el Objetivo 3 del Hito 1. |
| HU-02 Revisar propuesta inicial | F-01 | Profesor Guía | Alto | Bajo | 1 | Crucial para que el estudiante avance. Su implementación es de bajo esfuerzo ya que actualiza el estado de un documento existente. Se relaciona con el Objetivo 3. |
| HU-03 Autorizar inicio del proceso | F-01 | Jefe de Carrera | Alto | Alto | 2 | Crítica para habilitar el entorno de TT2, pero requiere mayor esfuerzo lógico al cambiar ciclos académicos y generar notificaciones. Forma parte del flujo asociado al Objetivo 3. |
| HU-04 Subir documento de avance | F-02 | Memorista | Alto | Bajo | 1 | Es la acción central del desarrollo (TT2). A nivel técnico es una subida de archivo estándar con registro de fecha y hora. Se relaciona con el Objetivo 4 del Hito 1. |
| HU-05 Registrar retroalimentación de avance | F-02 | Profesor Guía | Alto | Alto | 2 | Aporta alto valor al seguimiento, pero exige esfuerzo al enlazar comentarios a iteraciones específicas de archivos y manejar permisos de escritura. Se relaciona con el Objetivo 4. |
| HU-06 Emitir comentarios técnicos | F-02 | Co-guía / Mentor | Bajo | Bajo | 3 | Aporta una perspectiva complementaria útil, pero el proceso puede continuar sin ella. Implementar permisos de lectura es de bajo esfuerzo. Se relaciona con el Objetivo 4. |
| HU-07 Evaluar trabajo escrito final | F-03 | Correferente | Alto | Alto | 2 | Necesaria para habilitar la defensa. Involucra validaciones complejas como alertas de reprobación y confirmaciones explícitas. Se relaciona con el Objetivo 1 del Hito 1. |
| HU-08 Otorgar visto bueno para el examen | F-03 | Profesor Guía | Alto | Alto | 2 | Vital para el cierre. Requiere que el sistema valide internamente que las evaluaciones previas estén completas. Se relaciona con el Objetivo 1. |
| HU-09 Generar reporte de estado | F-03 | Secretaría | Alto | Alto | 2 | Permite reunir calificaciones en un reporte final. Requiere esfuerzo para calcular ponderaciones automáticamente. Se relaciona con el Objetivo 1. |
| HU-10 Validar cierre del proceso | F-03 | Jefe de Carrera | Alto | Alto | 2 | Cierra formalmente el proceso. Alto esfuerzo por requerir bloqueo de escritura global para auditar el sistema. Se relaciona con el Objetivo 1. |
| HU-11 Eliminar documento subido por error | F-02 | Memorista | Bajo | Bajo | 3 | Evita reprobaciones por equivocaciones del usuario. Implementar el borrado del archivo es de bajo esfuerzo técnico. |
| HU-12 Evaluar y calificar entregable de avance | F-02 | Profesor Guía | Alto | Bajo | 1 | Formaliza la revisión. De alto valor para el negocio y bajo esfuerzo técnico (actualizar estado). |
| HU-13 Registrar nota de defensa de título | F-03 | Secretaría | Alto | Bajo | 1 | Vital para ponderar la nota final antes del cierre. Registro de bajo esfuerzo. |
| HU-14 Editar y reenviar propuesta de tema rechazada | F-01 | Memorista | Alto | Bajo | 1 | Agiliza el proceso de TT1 y permite corregir errores sin rehacer registros desde cero. Su implementación es de bajo esfuerzo (un endpoint PUT/PATCH). |

### Distribución de las historias

!image.png

#### Cuadrante 1 — Hacer primero

**Alto valor / Bajo esfuerzo**

- HU-01 Enviar propuesta de tema
- HU-02 Revisar propuesta inicial
- HU-04 Subir documento de avance
- HU-12 Evaluar y calificar entregable de avance
- HU-13 Registrar nota de defensa de título
- HU-14 Editar y reenviar propuesta de tema rechazada

#### Cuadrante 2 — Planificar

**Alto valor / Alto esfuerzo**

- HU-03 Autorizar inicio del proceso
- HU-05 Registrar retroalimentación de avance
- HU-07 Evaluar trabajo escrito final
- HU-08 Otorgar visto bueno para el examen
- HU-09 Generar reporte de estado
- HU-10 Validar cierre del proceso

#### Cuadrante 3 — Si existe capacidad

**Bajo valor / Bajo esfuerzo**

- HU-06 Emitir comentarios técnicos
- HU-11 Eliminar documento subido por error

#### Cuadrante 4 — Postergar

**Bajo valor / Alto esfuerzo**

- No se identificaron historias en este cuadrante.

---

## Mapa de historias de usuario

El mapa organiza las historias según las tres funcionalidades principales del sistema y sigue el flujo general del proceso: propuesta de memoria, seguimiento de TT2 y evaluación final.

| F-01 Gestión de la propuesta de memoria | F-02 Seguimiento de entregables y avances | F-03 Evaluación final y cierre |
| --- | --- | --- |
| **HU-01 Enviar propuesta de tema [Memorista]** | **HU-04 Subir documento de avance [Memorista]** | **HU-07 Evaluar trabajo escrito final [Correferente]** |
| **LÍNEA DE CORTE — ETAPA SIGUIENTE** | **LÍNEA DE CORTE — ETAPA SIGUIENTE** | **LÍNEA DE CORTE — ETAPA SIGUIENTE** |
| HU-02 Revisar propuesta inicial [Profesor Guía] | HU-05 Registrar retroalimentación de avance [Profesor Guía] | HU-08 Otorgar visto bueno para examen [Profesor Guía] |
| HU-03 Autorizar inicio del proceso [Jefe de Carrera] | HU-12 Evaluar y calificar entregable de avance [Profesor Guía] | HU-13 Registrar nota de defensa de título [Secretaría] |
| HU-14 Editar y reenviar propuesta rechazada [Memorista] | HU-06 Emitir comentarios técnicos [Co-guía / Mentor] | HU-09 Generar reporte de estado [Secretaría] |
|  | HU-11 Eliminar documento subido por error [Memorista] | HU-10 Validar cierre del proceso [Jefe de Carrera] |

Sobre la línea de corte quedan las tres historias seleccionadas para la etapa siguiente. Esta selección cubre las tres funcionalidades principales del sistema, asegurando que se diseñe el ciclo de vida completo del proceso de memoria (desde el inicio hasta la evaluación previa a la defensa).

---

## Historias seleccionadas para la etapa siguiente

A partir de la matriz valor/esfuerzo y del mapa de historias se seleccionaron las siguientes HU:

- **HU-01: Enviar propuesta de tema**
- **HU-04: Subir documento de avance**
- **HU-07: Evaluar trabajo escrito final**

Se seleccionó una historia de cada funcionalidad principal para cubrir las distintas etapas del proceso: el inicio de la memoria (F-01), el seguimiento del desarrollo de TT2 (F-02) y la evaluación previa a la defensa (F-03).

Las historias HU-01 y HU-04 presentan un valor alto para el negocio y un esfuerzo relativo bajo, ubicándose en el Cuadrante 1 de la matriz. Por su parte, la HU-07 se ubica en el Cuadrante 2 (Planificar) al requerir mayor esfuerzo, pero su selección para esta etapa se justifica por ser una acción crítica y estrictamente necesaria para validar el flujo del cierre del proceso.

### HU-01 — Enviar propuesta de tema

Corresponde al inicio absoluto del proceso dentro del sistema. Sin una propuesta registrada no es posible realizar su revisión, aprobación ni continuar posteriormente con TT2. Tiene un valor alto porque habilita las acciones subsecuentes y su esfuerzo técnico es bajo, siendo un registro directo. Es la historia fundacional de F-01.

### HU-04 — Subir documento de avance

Corresponde a la acción principal e iterativa durante el desarrollo de TT2. Permite que el memorista registre sus entregables para que puedan ser revisados posteriormente. Tiene un valor alto por ser el núcleo del seguimiento del trabajo, y su esfuerzo inicial se considera bajo en relación con funcionalidades que cruzan y calculan datos. Es el pilar inicial de F-02.

### HU-07 — Evaluar trabajo escrito final

Representa una de las acciones críticas antes de que el trabajo pueda avanzar hacia la defensa. Permite al Correferente evaluar el documento final y dejar registrada su calificación. Tiene un valor alto porque su evaluación es estrictamente necesaria para las validaciones posteriores, y su esfuerzo se considera bajo frente a las historias de cierre administrativo que consolidan el proceso completo. Es la historia de mayor prioridad dentro de F-03.

### Historias de alta prioridad no seleccionadas

Historias como HU-02, HU-03, HU-05 y HU-08 también poseen un alto valor para el proceso.

Si bien la HU-02 se ubica en el Cuadrante 1, no fue seleccionada para la etapa siguiente, ya que se optó por elegir una historia representativa de cada funcionalidad. De este modo, se busca abarcar el proceso completo, desde la propuesta hasta el cierre, en lugar de concentrar el alcance en una sola parte del flujo.

Por otro lado, historias críticas como HU-03, HU-08, HU-09 y HU-10 fueron ubicadas en el Cuadrante 2 (Planificar) debido a que su esfuerzo de implementación es significativamente mayor. Involucran complejas reglas de negocio, cruce de notas, cálculos automáticos de ponderación y bloqueos de auditoría. Todas estas historias seguirán formando parte fundamental del backlog y se planificarán para las iteraciones siguientes.

## LINK [Matriz](https://miro.com/welcomeonboard/elhIUkdKY2pZMzBUSGQ1OHZYdTVFVWFEZUJiMUlkK2lTcEJTd0hTek4vdUhLQ1ZLeHY2OEZReVBTNitSY1pwdUdJYWFHYkgrVjZMVEloN052ellESmN0OEdNcG03MDczYkVJZWk5TTVWTS9nR0hHaUlBSjUrOUU5a0hkYTlJR3lzVXVvMm53MW9OWFg5bkJoVXZxdFhRPT0hdjE=?share_link_id=815681843060) y Mapa

- Matriz