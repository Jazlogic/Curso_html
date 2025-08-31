# 🏆 Senior Level 3: PWA y Tecnologías Emergentes

## 🧭 Navegación del Curso

**← Anterior**: [Senior Level 2: Performance](../senior_2/README.md)  
**Siguiente →**: [Senior Level 4: Arquitectura Web](../senior_4/README.md)

---

## Descripción del Módulo

En este módulo aprenderás a crear Progressive Web Apps (PWA) avanzadas y a implementar las últimas tecnologías web emergentes. Dominarás el desarrollo de aplicaciones web que funcionan como apps nativas, tecnologías de realidad aumentada, y las tendencias más avanzadas del desarrollo web.

## Objetivos de Aprendizaje

- Crear Progressive Web Apps completas
- Implementar tecnologías de realidad aumentada
- Dominar Web Components avanzados
- Implementar APIs web modernas
- Crear aplicaciones web inmersivas

## Contenido Teórico

### 1. Progressive Web Apps (PWA)

#### Manifest Web App
```html
<!-- Manifest para PWA -->
<link rel="manifest" href="/manifest.json">

<!-- Meta tags para PWA -->
<meta name="theme-color" content="#2196F3">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Mi PWA">
<link rel="apple-touch-icon" href="/icons/icon-192x192.png">

<!-- Splash screen para iOS -->
<link rel="apple-touch-startup-image" href="/splash/apple-splash-2048x2732.png" media="(device-width: 1024px) and (device-height: 1366px) and (-webkit-device-pixel-ratio: 2) and (orientation: portrait)">
```

```json
{
  "name": "Mi Aplicación PWA",
  "short_name": "MiApp",
  "description": "Una aplicación web progresiva avanzada",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#2196F3",
  "orientation": "portrait-primary",
  "scope": "/",
  "lang": "es",
  "icons": [
    {
      "src": "/icons/icon-72x72.png",
      "sizes": "72x72",
      "type": "image/png",
      "purpose": "maskable any"
    },
    {
      "src": "/icons/icon-192x192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "maskable any"
    },
    {
      "src": "/icons/icon-512x512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable any"
    }
  ],
  "shortcuts": [
    {
      "name": "Inicio",
      "short_name": "Inicio",
      "description": "Ir a la página de inicio",
      "url": "/",
      "icons": [
        {
          "src": "/icons/home-96x96.png",
          "sizes": "96x96"
        }
      ]
    }
  ],
  "categories": ["productivity", "utilities"],
  "screenshots": [
    {
      "src": "/screenshots/desktop.png",
      "sizes": "1280x720",
      "type": "image/png",
      "form_factor": "wide"
    }
  ]
}
```

