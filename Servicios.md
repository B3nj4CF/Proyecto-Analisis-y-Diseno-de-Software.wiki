<html>
<body>
<!--StartFragment--><h2><strong>Servicios del Sistema</strong></h2>
<p>En esta sección se documentan los servicios que sostienen el escenario prototipado en el Hito 3 y que dan soporte a las historias de usuario priorizadas (<strong>HU-01</strong>, <strong>HU-02</strong>, <strong>HU-04</strong> y <strong>HU-07</strong>). Un servicio representa una capacidad del sistema para consultar o modificar información a través de las APIs REST de Node.js implementadas con una arquitectura de microservicios y bases de datos PostgreSQL independientes.</p>
<h2><strong>Tabla Resumen de Servicios</strong></h2>

ID | Servicio | Método | Ruta | HU(s) | Estado
-- | -- | -- | -- | -- | --
S-01 | Registrar propuesta de tema | POST | /api/propuestas | HU-01 | Implementado
S-02 | Listar propuestas registradas | GET | /api/propuestas | HU-01, HU-02, HU-04, HU-07 | Implementado
S-03 | Subir documento de avance PDF | POST | /api/entregables/upload | HU-04 | Implementado
S-04 | Consultar entregables por propuesta | GET | /api/entregables/propuesta/:propuesta_id | HU-04, HU-07, HU-14 | Implementado
S-05 | Registrar evaluación de trabajo escrito | POST | /api/entregables/:entregable_id/evaluaciones | HU-07 | Implementado
S-06 | Registrar evaluación de propuesta inicial | POST | /api/propuestas/:propuesta_id/evaluaciones | HU-02 | Implementado
S-07 | Actualizar estado de una propuesta | PATCH | /api/propuestas/:propuesta_id/estado | HU-04 | Implementado


