Para las tres historias de usuario seleccionadas en la etapa de priorización se elaboraron diagramas de secuencia que representan las principales interacciones entre los actores y el sistema.

Se eligió este tipo de diagrama porque en las tres historias resulta importante mostrar el orden en que ocurren las acciones, las validaciones que realiza el sistema y las respuestas que recibe cada actor.

Los diagramas consideran los escenarios principales de cada historia y mantienen relación con los conceptos definidos previamente en el Modelo de Dominio.

---

## **HU-01 — Enviar propuesta de tema**

**Tipo de diagrama:** Diagrama de secuencia.

**Escenario representado:** Envío de una propuesta de tema, considerando el curso normal y el caso alternativo en que existan campos obligatorios incompletos.

**Actor principal:** Memorista.

**Objetos o conceptos involucrados:** Sistema de gestión y Ficha Inscripción

Se utilizó un diagrama de secuencia porque permite representar el proceso que sigue el Memorista al enviar su propuesta y la validación que realiza el sistema antes de registrarla.

Si la información está completa, la propuesta queda registrada en estado "En revisión". En caso contrario, el sistema no realiza el registro e informa al Memorista qué información se encuentra incompleta.

### **Diagrama de secuencia**

```mermaid
sequenceDiagram
    actor M as Memorista
    participant S as Sistema de gestión
    participant P as Ficha Inscripción

    M->>S: Enviar ficha de propuesta de tema
    S->>S: Validar campos obligatorios

    alt Campos completos
        S->>P: Registrar propuesta
        S->>P: Asignar estado "En revisión"
        S-->>M: Confirmar registro de la propuesta
    else Campos incompletos
        S-->>M: Informar campos faltantes
        S-->>M: Indicar que la propuesta no fue registrada
    end
```

---

## **HU-04 — Subir documento de avance**

**Tipo de diagrama:** Diagrama de secuencia.

**Escenario representado:** Curso normal de entrega de un documento de avance durante TT2.

**Actores participantes:** Memorista, Profesor Guía y Co-guía / Mentor.

**Objetos o conceptos involucrados:** Sistema de gestión, Etapa y Entregable.

Se utilizó un diagrama de secuencia porque permite representar cómo se realiza una entrega durante TT2 y qué acciones ejecuta el sistema después de recibir el documento.

El sistema verifica que el proceso se encuentre habilitado en TT2, identifica la etapa correspondiente, registra el entregable junto con su fecha y hora y lo deja en estado "Pendiente de Revisión". Finalmente, informa a los profesores involucrados y confirma la entrega al Memorista.

### **Diagrama de secuencia**

```mermaid
sequenceDiagram
    actor M as Memorista
    participant S as Sistema de gestión
    participant ET as Etapa
    participant E as Entregable
    actor PG as Profesor Guía
    actor CG as Co-guía / Mentor

    M->>S: Subir documento de avance
    S->>S: Verificar proceso autorizado en TT2
    S->>ET: Consultar etapa correspondiente
    ET-->>S: Informar etapa
    S->>E: Registrar entregable asociado a la etapa
    S->>E: Registrar fecha y hora de entrega
    S->>E: Cambiar estado a "Pendiente de Revisión"
    S-->>PG: Informar nuevo entregable disponible
    S-->>CG: Informar nuevo entregable disponible
    S-->>M: Confirmar entrega registrada
```

---

## **HU-07 — Evaluar trabajo escrito final**

**Tipo de diagrama:** Diagrama de secuencia.

**Escenario representado:** Evaluación del trabajo escrito final por parte del Correferente, considerando el caso en que el resultado ingresado sea menor a 70.

**Actor principal:** Correferente.

**Objetos o conceptos involucrados:** Sistema de gestión, Entregable y Revisión.

Se utilizó un diagrama de secuencia porque permite representar las acciones que realiza el Correferente al revisar el trabajo escrito final y registrar su evaluación.

El sistema muestra el entregable final y permite ingresar el **Resultado** y los **Comentarios**. Cuando el resultado equivale a una calificación menor a 70, se solicita una confirmación explícita antes de registrar la evaluación. Una vez confirmada, la revisión queda asociada al entregable correspondiente.

### **Diagrama de secuencia**

```mermaid
sequenceDiagram
    actor C as Correferente
    participant S as Sistema de gestión
    participant E as Entregable
    participant R as Revisión

    C->>S: Acceder a evaluación del trabajo final
    S->>E: Consultar entregable final
    E-->>S: Entregar documento
    S-->>C: Mostrar trabajo escrito final
    C->>S: Ingresar Resultado y Comentarios

    alt Resultado menor a 70
        S-->>C: Informar calificación inferior a 70
        S-->>C: Solicitar confirmación de la evaluación
        C->>S: Confirmar evaluación
        S->>R: Registrar evaluación (Resultado y Comentarios)
        S-->>C: Confirmar registro
    else Resultado igual o superior a 70
        S->>R: Registrar evaluación (Resultado y Comentarios)
        S-->>C: Confirmar registro
    end
```

---

Los diagramas representan las tres historias seleccionadas durante la priorización: HU-01, HU-04 y HU-07.

En cada caso se representan las interacciones principales definidas en la historia de usuario y sus criterios de aceptación. También se mantuvieron los actores y conceptos utilizados en los artefactos anteriores para conservar la coherencia entre las historias de usuario, los diagramas y el Modelo de Dominio.