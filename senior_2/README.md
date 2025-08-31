# 🏆 Senior Level 2: Performance y Optimización

## 🧭 Navegación del Curso

**← Anterior**: [Senior Level 1: Patrones de Diseño](../senior_1/README.md)  
**Siguiente →**: [Senior Level 3: PWA y Tecnologías](../senior_3/README.md)

---

## Descripción del Módulo

En este módulo aprenderás técnicas avanzadas de optimización de performance para aplicaciones web HTML. Dominarás la optimización de carga, renderizado, y experiencia del usuario, implementando las mejores prácticas para crear aplicaciones web rápidas y eficientes.

## Objetivos de Aprendizaje

- Optimizar el tiempo de carga de páginas web
- Implementar técnicas de renderizado eficiente
- Optimizar la experiencia del usuario (UX)
- Implementar lazy loading y code splitting
- Optimizar para Core Web Vitals

## Contenido Teórico

### 1. Optimización de Carga

#### Lazy Loading de Imágenes
```html
<!-- Lazy loading nativo con loading="lazy" -->
<img src="placeholder.jpg" 
     data-src="imagen-real.jpg" 
     loading="lazy" 
     alt="Descripción de la imagen"
     class="lazy-image">

<!-- Lazy loading con Intersection Observer -->
<img src="placeholder.jpg" 
     data-src="imagen-real.jpg" 
     alt="Descripción de la imagen"
     class="lazy-image"
     data-loaded="false">

<script>
class LazyLoader {
  constructor() {
    this.images = document.querySelectorAll('.lazy-image[data-loaded="false"]');
    this.observer = null;
    this.init();
  }
  
  init() {
    if ('IntersectionObserver' in window) {
      this.setupIntersectionObserver();
    } else {
      this.loadAllImages();
    }
  }
  
  setupIntersectionObserver() {
    this.observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          this.loadImage(entry.target);
        }
      });
    }, {
      rootMargin: '50px 0px',
      threshold: 0.01
    });
    
    this.images.forEach(img => this.observer.observe(img));
  }
  
  loadImage(img) {
    const src = img.dataset.src;
    if (src) {
      img.src = src;
      img.dataset.loaded = 'true';
      img.classList.add('loaded');
      this.observer.unobserve(img);
    }
  }
  
  loadAllImages() {
    this.images.forEach(img => this.loadImage(img));
  }
}

// Inicializar lazy loader
document.addEventListener('DOMContentLoaded', () => {
  new LazyLoader();
});
</script>
```

#### Preload y Prefetch
```html
<!-- Preload de recursos críticos -->
<head>
  <link rel="preload" href="critical-styles.css" as="style">
  <link rel="preload" href="main-font.woff2" as="font" type="font/woff2" crossorigin>
  <link rel="preload" href="hero-image.jpg" as="image">
  
  <!-- Prefetch de recursos no críticos -->
  <link rel="prefetch" href="non-critical-script.js">
  <link rel="prefetch" href="gallery-images/">
  
  <!-- DNS prefetch para dominios externos -->
  <link rel="dns-prefetch" href="//cdn.example.com">
  <link rel="dns-prefetch" href="//api.example.com">
  
  <!-- Preconnect para conexiones críticas -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://cdn.example.com">
</head>
```

### 2. Optimización de Renderizado

#### Critical CSS Inline
```html
<!-- CSS crítico inline -->
<head>
  <style>
    /* Estilos críticos para above-the-fold */
    .hero-section {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: linear-gradient(45deg, #667eea 0%, #764ba2 100%);
    }
    
    .hero-title {
      font-size: 3rem;
      color: white;
      text-align: center;
      margin: 0;
    }
    
    .hero-subtitle {
      font-size: 1.5rem;
      color: rgba(255, 255, 255, 0.8);
      text-align: center;
      margin-top: 1rem;
    }
    
    /* Estilos para botones críticos */
    .cta-button {
      display: inline-block;
      padding: 1rem 2rem;
      background: #ff6b6b;
      color: white;
      text-decoration: none;
      border-radius: 5px;
      font-weight: bold;
      margin-top: 2rem;
      transition: background 0.3s ease;
    }
    
    .cta-button:hover {
      background: #ff5252;
    }
  </style>
  
  <!-- CSS no crítico cargado de forma asíncrona -->
  <link rel="preload" href="non-critical.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
  <noscript><link rel="stylesheet" href="non-critical.css"></noscript>
</head>
```