<hr>
<h2><strong>Fichas de Detalle por Servicio</strong></h2>
<h3><strong>S-01: Registrar propuesta de tema</strong></h3>
<ul>
<li>
<p><strong>HU que soporta:</strong> HU-01 Enviar propuesta de tema.</p>
</li>
<li>
<p><strong>Método y ruta:</strong> <code>POST /api/propuestas</code></p>
</li>
<li>
<p><strong>Microservicio:</strong> Tramitación, puerto <code>3002</code>.</p>
</li>
<li>
<p><strong>Propósito:</strong> Registrar la propuesta de tema del memorista y dejarla inicialmente en estado <code>En revisión</code>.</p>
</li>
<li>
<p><strong>Roles autorizados:</strong> Memorista.</p>
</li>
<li>
<p><strong>Estado:</strong> Implementado.</p>
</li>
<li>
<p><strong>Entrada:</strong> <code>multipart/form-data</code></p>
<ul>
<li><code>titulo</code>: Título de la propuesta.</li>
<li><code>memorista</code>: Nombre completo del estudiante.</li>
<li><code>rut</code>: RUT del estudiante.</li>
<li><code>rol_usm</code>: Rol institucional.</li>
<li><code>celular</code>: Número de contacto.</li>
<li><code>campus</code>: Campus del estudiante.</li>
<li><code>modalidad</code>: Modalidad del trabajo de título.</li>
<li><code>profesor</code>: Profesor Guía propuesto.</li>
<li><code>resumen</code>: Resumen de la propuesta.</li>
<li><code>problema_ingenieria</code>: Problema complejo de ingeniería.</li>
<li><code>objetivos</code>: Objetivos generales y específicos.</li>
<li><code>bibliografia</code>: Referencias bibliográficas.</li>
<li><code>archivo</code>: Documento PDF de la propuesta (máx. 10 MB).</li>
</ul>
</li>
<li>
<p><strong>Salida (<code>201 Created</code>):</strong></p>
<pre><code class="language-json">{
&quot;id&quot;:1,
&quot;titulo&quot;:&quot;Desarrollo de Gestión de Memorias&quot;,
&quot;memorista&quot;:&quot;Benjamín Campos&quot;,
&quot;estado&quot;:&quot;En revisión&quot;,
&quot;nombre_archivo&quot;:&quot;propuesta.pdf&quot;,
&quot;fecha_creacion&quot;:&quot;2026-11-01T18:30:00.000Z&quot;
}
</code></pre>
</li>
<li>
<p>Códigos de respuesta:</p>
<ul>
<li><code>201:</code> Propuesta registrada correctamente.</li>
<li><code>400:</code> Faltan datos obligatorios o el archivo no es un PDF válido.</li>
<li><code>500:</code> Error interno al guardar la propuesta.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>S-02: Listar propuestas registradas</strong></h3>
<ul>
<li>
<p><strong>HU que soporta:</strong> HU-01, HU-02, HU-04 y HU-07.</p>
</li>
<li>
<p><strong>Método y ruta:</strong> GET /api/propuestas</p>
</li>
<li>
<p><strong>Microservicio:</strong> Tramitación, puerto 3002.</p>
</li>
<li>
<p><strong>Propósito:</strong> Obtener las propuestas registradas para su visualización, revisión o selección.</p>
</li>
<li>
<p><strong>Roles autorizados:</strong> Memorista, Profesor Guía y Correferente.</p>
</li>
<li>
<p><strong>Estado:</strong> Implementado.</p>
</li>
<li>
<p><strong>Entrada:</strong> Sin parámetros obligatorios.</p>
</li>
<li>
<p><strong>Salida (200 OK):</strong></p>
<pre><code class="language-json">{
&quot;id&quot;:1,
&quot;titulo&quot;:&quot;Desarrollo de Gestión de Memorias&quot;,
&quot;memorista&quot;:&quot;Benjamín Campos&quot;,
&quot;profesor&quot;:&quot;Cristóbal Córdova&quot;,
&quot;estado&quot;:&quot;En revisión&quot;
}
</code></pre>
</li>
<li>
<p>Códigos de respuesta:</p>
<ul>
<li><code>200:</code> Listado recuperado correctamente.</li>
<li><code>500:</code> Error al consultar la base de datos.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>S-03: Subir documento de avance PDF</strong></h3>
<ul>
<li><strong>HU que soporta:</strong> HU-04 Subir documento de avance.</li>
<li><strong>Método y ruta:</strong> POST /api/entregables/upload</li>
<li><strong>Microservicio:</strong> Entregables, puerto 3001.</li>
<li><strong>Propósito:</strong> Recibir, validar y almacenar un documento PDF de avance asociado a una propuesta.</li>
<li><strong>Roles autorizados:</strong> Memorista.</li>
<li><strong>Estado:</strong> Implementado.</li>
<li><strong>Entrada:</strong> multipart/form-data</li>
<li><strong>propuesta_id:</strong> Identificador de la propuesta.</li>
<li><strong>etapa:</strong> Etapa del proceso, por ejemplo Avance 1, Avance 2 o Validación.</li>
<li><strong>archivo:</strong> Documento PDF de avance (máx. 10 MB).</li>
<li><strong>Salida (201 Created):</strong></li>
</ul>
<pre><code class="language-json">{
&quot;id&quot;:1,
&quot;propuesta_id&quot;:&quot;1&quot;,
&quot;etapa&quot;:&quot;Avance 1&quot;,
&quot;nombre_archivo&quot;:&quot;avance.pdf&quot;,
&quot;estado&quot;:&quot;Pendiente de Revisión&quot;,
&quot;fecha_subida&quot;:&quot;2026-11-01T19:05:45.104Z&quot;,
&quot;notificacion&quot;:{
&quot;tipo&quot;:&quot;nuevo_entregable&quot;,
&quot;destinatarios&quot;:[
&quot;Profesor Guía&quot;,
&quot;Co-guía/Mentor&quot;
],
&quot;mensaje&quot;:&quot;El memorista entregó Avance 1 para revisión.&quot;
}
}
</code></pre>
<ul>
<li>Códigos de respuesta:
<ul>
<li><code>201:</code> Documento validado y almacenado correctamente.</li>
<li><code>400:</code> Faltan datos, el archivo no es PDF o supera el tamaño permitido.</li>
<li><code>404:</code> La propuesta asociada no existe.</li>
<li><code>502:</code> No fue posible validar la propuesta.</li>
<li><code>500:</code> Error interno al guardar el archivo.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>S-04: Consultar entregables por propuesta</strong></h3>
<ul>
<li><strong>HU que soporta:</strong> HU-04 Subir documento de avance y HU-07 Evaluar trabajo escrito.</li>
<li><strong>Método y ruta:</strong> GET /api/entregables/propuesta/:propuesta_id</li>
<li><strong>Microservicio:</strong> Entregables, puerto 3001.</li>
<li><strong>Propósito:</strong> Obtener el historial de entregables asociados a una propuesta.</li>
<li><strong>Roles autorizados:</strong> Memorista, Profesor Guía y Correferente.</li>
<li><strong>Estado:</strong> Implementado.</li>
<li><strong>Entrada:</strong> Parámetro de ruta propuesta_id.</li>
<li><strong>Salida (200 OK):</strong></li>
</ul>
<pre><code class="language-json">{
&quot;id&quot;:1,
&quot;propuesta_id&quot;:&quot;1&quot;,
&quot;etapa&quot;:&quot;Avance 1&quot;,
&quot;nombre_archivo&quot;:&quot;avance.pdf&quot;,
&quot;estado&quot;:&quot;Pendiente de Revisión&quot;,
&quot;fecha_subida&quot;:&quot;2026-11-01T19:05:45.104Z&quot;
}
</code></pre>
<ul>
<li>Códigos de respuesta:
<ul>
<li><code>200:</code> Historial recuperado correctamente.</li>
<li><code>500:</code> Error al consultar los entregables.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>S-05: Registrar evaluación de trabajo escrito</strong></h3>
<ul>
<li><strong>HU que soporta:</strong> HU-07 Evaluar trabajo escrito.</li>
<li><strong>Método y ruta:</strong> POST /api/entregables/:entregable_id/evaluaciones</li>
<li><strong>Microservicio:</strong> Entregables, puerto 3001.</li>
<li><strong>Propósito:</strong> Registrar la evaluación de un documento de avance mediante una nota y observaciones.</li>
<li><strong>Roles autorizados:</strong> Correferente y Profesor Guía.</li>
<li><strong>Estado:</strong> Implementado.</li>
<li><strong>Entrada:</strong> application/json</li>
<li><strong>evaluador_nombre:</strong> Nombre del evaluador.</li>
<li><strong>nota:</strong>* Calificación entre 0 y 100.</li>
<li><strong>comentarios:</strong> Retroalimentación del documento.</li>
<li><strong>confirmacion_reprobacion:</strong> Confirmación asociada a una calificación de reprobación.</li>
<li><strong>Salida (201 Created):</strong></li>
</ul>
<pre><code class="language-json">{
&quot;id&quot;:1,
&quot;entregable_id&quot;:1,
&quot;propuesta_id&quot;:&quot;1&quot;,
&quot;evaluador_nombre&quot;:&quot;Cristóbal Córdova&quot;,
&quot;nota&quot;:65,
&quot;comentarios&quot;:&quot;Falta profundizar el análisis.&quot;,
&quot;confirmacion_reprobacion&quot;:true
}
</code></pre>
<ul>
<li>Códigos de respuesta:
<ul>
<li>201:` Evaluación registrada correctamente.</li>
<li>400:` Datos incompletos o nota fuera de rango.</li>
<li>502:` No fue posible actualizar el estado de la propuesta.</li>
<li>500:` Error interno al registrar la evaluación.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>S-06: Registrar evaluación de propuesta inicial</strong></h3>
<ul>
<li><strong>HU que soporta:</strong> HU-02 Revisar propuesta inicial.</li>
<li><strong>Método y ruta:</strong> POST /api/propuestas/:propuesta_id/evaluaciones</li>
<li><strong>Microservicio:</strong> Tramitación, puerto 3002.</li>
<li><strong>Propósito:</strong> Registrar la revisión del Profesor Guía sobre la propuesta inicial y actualizar su estado.</li>
<li><strong>Roles autorizados:</strong> Profesor Guía y Correferente.</li>
<li><strong>Estado:</strong> Implementado.</li>
<li><strong>Entrada:</strong> application/json</li>
<li><strong>evaluador_nombre:</strong> Nombre del evaluador.</li>
<li><strong>nota:</strong> Calificación entre 0 y 100.</li>
<li><strong>comentarios:</strong> Observaciones de la evaluación.</li>
<li><strong>confirmacion_reprobacion:</strong> Confirmación explícita de rechazo cuando la nota es menor a 70.</li>
<li><strong>Salida (201 Created):</strong></li>
</ul>
<pre><code class="language-json">{
&quot;id&quot;:1,
&quot;propuesta_id&quot;:1,
&quot;evaluador_nombre&quot;:&quot;Cristóbal Córdova&quot;,
&quot;nota&quot;:85,
&quot;comentarios&quot;:&quot;La propuesta cumple con los requisitos iniciales.&quot;,
&quot;confirmacion_reprobacion&quot;:false,
&quot;estado_propuesta&quot;:&quot;Aprobada por Guía&quot;
}
</code></pre>
<ul>
<li>Códigos de respuesta:
<ul>
<li><code>201:</code> Evaluación registrada y estado actualizado.</li>
<li><code>400:</code> Datos incompletos o nota fuera de rango.</li>
<li><code>404:</code> Propuesta no encontrada.</li>
<li><code>500:</code> Error interno al registrar la evaluación.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>S-07: Actualizar estado de una propuesta</strong></h3>
<ul>
<li><strong>HU que soporta:</strong> HU-04 y actualización del estado general de la propuesta.</li>
<li><strong>Método y ruta:</strong> PATCH /api/propuestas/:propuesta_id/estado</li>
<li><strong>Microservicio:</strong> Tramitación, puerto 3002.</li>
<li><strong>Propósito:</strong> Actualizar el estado general de una propuesta después de evaluar un entregable.</li>
<li><strong>Estado:</strong> Implementado.</li>
<li><strong>Entrada:</strong> application/json</li>
</ul>
<pre><code class="language-json">{
&quot;estado&quot;:&quot;Autorizada&quot;
}
</code></pre>
<ul>
<li><strong>Salida (200 OK):</strong></li>
</ul>
<pre><code class="language-json">{
&quot;id&quot;:1,
&quot;titulo&quot;:&quot;Desarrollo de Gestión de Memorias&quot;,
&quot;estado&quot;:&quot;Autorizada&quot;
}
</code></pre>
<ul>
<li>Códigos de respuesta:
<ul>
<li><code>200:</code> Estado actualizado correctamente.</li>
<li><code>400:</code> Estado inválido.</li>
<li><code>404:</code> Propuesta no encontrada.</li>
<li><code>500:</code> Error interno al actualizar el estado.</li>
</ul>
</li>
</ul>
<!-- notionvc: cca8fa00-b814-4a1f-bab6-8c91c3154168 --><!--EndFragment-->
</body>
</html>