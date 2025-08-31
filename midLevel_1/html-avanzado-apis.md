# MÓDULO 4: HTML AVANZADO, APIs DEL NAVEGADOR Y MEJORES PRÁCTICAS
## Nivel: Intermedio - Avanzado

### HTML Avanzado

#### Elementos de Datos y Metadatos
```html
<!-- Datos estructurados -->
<data value="12345">Producto #12345</data>

<!-- Tiempo con formato -->
<time datetime="2024-01-15T14:30:00">15 de Enero a las 2:30 PM</time>

<!-- Marcado de texto -->
<mark>Texto resaltado</mark>
<del>Texto eliminado</del>
<ins>Texto insertado</ins>

<!-- Código y preformateado -->
<code>console.log('Hola Mundo');</code>
<pre><code>
function saludar() {
    console.log('Hola Mundo');
}
</code></pre>

<!-- Citas -->
<blockquote cite="https://ejemplo.com">
    <p>Esta es una cita importante.</p>
    <cite>- Autor de la cita</cite>
</blockquote>

<!-- Abreviaciones -->
<abbr title="Organización de las Naciones Unidas">ONU</abbr>

<!-- Definiciones -->
<dfn>HTML</dfn> es el lenguaje de marcado para crear páginas web.
```

#### Elementos de Interacción
```html
<!-- Detalles expandibles -->
<details>
    <summary>Haz clic para ver más información</summary>
    <p>Esta es información adicional que se puede mostrar u ocultar.</p>
</details>

<!-- Diálogos modales -->
<dialog id="modal">
    <h2>Título del Modal</h2>
    <p>Contenido del modal...</p>
    <button onclick="document.getElementById('modal').close()">Cerrar</button>
</dialog>

<!-- Botones para abrir modal -->
<button onclick="document.getElementById('modal').showModal()">
    Abrir Modal
</button>

<!-- Progreso -->
<progress value="70" max="100">70%</progress>

<!-- Medidor -->
<meter value="0.8" min="0" max="1">80%</meter>
```

#### Elementos de Formulario Avanzados
```html
<!-- Campo de búsqueda con datalist -->
<input type="text" list="sugerencias" placeholder="Buscar...">
<datalist id="sugerencias">
    <option value="HTML">
    <option value="CSS">
    <option value="JavaScript">
    <option value="React">
</datalist>

<!-- Campo de salida -->
<form oninput="resultado.value = parseInt(a.value) + parseInt(b.value)">
    <input type="number" id="a" value="0"> +
    <input type="number" id="b" value="0"> =
    <output name="resultado" for="a b">0</output>
</form>

<!-- Campo de contraseña con toggle -->
<div class="password-field">
    <input type="password" id="password" name="password">
    <button type="button" onclick="togglePassword()">Mostrar</button>
</div>

<script>
function togglePassword() {
    const input = document.getElementById('password');
    const button = event.target;
    
    if (input.type === 'password') {
        input.type = 'text';
        button.textContent = 'Ocultar';
    } else {
        input.type = 'password';
        button.textContent = 'Mostrar';
    }
}
</script>
```

### APIs del Navegador

#### Geolocalización
```html
<button onclick="obtenerUbicacion()">Obtener Mi Ubicación</button>
<div id="ubicacion"></div>

<script>
function obtenerUbicacion() {
    if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(
            function(position) {
                const lat = position.coords.latitude;
                const lon = position.coords.longitude;
                document.getElementById('ubicacion').innerHTML = 
                    `Latitud: ${lat}, Longitud: ${lon}`;
            },
            function(error) {
                document.getElementById('ubicacion').innerHTML = 
                    `Error: ${error.message}`;
            }
        );
    } else {
        document.getElementById('ubicacion').innerHTML = 
            'Geolocalización no soportada';
    }
}
</script>
```

#### Almacenamiento Local
```html
<div class="storage-demo">
    <input type="text" id="nombre" placeholder="Tu nombre">
    <button onclick="guardarDatos()">Guardar</button>
    <button onclick="cargarDatos()">Cargar</button>
    <button onclick="limpiarDatos()">Limpiar</button>
</div>

<script>
function guardarDatos() {
    const nombre = document.getElementById('nombre').value;
    localStorage.setItem('nombreUsuario', nombre);
    alert('Datos guardados en localStorage');
}

function cargarDatos() {
    const nombre = localStorage.getItem('nombreUsuario');
    if (nombre) {
        document.getElementById('nombre').value = nombre;
    }
}

function limpiarDatos() {
    localStorage.removeItem('nombreUsuario');
    document.getElementById('nombre').value = '';
}
</script>
```

