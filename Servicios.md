## **Servicios del Sistema**

En esta sección se documentan los servicios que sostienen el escenario prototipado en el Hito 3 y que dan soporte a las historias de usuario priorizadas (**HU-01**, **HU-02**, **HU-04** y **HU-07**). Un servicio representa una capacidad del sistema para consultar o modificar información a través de las APIs REST de Node.js implementadas con una arquitectura de microservicios y bases de datos PostgreSQL independientes.

## **Tabla Resumen de Servicios**

| ID | Servicio | Método | Ruta | HU(s) | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| S-01 | Registrar propuesta de tema | POST | `/api/propuestas` | HU-01 | Implementado |
| S-02 | Listar propuestas registradas | GET | `/api/propuestas` | HU-01, HU-02, HU-04, HU-07 | Implementado |
| S-03 | Subir documento de avance PDF | POST | `/api/entregables/upload` | HU-04 | Implementado |
| S-04 | Consultar entregables por propuesta | GET | `/api/entregables/propuesta/:propuesta_id` | HU-04, HU-07, HU-14 | Implementado |
| S-05 | Registrar evaluación de trabajo escrito | POST | `/api/entregables/:entregable_id/evaluaciones` | HU-07 | Implementado |
| S-07 | Actualizar estado de una propuesta | PATCH | `/api/propuestas/:propuesta_id/estado` | HU-04 | Implementado |

---

## **Fichas de Detalle por Servicio**

### **S-01: Registrar propuesta de tema**

*   **HU que soporta:** HU-01 Enviar propuesta de tema.
*   **Método y ruta:** `POST /api/propuestas`
*   **Microservicio:** Tramitación, puerto `3002`.
*   **Propósito:** Registrar la propuesta de tema del memorista y dejarla inicialmente en estado `En revisión`.
*   **Roles autorizados:** Memorista.
*   **Estado:** Implementado.
*   **Entrada:** `multipart/form-data`
    *   `titulo`: Título de la propuesta.
    *   `memorista`: Nombre completo del estudiante.
    *   `rut`: RUT del estudiante.
    *   `rol_usm`: Rol institucional.
    *   `celular`: Número de contacto.
    *   `campus`: Campus del estudiante.
    *   `modalidad`: Modalidad del trabajo de título.
    *   `profesor`: Profesor Guía propuesto.
    *   `resumen`: Resumen de la propuesta.
    *   `problema_ingenieria`: Problema complejo de ingeniería.
    *   `objetivos`: Objetivos generales y específicos.
    *   `bibliografia`: Referencias bibliográficas.
    *   `archivo`: Documento PDF de la propuesta (máx. 10 MB).
*   **Salida (`201 Created`):**
    ```json
    {
    "id":1,
    "titulo":"Desarrollo de Gestión de Memorias",
    "memorista":"Benjamín Campos",
    "estado":"En revisión",
    "nombre_archivo":"propuesta.pdf",
    "fecha_creacion":"2026-11-01T18:30:00.000Z"
    }
    ```
*   Códigos de respuesta:
    *   `201:` Propuesta registrada correctamente.
    *   `400:` Faltan datos obligatorios o el archivo no es un PDF válido.
    *   `500:` Error interno al guardar la propuesta.

---

### **S-02: Listar propuestas registradas**

*   **HU que soporta:** HU-01, HU-02, HU-04 y HU-07.
*   **Método y ruta:** `GET /api/propuestas`
*   **Microservicio:** Tramitación, puerto `3002`.
*   **Propósito:** Obtener las propuestas registradas para su visualización, revisión o selección.
*   **Roles autorizados:** Memorista, Profesor Guía y Correferente.
*   **Estado:** Implementado.
*   **Entrada:** Sin parámetros obligatorios.
*   **Salida (`200 OK`):**
    ```json
    {
    "id":1,
    "titulo":"Desarrollo de Gestión de Memorias",
    "memorista":"Benjamín Campos",
    "profesor":"Cristóbal Córdova",
    "estado":"En revisión"
    }
    ```
*   Códigos de respuesta:
    *   `200:` Listado recuperado correctamente.
    *   `500:` Error al consultar la base de datos.

---

### **S-03: Subir documento de avance PDF**

*   **HU que soporta:** HU-04 Subir documento de avance.
*   **Método y ruta:** `POST /api/entregables/upload`
*   **Microservicio:** Entregables, puerto `3001`.
*   **Propósito:** Recibir, validar y almacenar un documento PDF de avance asociado a una propuesta.
*   **Roles autorizados:** Memorista.
*   **Estado:** Implementado.
*   **Entrada:** `multipart/form-data`
    *   `propuesta_id`: Identificador de la propuesta.
    *   `etapa`: Etapa del proceso, por ejemplo Avance 1, Avance 2 o Validación.
    *   `archivo`: Documento PDF de avance (máx. 10 MB).
*   **Salida (`201 Created`):**
    ```json
    {
    "id":1,
    "propuesta_id":"1",
    "etapa":"Avance 1",
    "nombre_archivo":"avance.pdf",
    "estado":"Pendiente de Revisión",
    "fecha_subida":"2026-11-01T19:05:45.104Z",
    "notificacion":{
    "tipo":"nuevo_entregable",
    "destinatarios":[
    "Profesor Guía",
    "Co-guía/Mentor"
    ],
    "mensaje":"El memorista entregó Avance 1 para revisión."
    }
    }
    ```
*   Códigos de respuesta:
    *   `201:` Documento validado y almacenado correctamente.
    *   `400:` Faltan datos, el archivo no es PDF o supera el tamaño permitido.
    *   `404:` La propuesta asociada no existe.
    *   `502:` No fue posible validar la propuesta.
    *   `500:` Error interno al guardar el archivo.