#### Renderizado Progresivo
```html
<!-- Estructura para renderizado progresivo -->
<div class="progressive-render">
  <!-- Skeleton loader -->
  <div class="skeleton-loader" id="skeleton">
    <div class="skeleton-header">
      <div class="skeleton-title"></div>
      <div class="skeleton-subtitle"></div>
    </div>
    <div class="skeleton-content">
      <div class="skeleton-line"></div>
      <div class="skeleton-line"></div>
      <div class="skeleton-line"></div>
    </div>
  </div>
  
  <!-- Contenido real (inicialmente oculto) -->
  <div class="real-content" id="real-content" style="display: none;">
    <header class="content-header">
      <h1 class="content-title">Título Real</h1>
      <p class="content-subtitle">Subtítulo real del contenido</p>
    </header>
    <main class="content-body">
      <p>Contenido real de la página...</p>
    </main>
  </div>
</div>

<script>
class ProgressiveRenderer {
  constructor() {
    this.skeleton = document.getElementById('skeleton');
    this.realContent = document.getElementById('real-content');
    this.init();
  }
  
  init() {
    // Simular carga de contenido
    setTimeout(() => {
      this.showRealContent();
    }, 1000);
  }
  
  showRealContent() {
    this.skeleton.style.opacity = '0';
    this.realContent.style.display = 'block';
    
    setTimeout(() => {
      this.skeleton.remove();
    }, 300);
  }
}

// Inicializar renderizado progresivo
document.addEventListener('DOMContentLoaded', () => {
  new ProgressiveRenderer();
});
</script>
```

### 3. Optimización de JavaScript

#### Code Splitting y Lazy Loading
```html
<!-- Carga condicional de módulos -->
<div class="dynamic-module-container">
  <button id="load-module-btn" class="btn btn-primary">
    Cargar Módulo Avanzado
  </button>
  <div id="module-content"></div>
</div>

<script>
class ModuleLoader {
  constructor() {
    this.loadedModules = new Set();
    this.init();
  }
  
  init() {
    document.getElementById('load-module-btn').addEventListener('click', () => {
      this.loadModule('advanced-module');
    });
  }
  
  async loadModule(moduleName) {
    if (this.loadedModules.has(moduleName)) {
      console.log('Módulo ya cargado');
      return;
    }
    
    try {
      const module = await this.importModule(moduleName);
      this.renderModule(module);
      this.loadedModules.add(moduleName);
    } catch (error) {
      console.error('Error cargando módulo:', error);
    }
  }
  
  async importModule(moduleName) {
    switch (moduleName) {
      case 'advanced-module':
        return await import('./modules/advanced-module.js');
      case 'chart-module':
        return await import('./modules/chart-module.js');
      default:
        throw new Error(`Módulo ${moduleName} no encontrado`);
    }
  }
  
  renderModule(module) {
    const container = document.getElementById('module-content');
    container.innerHTML = module.default.render();
    
    if (module.default.init) {
      module.default.init();
    }
  }
}

// Inicializar cargador de módulos
document.addEventListener('DOMContentLoaded', () => {
  new ModuleLoader();
});
</script>
```

#### Debouncing y Throttling
```html
<!-- Ejemplo de debouncing en búsqueda -->
<div class="search-container">
  <input type="text" 
         id="search-input" 
         placeholder="Buscar..."
         class="search-input">
  <div id="search-results" class="search-results"></div>
</div>

<script>
class SearchOptimizer {
  constructor() {
    this.searchInput = document.getElementById('search-input');
    this.searchResults = document.getElementById('search-results');
    this.debounceTimer = null;
    this.throttleTimer = null;
    this.init();
  }
  
  init() {
    // Debouncing para búsqueda
    this.searchInput.addEventListener('input', (e) => {
      this.debounceSearch(e.target.value);
    });
    
    // Throttling para scroll
    window.addEventListener('scroll', () => {
      this.throttleScroll();
    });
  }
  
  debounceSearch(query) {
    clearTimeout(this.debounceTimer);
    
    this.debounceTimer = setTimeout(() => {
      this.performSearch(query);
    }, 300);
  }
  
  throttleScroll() {
    if (!this.throttleTimer) {
      this.throttleTimer = setTimeout(() => {
        this.handleScroll();
        this.throttleTimer = null;
      }, 100);
    }
  }
  
  async performSearch(query) {
    if (query.length < 2) {
      this.searchResults.innerHTML = '';
      return;
    }
    
    try {
      // Simular búsqueda en API
      const results = await this.searchAPI(query);
      this.displayResults(results);
    } catch (error) {
      console.error('Error en búsqueda:', error);
    }
  }
  
  async searchAPI(query) {
    // Simulación de API call
    return new Promise(resolve => {
      setTimeout(() => {
        resolve([
          `Resultado 1 para "${query}"`,
          `Resultado 2 para "${query}"`,
          `Resultado 3 para "${query}"`
        ]);
      }, 200);
    });
  }
  
  displayResults(results) {
    this.searchResults.innerHTML = results
      .map(result => `<div class="search-result">${result}</div>`)
      .join('');
  }
  
  handleScroll() {
    // Lógica para scroll throttled
    console.log('Scroll manejado con throttling');
  }
}

// Inicializar optimizador de búsqueda
document.addEventListener('DOMContentLoaded', () => {
  new SearchOptimizer();
});
</script>
```