#### Service Worker Avanzado
```javascript
// sw.js - Service Worker avanzado para PWA
const CACHE_NAME = 'pwa-cache-v2';
const STATIC_CACHE = 'static-cache-v2';
const DYNAMIC_CACHE = 'dynamic-cache-v2';

// Estrategias de cache
const CACHE_STRATEGIES = {
  CACHE_FIRST: 'cache-first',
  NETWORK_FIRST: 'network-first',
  STALE_WHILE_REVALIDATE: 'stale-while-revalidate',
  NETWORK_ONLY: 'network-only'
};

// Recursos para cache estático
const STATIC_RESOURCES = [
  '/',
  '/index.html',
  '/styles/main.css',
  '/scripts/app.js',
  '/images/logo.png',
  '/manifest.json'
];

// Recursos para cache dinámico
const DYNAMIC_RESOURCES = [
  '/api/data',
  '/api/users'
];

class AdvancedServiceWorker {
  constructor() {
    this.init();
  }
  
  init() {
    this.install();
    this.activate();
    this.fetch();
    this.message();
    this.sync();
    this.push();
  }
  
  install() {
    self.addEventListener('install', (event) => {
      event.waitUntil(
        Promise.all([
          caches.open(STATIC_CACHE).then(cache => cache.addAll(STATIC_RESOURCES)),
          caches.open(DYNAMIC_CACHE).then(cache => cache.addAll(DYNAMIC_RESOURCES))
        ])
      );
    });
  }
  
  activate() {
    self.addEventListener('activate', (event) => {
      event.waitUntil(
        caches.keys().then(cacheNames => {
          return Promise.all(
            cacheNames.map(cacheName => {
              if (cacheName !== STATIC_CACHE && cacheName !== DYNAMIC_CACHE) {
                return caches.delete(cacheName);
              }
            })
          );
        })
      );
    });
  }
  
  fetch() {
    self.addEventListener('fetch', (event) => {
      const { request } = event;
      const url = new URL(request.url);
      
      // Estrategia para diferentes tipos de recursos
      if (this.isStaticResource(request)) {
        event.respondWith(this.cacheFirst(request));
      } else if (this.isApiRequest(request)) {
        event.respondWith(this.networkFirst(request));
      } else {
        event.respondWith(this.staleWhileRevalidate(request));
      }
    });
  }
  
  async cacheFirst(request) {
    const cachedResponse = await caches.match(request);
    if (cachedResponse) {
      return cachedResponse;
    }
    
    try {
      const networkResponse = await fetch(request);
      const cache = await caches.open(STATIC_CACHE);
      cache.put(request, networkResponse.clone());
      return networkResponse;
    } catch (error) {
      return new Response('Error de red', { status: 503 });
    }
  }
  
  async networkFirst(request) {
    try {
      const networkResponse = await fetch(request);
      const cache = await caches.open(DYNAMIC_CACHE);
      cache.put(request, networkResponse.clone());
      return networkResponse;
    } catch (error) {
      const cachedResponse = await caches.match(request);
      if (cachedResponse) {
        return cachedResponse;
      }
      return new Response('Error de red', { status: 503 });
    }
  }
  
  async staleWhileRevalidate(request) {
    const cache = await caches.open(DYNAMIC_CACHE);
    const cachedResponse = await cache.match(request);
    
    const fetchPromise = fetch(request).then(networkResponse => {
      cache.put(request, networkResponse.clone());
      return networkResponse;
    });
    
    return cachedResponse || fetchPromise;
  }
  
  isStaticResource(request) {
    return STATIC_RESOURCES.some(resource => 
      request.url.includes(resource)
    );
  }
  
  isApiRequest(request) {
    return request.url.includes('/api/');
  }
  
  message() {
    self.addEventListener('message', (event) => {
      if (event.data && event.data.type === 'SKIP_WAITING') {
        self.skipWaiting();
      }
    });
  }
  
  sync() {
    self.addEventListener('sync', (event) => {
      if (event.tag === 'background-sync') {
        event.waitUntil(this.doBackgroundSync());
      }
    });
  }
  
  async doBackgroundSync() {
    // Sincronización en segundo plano
    console.log('Sincronización en segundo plano');
  }
  
  push() {
    self.addEventListener('push', (event) => {
      const options = {
        body: event.data ? event.data.text() : 'Notificación push',
        icon: '/icons/icon-192x192.png',
        badge: '/icons/badge-72x72.png',
        vibrate: [100, 50, 100],
        data: {
          dateOfArrival: Date.now(),
          primaryKey: 1
        },
        actions: [
          {
            action: 'explore',
            title: 'Ver más',
            icon: '/icons/checkmark.png'
          },
          {
            action: 'close',
            title: 'Cerrar',
            icon: '/icons/xmark.png'
          }
        ]
      };
      
      event.waitUntil(
        self.registration.showNotification('Mi PWA', options)
      );
    });
  }
}

// Inicializar Service Worker
new AdvancedServiceWorker();
```

### 2. Web Components Avanzados