#### Drag and Drop
```html
<div class="drag-drop-demo">
    <div id="origen" draggable="true" ondragstart="drag(event)">
        Arrastra este elemento
    </div>
    
    <div id="destino" ondrop="drop(event)" ondragover="allowDrop(event)">
        Suelta aquí
    </div>
</div>

<script>
function allowDrop(ev) {
    ev.preventDefault();
}

function drag(ev) {
    ev.dataTransfer.setData("text", ev.target.id);
}

function drop(ev) {
    ev.preventDefault();
    const data = ev.dataTransfer.getData("text");
    const draggedElement = document.getElementById(data);
    ev.target.appendChild(draggedElement);
}
</script>
```

#### Web Workers
```html
<button onclick="iniciarTrabajo()">Iniciar Trabajo Pesado</button>
<button onclick="detenerTrabajo()">Detener Trabajo</button>
<div id="resultado"></div>

<script>
let worker;

function iniciarTrabajo() {
    if (typeof(Worker) !== "undefined") {
        worker = new Worker('worker.js');
        worker.onmessage = function(e) {
            document.getElementById('resultado').innerHTML = e.data;
        };
        worker.postMessage('iniciar');
    }
}

function detenerTrabajo() {
    if (worker) {
        worker.terminate();
        worker = null;
    }
}
</script>
```

#### Service Workers
```html
<script>
if ('serviceWorker' in navigator) {
    navigator.serviceWorker.register('/sw.js')
        .then(function(registration) {
            console.log('Service Worker registrado:', registration);
        })
        .catch(function(error) {
            console.log('Error al registrar Service Worker:', error);
        });
}
</script>
```

### Mejores Prácticas de HTML

#### Estructura y Organización
```html
<!-- Estructura recomendada -->
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Descripción de la página">
    <meta name="keywords" content="palabras, clave, relevantes">
    <meta name="author" content="Tu Nombre">
    <meta name="robots" content="index, follow">
    
    <!-- Open Graph -->
    <meta property="og:title" content="Título de la Página">
    <meta property="og:description" content="Descripción para redes sociales">
    <meta property="og:image" content="url-de-la-imagen.jpg">
    <meta property="og:url" content="https://tusitio.com">
    
    <!-- Twitter Card -->
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Título para Twitter">
    
    <title>Título de la Página</title>
    
    <!-- Preload de recursos críticos -->
    <link rel="preload" href="styles.css" as="style">
    <link rel="preload" href="script.js" as="script">
    
    <!-- Favicon -->
    <link rel="icon" type="image/x-icon" href="/favicon.ico">
    <link rel="apple-touch-icon" href="/apple-touch-icon.png">
    
    <!-- CSS -->
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Skip link para accesibilidad -->
    <a href="#main-content" class="skip-link">
        Saltar al contenido principal
    </a>
    
    <!-- Header -->
    <header role="banner">
        <!-- Navegación principal -->
    </header>
    
    <!-- Main -->
    <main id="main-content" role="main">
        <!-- Contenido principal -->
    </main>
    
    <!-- Footer -->
    <footer role="contentinfo">
        <!-- Pie de página -->
    </footer>
    
    <!-- Scripts -->
    <script src="script.js" defer></script>
</body>
</html>
```

#### Optimización de Rendimiento
```html
<!-- Lazy loading de imágenes -->
<img src="imagen.jpg" alt="Descripción" loading="lazy">

<!-- Imágenes responsivas -->
<picture>
    <source media="(min-width: 800px)" srcset="imagen-grande.jpg">
    <source media="(min-width: 400px)" srcset="imagen-mediana.jpg">
    <img src="imagen-pequena.jpg" alt="Descripción">
</picture>

<!-- Prefetch de recursos -->
<link rel="prefetch" href="pagina-siguiente.html">
<link rel="dns-prefetch" href="//cdn.ejemplo.com">

<!-- Compresión de texto -->
<meta http-equiv="Accept-Encoding" content="gzip, deflate">
```

