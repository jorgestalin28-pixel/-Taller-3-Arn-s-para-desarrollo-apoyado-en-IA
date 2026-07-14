Gestor de Tareas Ligero (To-Do App)
Una aplicación web sencilla y rápida para la gestión de tareas diarias, diseñada para entornos de desarrollo ágiles que requieren persistencia de datos local sin la sobrecarga de una base de datos relacional compleja.

Stack
Lenguaje: JavaScript nativo (ES6+) en Frontend y Backend.

Framework / Runtime: Node.js v24 + Express.js para el servidor del Backend.

Base de datos: Persistencia en archivo plano local mediante formato JSON (tareas.json).

Frontend: HTML5, CSS3 minimalista y Vanilla JavaScript (fetch API) para la comunicación asíncrona.

Comandos
node server.js — Arranca el servidor de la API en local (http://localhost:3000) desde la carpeta backend/.

cd backend && npm install — Restaura e instala las dependencias necesarias (express, cors) en un entorno nuevo.

Double-click en index.html — Ejecuta y visualiza la interfaz de usuario en el navegador web local.

Estructura del proyecto
backend/ — Contiene la lógica del servidor, rutas de la API, librerías instaladas y el archivo de almacenamiento de datos.

backend/server.js — Script principal del backend que gestiona las peticiones HTTP (GET, POST, PATCH, DELETE).

backend/tareas.json — Archivo plano que actúa como base de datos en formato JSON para almacenar el estado de las tareas.

frontend/ — Contiene los archivos estáticos de la interfaz de usuario (presentación, estilos y eventos del cliente).

frontend/index.html — Estructura semántica del gestor de tareas.

frontend/style.css — Estilos visuales modernos, colores de estado y diseño responsivo adaptado a pantallas de escritorio.

frontend/app.js — Lógica del lado del cliente encargada de capturar los eventos del usuario y sincronizar el DOM con el Backend mediante fetch.

Convenciones
Estilo de nombres: camelCase para variables, funciones e IDs en JavaScript (p.ej., leerTareas, input-tarea), y kebab-case para nombres de clases en CSS (p.ej., btn-borrar).

Manejo de persistencia: Toda acción de escritura (crear, modificar estado o eliminar) debe actualizar inmediatamente el archivo físico tareas.json mediante el módulo fs de Node.js.

Manejo de errores: Uso de bloques try/catch tanto en el servidor (al manipular archivos) como en el cliente (al realizar peticiones de red).

Control de identificadores: Cada tarea creada recibe un ID único generado en base al timestamp del sistema (Date.now().toString()).

No hagas
No instales dependencias innecesarias: Mantener el backend ligero únicamente con express y cors. No agregar ORMs ni librerías de bases de datos pesadas.

No uses rutas absolutas locales: En el frontend, utiliza la constante global URL_API (http://localhost:3000/api/tareas) para evitar romper la comunicación si el proyecto se mueve de directorio.

No subas la carpeta node_modules: Excluir siempre la carpeta de dependencias si se sube el proyecto a un repositorio de control de versiones (añadirla al .gitignore).

No modifiques el archivo tareas.json manualmente: Evitar editar el archivo plano directamente durante la ejecución del servidor para prevenir problemas de corrupción de formato JSON.

Flujo de trabajo
Validación del entorno: Verificar siempre la instalación global de Node.js con node -v antes de iniciar el desarrollo en cualquier máquina de Windows.

Encendido secuencial: Primero se debe asegurar la inicialización y el correcto arranque del backend ejecutando node server.js antes de interactuar con el frontend.

Pruebas en caliente: Probar cada funcionalidad (añadir, tachar, borrar) observando en paralelo la terminal de Node y el archivo JSON para certificar el flujo de datos.

Documentación
Express.js API Reference: https://expressjs.com/ para expandir nuevas rutas y middlewares.

MDN Web Docs - Fetch API: Documentación para el manejo de promesas y peticiones asíncronas en el frontend.

Node.js File System (fs): Referencia oficial sobre el manejo y lectura/escritura de archivos en disco de forma síncrona.