#### Custom Elements con Shadow DOM
```html
<!-- Componente de tarjeta de usuario avanzado -->
<user-card 
  data-user-id="123"
  data-user-name="Juan Pérez"
  data-user-role="Desarrollador Senior"
  data-user-avatar="/avatars/juan.jpg">
</user-card>

<script>
class UserCard extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: 'open' });
    this.userData = {};
    this.init();
  }
  
  static get observedAttributes() {
    return ['data-user-id', 'data-user-name', 'data-user-role', 'data-user-avatar'];
  }
  
  init() {
    this.extractUserData();
    this.render();
    this.bindEvents();
  }
  
  extractUserData() {
    this.userData = {
      id: this.getAttribute('data-user-id'),
      name: this.getAttribute('data-user-name'),
      role: this.getAttribute('data-user-role'),
      avatar: this.getAttribute('data-user-avatar')
    };
  }
  
  render() {
    this.shadowRoot.innerHTML = `
      <style>
        :host {
          display: block;
          font-family: Arial, sans-serif;
          border-radius: 8px;
          box-shadow: 0 2px 8px rgba(0,0,0,0.1);
          overflow: hidden;
          transition: transform 0.2s ease, box-shadow 0.2s ease;
        }
        
        :host(:hover) {
          transform: translateY(-2px);
          box-shadow: 0 4px 16px rgba(0,0,0,0.15);
        }
        
        .card-header {
          background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
          color: white;
          padding: 20px;
          text-align: center;
        }
        
        .avatar {
          width: 80px;
          height: 80px;
          border-radius: 50%;
          border: 3px solid white;
          margin: 0 auto 15px;
          display: block;
          object-fit: cover;
        }
        
        .user-name {
          font-size: 1.5rem;
          font-weight: bold;
          margin: 0 0 5px 0;
        }
        
        .user-role {
          font-size: 1rem;
          opacity: 0.9;
          margin: 0;
        }
        
        .card-body {
          padding: 20px;
        }
        
        .user-stats {
          display: grid;
          grid-template-columns: repeat(3, 1fr);
          gap: 15px;
          margin-bottom: 20px;
        }
        
        .stat-item {
          text-align: center;
        }
        
        .stat-value {
          font-size: 1.5rem;
          font-weight: bold;
          color: #667eea;
        }
        
        .stat-label {
          font-size: 0.8rem;
          color: #666;
          text-transform: uppercase;
        }
        
        .card-actions {
          display: flex;
          gap: 10px;
        }
        
        .btn {
          flex: 1;
          padding: 10px;
          border: none;
          border-radius: 5px;
          cursor: pointer;
          font-weight: bold;
          transition: background-color 0.2s ease;
        }
        
        .btn-primary {
          background: #667eea;
          color: white;
        }
        
        .btn-primary:hover {
          background: #5a6fd8;
        }
        
        .btn-secondary {
          background: #f8f9fa;
          color: #333;
          border: 1px solid #dee2e6;
        }
        
        .btn-secondary:hover {
          background: #e9ecef;
        }
      </style>
      
      <div class="card-header">
        <img class="avatar" src="${this.userData.avatar}" alt="${this.userData.name}">
        <h2 class="user-name">${this.userData.name}</h2>
        <p class="user-role">${this.userData.role}</p>
      </div>
      
      <div class="card-body">
        <div class="user-stats">
          <div class="stat-item">
            <div class="stat-value">42</div>
            <div class="stat-label">Proyectos</div>
          </div>
          <div class="stat-item">
            <div class="stat-value">98%</div>
            <div class="stat-label">Satisfacción</div>
          </div>
          <div class="stat-item">
            <div class="stat-value">5.0</div>
            <div class="stat-label">Rating</div>
          </div>
        </div>
        
        <div class="card-actions">
          <button class="btn btn-primary" data-action="view">Ver Perfil</button>
          <button class="btn btn-secondary" data-action="contact">Contactar</button>
        </div>
      </div>
    `;
  }
  
  bindEvents() {
    const buttons = this.shadowRoot.querySelectorAll('.btn');
    buttons.forEach(button => {
      button.addEventListener('click', (e) => {
        const action = e.target.dataset.action;
        this.handleAction(action);
      });
    });
  }
  
  handleAction(action) {
    const event = new CustomEvent('userCardAction', {
      detail: {
        action,
        userId: this.userData.id,
        userName: this.userData.name
      },
      bubbles: true,
      composed: true
    });
    
    this.dispatchEvent(event);
  }
  
  attributeChangedCallback(name, oldValue, newValue) {
    if (oldValue !== newValue) {
      this.extractUserData();
      this.render();
      this.bindEvents();
    }
  }
  
  // Métodos públicos para manipulación externa
  updateUserData(newData) {
    Object.assign(this.userData, newData);
    this.render();
    this.bindEvents();
  }
  
  highlight() {
    this.shadowRoot.host.style.transform = 'scale(1.05)';
    this.shadowRoot.host.style.boxShadow = '0 8px 32px rgba(0,0,0,0.2)';
    
    setTimeout(() => {
      this.shadowRoot.host.style.transform = '';
      this.shadowRoot.host.style.boxShadow = '';
    }, 300);
  }
}

// Registrar el componente personalizado
customElements.define('user-card', UserCard);

// Uso del componente
document.addEventListener('userCardAction', (e) => {
  console.log('Acción del usuario:', e.detail);
});
</script>
```

