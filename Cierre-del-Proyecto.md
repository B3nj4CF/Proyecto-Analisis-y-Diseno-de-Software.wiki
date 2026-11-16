# Cierre del Proyecto

## 1. Matriz de Trazabilidad

| HU | Modelado | Servicios | Issue | Evidencia en el código | Estado | Cómo se verifica |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HU-01 Enviar propuesta de tema** | Diagrama de secuencia (H2), Prototipo (H3) | S-01, S-02 | #3 | MR !<numero_mr> (Rama master) | Terminada | Guía de prueba, paso 1: Crear propuesta y verificar estado "En revisión". |
| **HU-04 Subir documento de avance** | Diagrama de secuencia (H2), Prototipo (H3) | S-02, S-03, S-04, S-07 | #5 | MR !<numero_mr> (Rama master) | Terminada | Guía de prueba, paso 2: Subir PDF de avance y ver estado "Pendiente de Revisión". |
| **HU-07 Evaluar trabajo escrito final** | Diagrama de secuencia (H2), Prototipo (H3) | S-02, S-04, S-05 | #8 | MR !<numero_mr> (Rama master) | Terminada | Guía de prueba, paso 3: Registrar nota y verificar confirmación si es < 70. |
| **HU-14 Editar propuesta rechazada** | Incorporada en el H3, sin prototipo inicial | S-04 | #<numero_issue> | MR !<numero_mr> (Rama master) | Terminada | Guía de prueba, paso 4: <indicar cómo se prueba la edición>. |

---

## 2. Resultados del Proyecto

### Alcance comprometido y entregado
*   **Alcance comprometido:** Las historias priorizadas en el Hito 2 (HU-01, HU-04, HU-07) y la historia incorporada en el Hito 3 (HU-14).
*   **Estado final:** Se entregaron exitosamente las historias HU-01, HU-04, HU-07 y HU-14, logrando un flujo funcional completo desde la inscripción hasta la evaluación. (Añadir si alguna quedó incompleta).

### Cumplimiento de los Criterios de Éxito del Hito 1
*   **Criterio 1.1 (Control de transición de etapas):** *[Cumplido / Cumplido parcialmente]* Evidencia: <explicar cómo el sistema controla los estados>.
*   **Criterio 2.1 (Revisión asincrónica):** *[Cumplido / Cumplido parcialmente]* Evidencia: <explicar cómo el profe guía puede evaluar asincrónicamente>.
*   *(Agregar los demás criterios relevantes del Hito 1 y su estado).*

### Cambios de alcance
*   **Migración a Microservicios:** Tras la retroalimentación del Hito 3, se modificó el alcance técnico para desacoplar el monolito/SOA inicial hacia microservicios con bases de datos PostgreSQL independientes.
*   <Añadir cualquier otra historia que hayan dejado fuera o simplificado y por qué>.

### Trabajo pendiente
*   Quedan en el backlog las historias de cierre administrativo y reportes, como la HU-09 (Generar reporte de estado) y HU-10 (Validar cierre del proceso). Para completarlas, haría falta implementar <indicar qué falta, ej. el servicio de pdf-generator>.

---

## 3. Reflexión sobre el Proceso

### Valoración del resultado
El equipo considera que el proyecto fue *[Exitoso / Parcialmente exitoso]* porque <argumentar basándose en el alcance entregado y el aprendizaje técnico de microservicios>.

### Lo que funcionó bien
*   **Adopción de Docker y Microservicios:** <Explicar en qué aportó tener entornos aislados>.
*   **Priorización con Matriz Valor/Esfuerzo:** Nos permitió enfocarnos en el flujo core (TT1 a TT2) sin perdernos en detalles administrativos tempranos.
*   <Agregar otra práctica técnica o de equipo que haya servido>.

### Lo que se puede mejorar
*   **Integración Continua / Pruebas:** <Explicar qué faltó, por ejemplo, automatizar el testing o hacer merges más tempranos>.
*   <Agregar otra práctica a mejorar>.

### Análisis de causas
*   **Problema de Arquitectura inicial:** En el Hito 3 se observó un problema con la base de datos centralizada. La causa raíz fue <explicar por qué tomaron esa mala decisión al principio, ej. falta de investigación de patrones de microservicios>, lo que obligó a refactorizar en el Hito 4.
*   <Añadir análisis si alguna HU no se alcanzó a terminar o tuvo muchos bugs>.