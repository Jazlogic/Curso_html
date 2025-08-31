# 🚀 Mid Level 1: HTML Avanzado y APIs del Navegador

## 🧭 Navegación del Curso

**← Anterior**: [Junior Level 3: Formularios y Multimedia](../junior_3/README.md)  
**Siguiente →**: [Mid Level 2: Accesibilidad y SEO](../midLevel_2/README.md)

---

## 📚 Descripción

En este nivel aprenderás sobre elementos HTML avanzados, APIs del navegador modernas y mejores prácticas para crear aplicaciones web interactivas y de alto rendimiento.

## 🎯 Objetivos de Aprendizaje

- Usar elementos HTML5 avanzados y de interacción
- Implementar APIs del navegador (Geolocalización, LocalStorage)
- Crear funcionalidades de Drag & Drop
- Usar Web Workers para tareas pesadas
- Implementar Service Workers para PWA
- Aplicar mejores prácticas de rendimiento y seguridad

## 📖 Contenido Teórico

### 1. HTML Avanzado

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

### 2. APIs del Navegador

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

**Características de la API de Geolocalización:**
- `getCurrentPosition()`: Obtener posición actual
- `watchPosition()`: Monitorear cambios de posición
- `clearWatch()`: Detener monitoreo
- Opciones de precisión y timeout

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

**Tipos de almacenamiento:**
- `localStorage`: Persistente entre sesiones
- `sessionStorage`: Solo para la sesión actual
- `IndexedDB`: Base de datos del navegador
- `WebSQL`: Base de datos SQL (deprecada)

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

**Eventos de Drag & Drop:**
- `dragstart`: Inicio del arrastre
- `drag`: Durante el arrastre
- `dragenter`: Entrar en zona de destino
- `dragover`: Sobre zona de destino
- `drop`: Soltar elemento
- `dragend`: Fin del arrastre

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

**Archivo worker.js:**
```javascript
self.onmessage = function(e) {
    if (e.data === 'iniciar') {
        // Simular trabajo pesado
        let resultado = 0;
        for (let i = 0; i < 1000000000; i++) {
            resultado += i;
        }
        self.postMessage('Resultado: ' + resultado);
    }
};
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

**Archivo sw.js básico:**
```javascript
const CACHE_NAME = 'mi-app-v1';
const urlsToCache = [
    '/',
    '/styles.css',
    '/script.js',
    '/imagenes/logo.png'
];

self.addEventListener('install', function(event) {
    event.waitUntil(
        caches.open(CACHE_NAME)
            .then(function(cache) {
                return cache.addAll(urlsToCache);
            })
    );
});