### 3. Realidad Aumentada Web (WebAR)

#### WebXR Device API
```html
<!-- Experiencia de realidad aumentada -->
<div class="ar-container">
  <button id="start-ar" class="ar-button">Iniciar Experiencia AR</button>
  <div id="ar-status" class="ar-status"></div>
</div>

<script>
class WebARExperience {
  constructor() {
    this.session = null;
    this.referenceSpace = null;
    this.init();
  }
  
  async init() {
    if ('xr' in navigator) {
      this.checkARSupport();
    } else {
      this.showError('WebXR no está soportado en este dispositivo');
    }
  }
  
  async checkARSupport() {
    try {
      const isSupported = await navigator.xr.isSessionSupported('immersive-ar');
      
      if (isSupported) {
        this.setupARButton();
      } else {
        this.showError('Realidad aumentada no está soportada');
      }
    } catch (error) {
      this.showError('Error verificando soporte AR: ' + error.message);
    }
  }
  
  setupARButton() {
    const arButton = document.getElementById('start-ar');
    arButton.addEventListener('click', () => this.startARSession());
    arButton.style.display = 'block';
  }
  
  async startARSession() {
    try {
      this.session = await navigator.xr.requestSession('immersive-ar', {
        requiredFeatures: ['hit-test', 'dom-overlay'],
        domOverlay: { root: document.getElementById('ar-overlay') }
      });
      
      this.session.addEventListener('end', () => this.onSessionEnd());
      this.session.addEventListener('select', (event) => this.onSelect(event));
      
      this.setupSession();
      this.updateStatus('Sesión AR iniciada');
      
    } catch (error) {
      this.showError('Error iniciando sesión AR: ' + error.message);
    }
  }
  
  setupSession() {
    const canvas = document.createElement('canvas');
    const gl = canvas.getContext('webgl', { xrCompatible: true });
    
    this.session.updateRenderState({
      baseLayer: new XRWebGLLayer(this.session, gl)
    });
    
    this.referenceSpace = await this.session.requestReferenceSpace('viewer');
    this.session.requestAnimationFrame((time, frame) => this.renderFrame(time, frame));
  }
  
  renderFrame(time, frame) {
    const session = frame.session;
    const pose = frame.getViewerPose(this.referenceSpace);
    
    if (pose) {
      const view = pose.views[0];
      
      // Renderizar escena AR
      this.renderARScene(view, gl);
    }
    
    session.requestAnimationFrame((time, frame) => this.renderFrame(time, frame));
  }
  
  renderARScene(view, gl) {
    // Configurar viewport
    const viewport = session.renderState.baseLayer.getViewport(view);
    gl.viewport(viewport.x, viewport.y, viewport.width, viewport.height);
    
    // Renderizar contenido AR
    gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT);
    
    // Aquí iría la lógica de renderizado 3D
    this.drawARObject(gl, view);
  }
  
  drawARObject(gl, view) {
    // Dibujar objeto 3D en AR
    // Implementación simplificada
    console.log('Renderizando objeto AR');
  }
  
  onSelect(event) {
    // Manejar selección en AR
    const hitTestResults = event.frame.getHitTestResults(event.inputSource);
    
    if (hitTestResults.length > 0) {
      const hit = hitTestResults[0];
      const pose = hit.getPose(this.referenceSpace);
      
      // Colocar objeto en el punto seleccionado
      this.placeARObject(pose);
    }
  }
  
  placeARObject(pose) {
    // Colocar objeto 3D en la posición del hit test
    console.log('Objeto colocado en:', pose);
  }
  
  onSessionEnd() {
    this.session = null;
    this.referenceSpace = null;
    this.updateStatus('Sesión AR finalizada');
  }
  
  updateStatus(message) {
    const status = document.getElementById('ar-status');
    status.textContent = message;
  }
  
  showError(message) {
    this.updateStatus('Error: ' + message);
  }
}

// Inicializar experiencia AR
document.addEventListener('DOMContentLoaded', () => {
  new WebARExperience();
});
</script>
```