#### Seguridad
```html
<!-- Protección contra XSS -->
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; script-src 'self' 'unsafe-inline'">

<!-- Protección contra clickjacking -->
<meta http-equiv="X-Frame-Options" content="DENY">

<!-- Protección contra MIME sniffing -->
<meta http-equiv="X-Content-Type-Options" content="nosniff">

<!-- Referrer policy -->
<meta name="referrer" content="strict-origin-when-cross-origin">

<!-- Formularios seguros -->
<form action="/procesar" method="POST" autocomplete="off">
    <input type="hidden" name="csrf_token" value="token-seguro">
    <!-- Campos del formulario -->
</form>
```

---

## EJERCICIOS PRÁCTICOS

### Ejercicio 1: Aplicación de Notas con LocalStorage
**Objetivo**: Crear una aplicación de notas que guarde datos en localStorage.

**Requisitos**:
- Formulario para crear notas
- Lista de notas guardadas
- Funcionalidad de editar y eliminar
- Persistencia de datos
- Interfaz responsiva

### Ejercicio 2: Galería de Fotos con Drag & Drop
**Objetivo**: Crear una galería donde se puedan arrastrar y soltar imágenes.

**Requisitos**:
- Área de origen con imágenes
- Área de destino para organizar
- Funcionalidad de arrastrar y soltar
- Previsualización de imágenes
- Interfaz intuitiva

### Ejercicio 3: Aplicación de Clima con Geolocalización
**Objetivo**: Crear una app de clima que use la ubicación del usuario.

**Requisitos**:
- Detección automática de ubicación
- Mostrar información del clima
- Manejo de errores de geolocalización
- Interfaz atractiva
- Datos en tiempo real

### Ejercicio 4: Calculadora Avanzada con Web Workers
**Objetivo**: Crear una calculadora que use Web Workers para cálculos pesados.

**Requisitos**:
- Operaciones matemáticas básicas
- Cálculos complejos en Web Worker
- Interfaz no bloqueante
- Manejo de errores
- Resultados en tiempo real

### Ejercicio 5: Aplicación de Tareas con Service Worker
**Objetivo**: Crear una app de tareas que funcione offline.

**Requisitos**:
- CRUD de tareas
- Service Worker para cache
- Funcionalidad offline
- Sincronización cuando hay conexión
- Interfaz PWA

### Ejercicio 6: Editor de Texto Rico
**Objetivo**: Crear un editor de texto con funcionalidades avanzadas.

**Requisitos**:
- Formato de texto (negrita, cursiva, subrayado)
- Listas ordenadas y no ordenadas
- Enlaces e imágenes
- Guardado automático
- Exportar a HTML

### Ejercicio 7: Aplicación de Chat en Tiempo Real
**Objetivo**: Crear una aplicación de chat con WebSockets.

**Requisitos**:
- Interfaz de chat
- Conexión WebSocket
- Envío y recepción de mensajes
- Indicadores de estado
- Historial de mensajes

### Ejercicio 8: Dashboard de Métricas
**Objetivo**: Crear un dashboard con gráficos y métricas.

**Requisitos**:
- Múltiples tipos de gráficos
- Datos en tiempo real
- Filtros y controles
- Responsive design
- Exportación de datos

### Ejercicio 9: Aplicación de Gestión de Archivos
**Objetivo**: Crear una app para gestionar archivos del navegador.

**Requisitos**:
- Subida de archivos
- Vista previa de archivos
- Organización en carpetas
- Búsqueda de archivos
- Compartir archivos

### Ejercicio 10: Sistema de Autenticación Completo
**Objetivo**: Crear un sistema de login/registro completo.

**Requisitos**:
- Formularios de login y registro
- Validación de campos
- Manejo de sesiones
- Recuperación de contraseña
- Perfil de usuario

---

## CONCEPTOS CLAVE A RECORDAR

1. **Los elementos semánticos mejoran SEO y accesibilidad**
2. **Las APIs del navegador permiten funcionalidades avanzadas**
3. **El almacenamiento local es útil para datos temporales**
4. **Los Web Workers mejoran el rendimiento de la aplicación**
5. **Las mejores prácticas de seguridad son esenciales**

## PRÓXIMO MÓDULO
En el siguiente módulo aprenderemos sobre HTML5 avanzado, microdatos y optimización para motores de búsqueda.

---

## RECURSOS ADICIONALES
- [HTML5 Advanced Features](https://developer.mozilla.org/es/docs/Web/HTML)
- [Web APIs](https://developer.mozilla.org/es/docs/Web/API)
- [HTML Best Practices](https://developer.mozilla.org/es/docs/Learn/HTML/Introduction_to_HTML)
- [Web Performance](https://web.dev/performance/)