---

### **S-04: Consultar entregables por propuesta**

*   **HU que soporta:** HU-04 Subir documento de avance y HU-07 Evaluar trabajo escrito.
*   **Método y ruta:** `GET /api/entregables/propuesta/:propuesta_id`
*   **Microservicio:** Entregables, puerto `3001`.
*   **Propósito:** Obtener el historial de entregables asociados a una propuesta.
*   **Roles autorizados:** Memorista, Profesor Guía y Correferente.
*   **Estado:** Implementado.
*   **Entrada:** Parámetro de ruta `propuesta_id`.
*   **Salida (`200 OK`):**
    ```json
    {
    "id":1,
    "propuesta_id":"1",
    "etapa":"Avance 1",
    "nombre_archivo":"avance.pdf",
    "estado":"Pendiente de Revisión",
    "fecha_subida":"2026-11-01T19:05:45.104Z"
    }
    ```
*   Códigos de respuesta:
    *   `200:` Historial recuperado correctamente.
    *   `500:` Error al consultar los entregables.

---

### **S-05: Registrar evaluación de trabajo escrito**

*   **HU que soporta:** HU-07 Evaluar trabajo escrito.
*   **Método y ruta:** `POST /api/entregables/:entregable_id/evaluaciones`
*   **Microservicio:** Entregables, puerto `3001`.
*   **Propósito:** Registrar la evaluación de un documento de avance mediante una nota y observaciones.
*   **Roles autorizados:** Correferente y Profesor Guía.
*   **Estado:** Implementado.
*   **Entrada:** `application/json`
    *   `evaluador_nombre`: Nombre del evaluador.
    *   `nota`: Calificación entre 0 y 100.
    *   `comentarios`: Retroalimentación del documento.
    *   `confirmacion_reprobacion`: Confirmación asociada a una calificación de reprobación.
*   **Salida (`201 Created`):**
    ```json
    {
    "id":1,
    "entregable_id":1,
    "propuesta_id":"1",
    "evaluador_nombre":"Cristóbal Córdova",
    "nota":65,
    "comentarios":"Falta profundizar el análisis.",
    "confirmacion_reprobacion":true
    }
    ```
*   Códigos de respuesta:
    *   `201:` Evaluación registrada correctamente.
    *   `400:` Datos incompletos o nota fuera de rango.
    *   `502:` No fue posible actualizar el estado de la propuesta.
    *   `500:` Error interno al registrar la evaluación.

---

### **S-07: Actualizar estado de una propuesta**

*   **HU que soporta:** HU-04 y actualización del estado general de la propuesta.
*   **Método y ruta:** `PATCH /api/propuestas/:propuesta_id/estado`
*   **Microservicio:** Tramitación, puerto `3002`.
*   **Propósito:** Actualizar el estado general de una propuesta después de evaluar un entregable.
*   **Estado:** Implementado.
*   **Entrada:** `application/json`
    ```json
    {
    "estado":"Autorizada"
    }
    ```
*   **Salida (`200 OK`):**
    ```json
    {
    "id":1,
    "titulo":"Desarrollo de Gestión de Memorias",
    "estado":"Autorizada"
    }
    ```
*   Códigos de respuesta:
    *   `200:` Estado actualizado correctamente.
    *   `400:` Estado inválido.
    *   `404:` Propuesta no encontrada.
    *   `500:` Error interno al actualizar el estado.

---

## **Diagrama de Secuencia del Escenario**

```mermaid
sequenceDiagram
    actor M as Memorista
    actor C as Correferente
    participant F as Frontend (React)
    participant API_T as API Tramitación (S-01, S-02, S-07)
    participant API_E as API Entregables (S-03, S-04, S-05)
    participant BD as Base de Datos (PostgreSQL)

    %% Escenario HU-01
    rect rgb(240, 248, 255)
    Note over M, BD: HU-01: Enviar propuesta de tema
    M->>F: Llena formulario y envía propuesta
    F->>API_T: POST /api/propuestas (S-01)
    API_T->>BD: Guarda datos y PDF
    BD-->>API_T: Confirma registro
    API_T-->>F: 201 Created
    F-->>M: Muestra mensaje de éxito
    end

    %% Escenario HU-04
    rect rgb(245, 255, 250)
    Note over M, BD: HU-04: Subir documento de avance
    M->>F: Selecciona propuesta y sube avance
    F->>API_T: GET /api/propuestas (S-02)
    API_T-->>F: Retorna lista
    F->>API_E: POST /api/entregables/upload (S-03)
    API_E->>BD: Guarda PDF de avance
    BD-->>API_E: Confirma guardado
    API_E->>API_T: PATCH /api/propuestas/{id}/estado (S-07)
    API_T-->>API_E: Estado actualizado
    API_E-->>F: 201 Created
    F-->>M: Muestra entrega exitosa
    end

    %% Escenario HU-07
    rect rgb(255, 250, 240)
    Note over C, BD: HU-07: Evaluar trabajo escrito final
    C->>F: Ingresa a evaluar entregable
    F->>API_E: GET /api/entregables/propuesta/{id} (S-04)
    API_E-->>F: Retorna historial y PDF
    C->>F: Ingresa nota y confirmación
    F->>API_E: POST /api/entregables/{id}/evaluaciones (S-05)
    API_E->>BD: Guarda nota y observaciones
    BD-->>API_E: Confirma evaluación
    API_E-->>F: 201 Created
    F-->>C: Muestra evaluación registrada
    end