### 4. APIs Web Modernas

#### Web Audio API Avanzada
```html
<!-- Sintetizador de audio web -->
<div class="audio-synthesizer">
  <div class="controls">
    <button id="play-btn" class="control-btn">▶️ Reproducir</button>
    <button id="stop-btn" class="control-btn">⏹️ Parar</button>
    <input type="range" id="frequency" min="20" max="2000" value="440" class="slider">
    <label for="frequency">Frecuencia: <span id="freq-value">440</span> Hz</label>
  </div>
  
  <div class="waveform-controls">
    <label>Forma de onda:</label>
    <select id="waveform">
      <option value="sine">Seno</option>
      <option value="square">Cuadrada</option>
      <option value="sawtooth">Sierra</option>
      <option value="triangle">Triangular</option>
    </select>
  </div>
  
  <div class="effects">
    <label>Efectos:</label>
    <input type="checkbox" id="reverb"> Reverb
    <input type="checkbox" id="delay"> Delay
    <input type="checkbox" id="distortion"> Distortion
  </div>
</div>

<script>
class AudioSynthesizer {
  constructor() {
    this.audioContext = null;
    this.oscillator = null;
    this.gainNode = null;
    this.effects = {};
    this.isPlaying = false;
    this.init();
  }
  
  async init() {
    try {
      this.audioContext = new (window.AudioContext || window.webkitAudioContext)();
      this.setupAudioNodes();
      this.bindEvents();
    } catch (error) {
      console.error('Error inicializando audio:', error);
    }
  }
  
  setupAudioNodes() {
    // Nodo de ganancia principal
    this.gainNode = this.audioContext.createGain();
    this.gainNode.gain.value = 0.3;
    
    // Conectar a la salida
    this.gainNode.connect(this.audioContext.destination);
    
    // Configurar efectos
    this.setupEffects();
  }
  
  setupEffects() {
    // Reverb
    this.effects.reverb = this.audioContext.createConvolver();
    this.createReverb();
    
    // Delay
    this.effects.delay = this.audioContext.createDelay(2.0);
    this.effects.delay.delayTime.value = 0.5;
    
    // Distortion
    this.effects.distortion = this.audioContext.createWaveShaper();
    this.createDistortion();
  }
  
  createReverb() {
    const sampleRate = this.audioContext.sampleRate;
    const length = sampleRate * 2;
    const impulse = this.audioContext.createBuffer(2, length, sampleRate);
    
    for (let channel = 0; channel < 2; channel++) {
      const channelData = impulse.getChannelData(channel);
      for (let i = 0; i < length; i++) {
        channelData[i] = (Math.random() * 2 - 1) * Math.exp(-i / (sampleRate * 0.1));
      }
    }
    
    this.effects.reverb.buffer = impulse;
  }
  
  createDistortion() {
    const curve = new Float32Array(44100);
    const deg = Math.PI / 180;
    
    for (let i = 0; i < 44100; i++) {
      const x = (i * 2) / 44100 - 1;
      curve[i] = ((3 + 20) * x * 20 * deg) / (Math.PI + 20 * Math.abs(x));
    }
    
    this.effects.distortion.curve = curve;
    this.effects.distortion.oversample = '4x';
  }
  
  bindEvents() {
    document.getElementById('play-btn').addEventListener('click', () => {
      this.isPlaying ? this.stop() : this.play();
    });
    
    document.getElementById('stop-btn').addEventListener('click', () => this.stop());
    
    document.getElementById('frequency').addEventListener('input', (e) => {
      this.updateFrequency(e.target.value);
    });
    
    document.getElementById('waveform').addEventListener('change', (e) => {
      this.updateWaveform(e.target.value);
    });
    
    // Efectos
    document.getElementById('reverb').addEventListener('change', (e) => {
      this.toggleEffect('reverb', e.target.checked);
    });
    
    document.getElementById('delay').addEventListener('change', (e) => {
      this.toggleEffect('delay', e.target.checked);
    });
    
    document.getElementById('distortion').addEventListener('change', (e) => {
      this.toggleEffect('distortion', e.target.checked);
    });
  }
  
  play() {
    if (this.audioContext.state === 'suspended') {
      this.audioContext.resume();
    }
    
    this.oscillator = this.audioContext.createOscillator();
    this.oscillator.type = document.getElementById('waveform').value;
    this.oscillator.frequency.value = document.getElementById('frequency').value;
    
    // Conectar oscilador a la cadena de efectos
    this.connectEffects();
    
    this.oscillator.start();
    this.isPlaying = true;
    
    document.getElementById('play-btn').textContent = '⏸️ Pausar';
  }
  
  stop() {
    if (this.oscillator) {
      this.oscillator.stop();
      this.oscillator = null;
    }
    
    this.isPlaying = false;
    document.getElementById('play-btn').textContent = '▶️ Reproducir';
  }
  
  connectEffects() {
    let currentNode = this.oscillator;
    
    // Aplicar efectos en orden
    if (document.getElementById('reverb').checked) {
      currentNode.connect(this.effects.reverb);
      currentNode = this.effects.reverb;
    }
    
    if (document.getElementById('delay').checked) {
      currentNode.connect(this.effects.delay);
      currentNode = this.effects.delay;
    }
    
    if (document.getElementById('distortion').checked) {
      currentNode.connect(this.effects.distortion);
      currentNode = this.effects.distortion;
    }
    
    // Conectar al nodo de ganancia
    currentNode.connect(this.gainNode);
  }
  
  updateFrequency(value) {
    if (this.oscillator) {
      this.oscillator.frequency.value = value;
    }
    document.getElementById('freq-value').textContent = value;
  }
  
  updateWaveform(type) {
    if (this.oscillator) {
      this.oscillator.type = type;
    }
  }
  
  toggleEffect(effectName, enabled) {
    if (enabled) {
      // Reconectar con el efecto
      this.reconnectEffects();
    } else {
      // Reconectar sin el efecto
      this.reconnectEffects();
    }
  }
  
  reconnectEffects() {
    if (this.oscillator) {
      this.stop();
      this.play();
    }
  }
}

// Inicializar sintetizador
document.addEventListener('DOMContentLoaded', () => {
  new AudioSynthesizer();
});
</script>
```

