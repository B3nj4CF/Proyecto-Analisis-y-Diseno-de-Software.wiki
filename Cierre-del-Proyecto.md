# Cierre del Proyecto

## 1. Matriz de Trazabilidad

| HU | Modelado | Servicios | Issue | Evidencia en el código | Estado | Cómo se verifica |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HU-01 Enviar propuesta de tema** | Diagrama de secuencia (H2), Prototipo (H3) | S-01, S-02 | #3 | MR !1 (Rama master) | Terminada | Guía de prueba, paso 1: Crear propuesta y verificar estado "En revisión". |
| **HU-04 Subir documento de avance** | Diagrama de secuencia (H2), Prototipo (H3) | S-02, S-03, S-04, S-07 | #5 | MR !2 (Rama master) | Terminada | Guía de prueba, paso 2: Subir PDF de avance y ver estado "Pendiente de Revisión". |
| **HU-07 Evaluar trabajo escrito final** | Diagrama de secuencia (H2), Prototipo (H3) | S-02, S-04, S-05 | #8 | MR !3 (Rama master) | Terminada | Guía de prueba, paso 3: Registrar nota y verificar confirmación si es < 70. |
| **HU-14 Editar propuesta rechazada** | Incorporada en el H3, sin prototipo inicial | S-04 | #14 | MR !4 (Rama master) | Terminada | Guía de prueba, paso 4: Seleccionar propuesta rechazada, subir nuevo documento PDF de propuesta y verificar el cambio de estado. |

---

## 2. Resultados del Proyecto

### Alcance comprometido y entregado
*   **Alcance comprometido:** Nos propusimos sacar adelante las historias del Hito 2 (HU-01, HU-04, HU-07) y sumar la que nos pidieron en el Hito 3 (HU-14).
*   **Estado final:** Logramos entregar todas estas historias al 100%. Tenemos el flujo completo funcionando: desde que el alumno inscribe su memoria hasta que le ponen la nota final.

### Cumplimiento de los Criterios de Éxito del Hito 1
*   **Criterio 1.1 (Control de transición de etapas):** El sistema cambia los estados solito ("En revisión", "Aprobada", etc.) usando la API de Tramitación cada vez que se suben o evalúan avances.
*   **Criterio 2.1 (Revisión asincrónica):** Los profes pueden meterse cuando quieran, descargar los PDF y poner las notas usando la API de Entregables, sin tener que coordinar horarios con el alumno.
*   **Criterio 3.1 (Centralización de documentos):** Todos los PDF quedan bien guardados y ordenados por propuesta, y cualquiera con los permisos correctos puede consultarlos usando el servicio S-04.

### Cambios de alcance
*   **El salto a Microservicios:** Después de los comentarios del Hito 3, nos dimos cuenta de que tener todo junto no era buena idea. Separamos el backend en APIs distintas (Entregables, Tramitación, Validaciones), cada una con su propia base de datos PostgreSQL en Docker.
*   **Dejamos fuera la HU-02 del código:** Para no abarcar más de lo que podíamos apretar y asegurarnos de que la nueva HU-14 y la refactorización de la base de datos quedaran impecables, decidimos dejar la HU-02 solo como prototipo y no programarla.

### Trabajo pendiente
*   Nos quedaron en el tintero las historias más administrativas, como la HU-09 (Generar reporte de estado) y la HU-10 (Validar cierre del proceso). Para sacarlas adelante nos faltaría armar un microservicio extra que genere PDFs y hacerle unas vistas al Jefe de Carrera en el frontend.

---

## 3. Reflexión sobre el Proceso

### Valoración del resultado
Como equipo creemos que el proyecto fue **un éxito**. Logramos armar un producto que funciona bien para lo más crítico del negocio. Además, el salto forzado a microservicios nos sirvió muchísimo para aprender cosas nuevas y dejar una arquitectura mucho más decente y escalable.

### Lo que funcionó bien
*   **Docker y Microservicios:** Nos salvó la vida tener todo en contenedores separados. Hizo que desarrollar fuera más ordenado y que levantar el proyecto en nuestros computadores fuera tan fácil como correr un simple `docker-compose`.
*   **Matriz Valor/Esfuerzo:** Fue clave para no irnos por las ramas con funcionalidades secundarias y enfocarnos en lo que de verdad importaba al principio.
*   **Prototipar antes de codear:** Armar las pantallas antes de meter mano en React nos ayudó un montón a ponernos de acuerdo y entender bien cómo iba a navegar el usuario.

### Lo que se puede mejorar
*   **Testing y juntar el código antes:** Pecamos de no automatizar pruebas y de juntar el código (hacer *merges*) muy a última hora. Eso nos generó cuellos de botella feos al final.
*   **Calcular mejor los tiempos:** Subestimamos lo mucho que nos iba a costar separar las bases de datos. Eso nos comió tiempo que podríamos haber usado para las historias que quedaron pendientes.

### Análisis de causas
*   **El enredo con la BD en el Hito 3:** El ayudante nos cobró caro tener una sola base de datos centralizada. Esto pasó porque al principio no investigamos bien cómo funcionaba el patrón de persistencia en microservicios, lo que nos obligó a rehacer un montón de cosas en el Hito 4.
*   **Conflictos de Git a última hora:** En el cierre tuvimos dolores de cabeza juntando ramas (como cuando quisimos fusionar la HU-11 y HU-14 con master). Esto nos pasó por la mala costumbre de trabajar en ramas aisladas por mucho tiempo sin traer los cambios de `master` seguido, lo que nos quitó agilidad justo cuando más la necesitábamos.