<html>
<body>
<!--StartFragment--><h1>Prototipo - Hito 3</h1>
<h2><strong>Mapeo de Vistas (Frontend)</strong></h2>
<p>El desarrollo de las interfaces se realizó en <strong>React</strong>, utilizando <strong>Tailwind CSS</strong> para los estilos y componentes visuales.</p>

Historia de Usuario | Archivo de la Vista | Descripción de la Interfaz
-- | -- | --
HU-01: Enviar Propuesta de Tema | frontend/src/pages/CreateProposal.jsx | Formulario donde el memorista ingresa los datos de la propuesta y adjunta el documento PDF.
HU-02: Revisar Propuesta Inicial | frontend/src/pages/ProposalEvaluation.jsx | Interfaz utilizada por el Profesor Guía o Correferente para revisar la propuesta, registrar una calificación y agregar observaciones.
HU-04: Subir Documento de Avance | frontend/src/pages/UploadDeliverable.jsx | Pantalla que permite seleccionar una propuesta, elegir la etapa y cargar un documento PDF de avance.
HU-07: Evaluar Trabajo Escrito | frontend/src/pages/ProposalEvaluation.jsx | Interfaz para registrar la nota, comentarios y confirmación de reprobación del documento evaluado.


<h2><strong>Soporte de Datos (Backend)</strong></h2>
<p>Para que estas vistas funcionen, el Frontend se comunica con APIs REST desarrolladas en <strong>Node.js y Express</strong>. El sistema utiliza <strong>PostgreSQL</strong> como base de datos y la librería <strong>pg</strong> para establecer la conexión.</p>
<ul>
<li><strong>HU-01:</strong> <code>API_TRAMITACION/src/controllers/propuestaController.js</code> y <code>API_TRAMITACION/src/routes/propuestaRoutes.js</code></li>
<li><strong>HU-02:</strong> <code>API_TRAMITACION/src/controllers/propuestaController.js</code> y <code>API_TRAMITACION/src/routes/propuestaRoutes.js</code></li>
<li><strong>HU-04:</strong> <code>API_ENTREGABLES/src/controllers/index.js</code> y <code>API_ENTREGABLES/src/models/entregable.js</code></li>
<li><strong>HU-07:</strong> <code>API_ENTREGABLES/src/controllers/index.js</code> y <code>API_ENTREGABLES/src/models/entregable.js</code></li>
</ul>
<p>La carga de archivos PDF se realiza mediante <strong>Multer</strong>. Las propuestas, entregables, evaluaciones y comentarios se almacenan en bases de datos PostgreSQL independientes, administradas mediante Docker Compose.</p>
<h2><strong>Decisiones de Diseño y Deuda Técnica</strong></h2>
<ul>
<li><strong>Navegación y roles:</strong> El componente <code>AppContent.jsx</code> administra la navegación entre las vistas y permite simular los roles de Memorista y Correferente.</li>
<li><strong>Estados visuales:</strong> Los estados de las propuestas y entregables utilizan colores para facilitar su interpretación:
<ul>
<li>Amarillo: pendiente o en revisión.</li>
<li>Verde: revisado, aprobado o autorizado.</li>
<li>Rojo: rechazado.</li>
</ul>
</li>
<li><strong>Autenticación:</strong> Actualmente se utiliza un selector de roles simulado, sin autenticación real ni control de sesiones.</li>
<li><strong>Arquitectura:</strong> El sistema está organizado como microservicios independientes para la tramitación de propuestas, la gestión de entregables y las validaciones.</li>
<li><strong>Ejecución:</strong> Los servicios se levantan mediante Docker Compose y utilizan los puertos <code>5173</code>, <code>3001</code>, <code>3002</code> y <code>8081</code>.</li>
</ul>
<h1>Fotos Vistas Frontend</h1>
<h2>HU-01 - Enviar Propuesta de Tema</h2>
<img width="1891" height="808" alt="image" src="https://github.com/user-attachments/assets/8591d93e-d533-4435-b472-6375ad29f93b" />
<h2>HU-04 - Subir Documento de Avance</h2>
<img width="1906" height="884" alt="image" src="https://github.com/user-attachments/assets/8d079bec-53f5-4354-b7a7-85c1d1a73569" />
<h2>HU-07 - Evaluar Trabajo Escrito</h2>
<img width="1903" height="857" alt="image" src="https://github.com/user-attachments/assets/ade7253a-cc02-430a-a0fa-3cd4d172ae6d" />
</body>
</html>