## Ejercicios Prácticos

### Ejercicio 1: PWA Completa
Crea una Progressive Web App completa con todas las funcionalidades.

**Requisitos:**
- Manifest completo
- Service Worker avanzado
- Instalación offline
- Push notifications

### Ejercicio 2: Web Components Avanzados
Desarrolla un sistema de componentes reutilizables con Shadow DOM.

**Requisitos:**
- Custom elements
- Shadow DOM
- Slots y templates
- Comunicación entre componentes

### Ejercicio 3: Experiencia AR Web
Implementa una experiencia de realidad aumentada básica.

**Requisitos:**
- WebXR Device API
- Hit testing
- Objetos 3D en AR
- Interacción táctil

### Ejercicio 4: Sintetizador de Audio
Crea un sintetizador de audio web completo.

**Requisitos:**
- Web Audio API
- Múltiples formas de onda
- Efectos de audio
- Control MIDI

### Ejercicio 5: Aplicación Offline
Desarrolla una aplicación que funcione completamente offline.

**Requisitos:**
- Service Worker
- Cache strategies
- Sincronización en segundo plano
- Gestión de datos offline

### Ejercicio 6: Componentes Web Interactivos
Crea componentes web con funcionalidades avanzadas.

**Requisitos:**
- Drag & drop
- Gestos táctiles
- Animaciones CSS
- Estados reactivos