self.addEventListener('fetch', function(event) {
    event.respondWith(
        caches.match(event.request)
            .then(function(response) {
                return response || fetch(event.request);
            })
    );
});
```

### 3. Mejores Prácticas de HTML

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

## 🎯 EJERCICIOS PRÁCTICOS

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

## 🎯 PROYECTO INTEGRADOR: Aplicación de Notas

**Descripción**: Crea una aplicación de notas completa que use todas las APIs del navegador aprendidas.

**Requisitos del Proyecto**:
1. **Interfaz de usuario** con formularios y listas
2. **LocalStorage** para persistencia de datos
3. **Drag & Drop** para reorganizar notas
4. **Geolocalización** para etiquetar notas con ubicación
5. **Service Worker** para funcionalidad offline
6. **Web Workers** para procesamiento de texto
7. **Accesibilidad completa** con ARIA
8. **Responsive design** para todos los dispositivos
9. **Validación de formularios** robusta
10. **Manejo de errores** y estados de carga

**Criterios de Evaluación**:
- ✅ APIs del navegador implementadas correctamente
- ✅ Funcionalidad offline con Service Worker
- ✅ Persistencia de datos con LocalStorage
- ✅ Interfaz de usuario intuitiva
- ✅ Código HTML válido y semántico
- ✅ Manejo de errores apropiado

---

## 🧠 Quiz de Autoevaluación

### Pregunta 1
¿Qué API del navegador se usa para almacenar datos persistentes?
- [ ] `sessionStorage`
- [ ] `localStorage`
- [ ] `cookieStorage`
- [ ] `webStorage`

### Pregunta 2
¿Cuál es el propósito principal de los Web Workers?
- [ ] Mejorar la apariencia visual
- [ ] Ejecutar tareas pesadas sin bloquear la UI
- [ ] Reducir el tamaño del archivo
- [ ] Agregar animaciones

### Percunta 3
¿Qué elemento HTML se usa para crear contenido expandible?
- [ ] `<expand>`
- [ ] `<details>`
- [ ] `<collapsible>`
- [ ] `<toggle>`

### Pregunta 4
¿Cuál es la función del Service Worker?
- [ ] Mejorar el rendimiento de la página
- [ ] Actuar como proxy entre la app y la red
- [ ] Validar formularios
- [ ] Crear animaciones

### Pregunta 5
¿Qué atributo se usa para hacer un elemento arrastrable?
- [ ] `draggable="true"`
- [ ] `drag="enable"`
- [ ] `movable="true"`
- [ ] `transport="yes"`

---

## 📚 CONCEPTOS CLAVE A RECORDAR

1. **Los elementos semánticos mejoran SEO y accesibilidad**
2. **Las APIs del navegador permiten funcionalidades avanzadas**
3. **El almacenamiento local es útil para datos temporales**
4. **Los Web Workers mejoran el rendimiento de la aplicación**
5. **Las mejores prácticas de seguridad son esenciales**
6. **Los Service Workers permiten funcionalidad offline**
7. **El Drag & Drop mejora la experiencia de usuario**
8. **La geolocalización permite apps basadas en ubicación**

## 🚀 PRÓXIMO NIVEL

En el siguiente nivel (Mid Level 2) aprenderemos sobre:
- Accesibilidad avanzada y SEO
- Meta tags y Open Graph
- Microdatos y schema.org
- Optimización para motores de búsqueda
- Estándares de accesibilidad web

---

## 📚 RECURSOS ADICIONALES

### Documentación Oficial
- [HTML5 Advanced Features](https://developer.mozilla.org/es/docs/Web/HTML)
- [Web APIs](https://developer.mozilla.org/es/docs/Web/API)
- [HTML Best Practices](https://developer.mozilla.org/es/docs/Learn/HTML/Introduction_to_HTML)
- [Web Performance](https://web.dev/performance/)

### Herramientas de Desarrollo
- [Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools)
- [Firefox Developer Tools](https://developer.mozilla.org/es/docs/Tools)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse)

### APIs del Navegador
- [Geolocation API](https://developer.mozilla.org/es/docs/Web/API/Geolocation_API)
- [Web Storage API](https://developer.mozilla.org/es/docs/Web/API/Web_Storage_API)
- [Drag and Drop API](https://developer.mozilla.org/es/docs/Web/API/HTML_Drag_and_Drop_API)
- [Service Workers](https://developer.mozilla.org/es/docs/Web/API/Service_Worker_API)

---

## 🎯 Checklist de Competencias

### ✅ Al finalizar este nivel podrás:
- [ ] Usar elementos HTML5 avanzados apropiadamente
- [ ] Implementar APIs del navegador modernas
- [ ] Crear funcionalidades de Drag & Drop
- [ ] Usar Web Workers para tareas pesadas
- [ ] Implementar Service Workers básicos
- [ ] Aplicar mejores prácticas de rendimiento
- [ ] Crear aplicaciones web interactivas
- [ ] Manejar almacenamiento local del navegador
- [ ] Implementar geolocalización en aplicaciones
- [ ] Crear funcionalidades offline básicas

**¡Excelente trabajo! Has dominado las APIs del navegador y HTML avanzado. Estás listo para aprender sobre accesibilidad avanzada y SEO.** 🎉
