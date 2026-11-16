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