### Ejercicio 7: API de Geolocalización Avanzada
Implementa funcionalidades avanzadas de geolocalización.

**Requisitos:**
- Tracking en tiempo real
- Geofencing
- Mapas interactivos
- Notificaciones de ubicación

### Ejercicio 8: Aplicación Web Inmersiva
Crea una experiencia web inmersiva con WebXR.

**Requisitos:**
- Navegación 3D
- Controles de movimiento
- Entorno inmersivo
- Interacción gestual

### Ejercicio 9: Sistema de Notificaciones
Desarrolla un sistema completo de notificaciones push.

**Requisitos:**
- Service Worker
- Push API
- Gestión de permisos
- Notificaciones personalizadas

### Ejercicio 10: Aplicación Web Híbrida
Crea una aplicación que combine PWA con tecnologías emergentes.

**Requisitos:**
- PWA completa
- Web Components
- APIs modernas
- Performance optimizada

## Proyecto Integrador: Plataforma Web Inmersiva

### Descripción
Crea una plataforma web completa que integre PWA, Web Components y tecnologías emergentes.

### Características
- **PWA completa** con funcionalidades offline
- **Web Components** reutilizables
- **Experiencias AR** integradas
- **Audio interactivo** con Web Audio API
- **Notificaciones push** avanzadas

### Requisitos Técnicos
- Manifest PWA completo
- Service Worker avanzado
- Web Components con Shadow DOM
- WebXR para experiencias AR
- Web Audio API para audio
- Push notifications
- Funcionalidad offline completa

## Autoevaluación

### Cuestionario
1. ¿Qué es una PWA y cuáles son sus características?
2. ¿Cómo funciona el Shadow DOM en Web Components?
3. ¿Qué APIs se usan para realidad aumentada web?
4. ¿Cómo se implementan las notificaciones push?
5. ¿Qué ventajas tienen las PWA sobre apps nativas?

### Conceptos Clave
- **PWA**: Aplicaciones web progresivas
- **Web Components**: Componentes web reutilizables
- **WebXR**: Realidad aumentada y virtual web
- **Service Worker**: Cache y funcionalidad offline
- **APIs Web**: Tecnologías web modernas

## Siguiente Nivel

En Senior Level 4 aprenderemos sobre:
- **Arquitectura de aplicaciones web**
- **Testing y debugging avanzado**
- **Deployment y CI/CD**
- **Seguridad web avanzada**
- **Optimización para producción**

## Recursos Adicionales

### Documentación
- [PWA Documentation](https://web.dev/progressive-web-apps/)
- [Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components)
- [WebXR Device API](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API)

### Herramientas
- [Lighthouse PWA Audit](https://developers.google.com/web/tools/lighthouse)
- [PWA Builder](https://www.pwabuilder.com/)
- [Web Components DevTools](https://github.com/GoogleChromeLabs/web-components-devtools)

## Checklist de Competencias

- [ ] Crear PWA completa
- [ ] Implementar Service Worker avanzado
- [ ] Desarrollar Web Components
- [ ] Implementar WebXR para AR
- [ ] Usar Web Audio API
- [ ] Configurar notificaciones push
- [ ] Crear funcionalidad offline
- [ ] Implementar cache strategies
- [ ] Desarrollar componentes reutilizables
- [ ] Integrar tecnologías emergentes

---

**Tiempo estimado:** 30-35 horas  
**Nivel:** Senior  
**Prerrequisitos:** Senior Level 2 completado