### 4. Optimización de Core Web Vitals

#### Largest Contentful Paint (LCP)
```html
<!-- Optimización para LCP -->
<div class="lcp-optimized">
  <!-- Imagen hero optimizada -->
  <img src="hero-image.webp" 
       alt="Imagen principal de la página"
       class="hero-image"
       width="1200" 
       height="600"
       fetchpriority="high">
  
  <!-- Texto crítico optimizado -->
  <h1 class="hero-title">Título Principal Optimizado</h1>
  
  <!-- CSS crítico inline para LCP -->
  <style>
    .hero-image {
      width: 100%;
      height: auto;
      max-width: 1200px;
      display: block;
    }
    
    .hero-title {
      font-size: clamp(2rem, 5vw, 4rem);
      font-weight: bold;
      color: #333;
      margin: 2rem 0;
      text-align: center;
    }
  </style>
</div>
```

#### First Input Delay (FID) y Cumulative Layout Shift (CLS)
```html
<!-- Optimización para FID y CLS -->
<div class="layout-stable">
  <!-- Contenedor con dimensiones fijas -->
  <div class="content-container" style="min-height: 400px;">
    <!-- Imagen con dimensiones explícitas -->
    <img src="content-image.jpg" 
         alt="Imagen de contenido"
         width="400" 
         height="300"
         class="content-image">
    
    <!-- Texto con altura mínima para evitar CLS -->
    <div class="text-content" style="min-height: 200px;">
      <h2>Contenido Estable</h2>
      <p>Este contenido tiene dimensiones fijas para evitar layout shifts.</p>
    </div>
  </div>
  
  <!-- Botones con eventos optimizados -->
  <button class="btn btn-primary" id="action-btn">
    Acción Principal
  </button>
</div>

<script>
class PerformanceOptimizer {
  constructor() {
    this.init();
  }
  
  init() {
    this.optimizeEventHandlers();
    this.preventLayoutShifts();
  }
  
  optimizeEventHandlers() {
    const actionBtn = document.getElementById('action-btn');
    
    // Usar passive listeners para mejor FID
    actionBtn.addEventListener('click', (e) => {
      this.handleAction(e);
    }, { passive: true });
  }
  
  handleAction(event) {
    // Lógica de acción optimizada
    console.log('Acción ejecutada');
  }
  
  preventLayoutShifts() {
    // Prevenir CLS con dimensiones explícitas
    const images = document.querySelectorAll('img');
    
    images.forEach(img => {
      if (!img.complete) {
        img.style.visibility = 'hidden';
        img.addEventListener('load', () => {
          img.style.visibility = 'visible';
        });
      }
    });
  }
}

// Inicializar optimizador de performance
document.addEventListener('DOMContentLoaded', () => {
  new PerformanceOptimizer();
});
</script>
```

### 5. Optimización de Recursos

#### Compresión y Minificación
```html
<!-- Configuración para compresión -->
<head>
  <!-- Recursos comprimidos -->
  <link rel="stylesheet" href="styles.min.css">
  <script src="app.min.js" defer></script>
  
  <!-- Recursos con compresión Brotli/Gzip -->
  <link rel="preload" href="fonts.woff2" as="font" type="font/woff2" crossorigin>
  
  <!-- Service Worker para cache -->
  <script>
    if ('serviceWorker' in navigator) {
      navigator.serviceWorker.register('/sw.js');
    }
  </script>
</head>
```

#### Service Worker para Cache
```javascript
// sw.js - Service Worker para optimización
const CACHE_NAME = 'app-cache-v1';
const urlsToCache = [
  '/',
  '/styles.min.css',
  '/app.min.js',
  '/images/hero.webp'
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then((cache) => cache.addAll(urlsToCache))
  );
});

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request)
      .then((response) => {
        if (response) {
          return response;
        }
        return fetch(event.request);
      })
  );
});
```

## Ejercicios Prácticos

### Ejercicio 1: Lazy Loading de Imágenes
Implementa un sistema completo de lazy loading para una galería de imágenes.

**Requisitos:**
- Intersection Observer API
- Placeholder images
- Transiciones suaves
- Fallback para navegadores antiguos

### Ejercicio 2: Critical CSS Inline
Crea un sistema que identifique y extraiga CSS crítico automáticamente.

**Requisitos:**
- Análisis de above-the-fold
- Extracción automática de CSS
- Inline de estilos críticos
- Carga diferida de CSS no crítico

### Ejercicio 3: Code Splitting
Implementa un sistema de carga condicional de módulos JavaScript.

**Requisitos:**
- Dynamic imports
- Lazy loading de componentes
- Gestión de dependencias
- Fallbacks para errores

### Ejercicio 4: Performance Monitoring
Crea un sistema de monitoreo de performance en tiempo real.

**Requisitos:**
- Core Web Vitals tracking
- Métricas personalizadas
- Reporting en tiempo real
- Alertas de performance

### Ejercicio 5: Resource Optimization
Optimiza la carga de recursos para una aplicación web compleja.

**Requisitos:**
- Preload/Prefetch estratégico
- Compresión de recursos
- Service Worker cache
- Optimización de fuentes

### Ejercicio 6: Render Optimization
Implementa técnicas de renderizado optimizado.

**Requisitos:**
- Progressive rendering
- Skeleton loaders
- Virtual scrolling
- Optimización de reflows

### Ejercicio 7: Event Optimization
Optimiza el manejo de eventos para mejor FID.

**Requisitos:**
- Debouncing/Throttling
- Event delegation
- Passive listeners
- Optimización de scroll

### Ejercicio 8: Image Optimization
Crea un sistema completo de optimización de imágenes.

**Requisitos:**
- Formatos modernos (WebP, AVIF)
- Responsive images
- Art direction
- Lazy loading

### Ejercicio 9: Bundle Optimization
Optimiza el bundling y carga de JavaScript.

**Requisitos:**
- Tree shaking
- Code splitting
- Dynamic imports
- Bundle analysis

### Ejercicio 10: Performance Audit
Realiza una auditoría completa de performance.

**Requisitos:**
- Lighthouse audit
- Core Web Vitals
- Performance budgets
- Optimization roadmap

## Proyecto Integrador: Aplicación Web de Alto Performance

### Descripción
Crea una aplicación web que cumpla con todos los estándares de performance modernos.

### Características
- **Lazy loading** de todos los recursos
- **Critical CSS** inline
- **Code splitting** inteligente
- **Service Worker** para cache
- **Core Web Vitals** optimizados

### Requisitos Técnicos
- LCP < 2.5s
- FID < 100ms
- CLS < 0.1
- Lighthouse score > 90
- Service Worker implementado
- Lazy loading completo

## Autoevaluación

### Cuestionario
1. ¿Qué son los Core Web Vitals?
2. ¿Cómo se optimiza el LCP?
3. ¿Qué técnicas se usan para lazy loading?
4. ¿Cómo se previene el CLS?
5. ¿Qué es el code splitting?

### Conceptos Clave
- **Core Web Vitals**: Métricas de performance esenciales
- **Lazy Loading**: Carga diferida de recursos
- **Critical CSS**: Estilos críticos para renderizado
- **Code Splitting**: División de código en chunks
- **Service Worker**: Cache y optimización offline

## Siguiente Nivel

En Senior Level 3 aprenderemos sobre:
- **PWA y tecnologías emergentes**
- **Testing y debugging avanzado**
- **Integración con frameworks**
- **Arquitectura de aplicaciones**
- **Deployment y CI/CD**

## Recursos Adicionales

### Documentación
- [Web Performance](https://web.dev/performance/)
- [Core Web Vitals](https://web.dev/vitals/)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse)

### Herramientas
- [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci)
- [WebPageTest](https://www.webpagetest.org/)
- [PageSpeed Insights](https://pagespeed.web.dev/)

## Checklist de Competencias

- [ ] Implementar lazy loading de imágenes
- [ ] Optimizar Critical CSS
- [ ] Implementar code splitting
- [ ] Optimizar Core Web Vitals
- [ ] Configurar Service Worker
- [ ] Implementar preload/prefetch
- [ ] Optimizar eventos y scroll
- [ ] Comprimir y minificar recursos
- [ ] Monitorear performance
- [ ] Auditar aplicaciones web

---

**Tiempo estimado:** 25-30 horas  
**Nivel:** Senior  
**Prerrequisitos:** Senior Level 1 completado
