# 🚀 Mid Level 3: Integración con CSS y JavaScript

## 🧭 Navegación del Curso

**← Anterior**: [Mid Level 2: Accesibilidad y SEO](../midLevel_2/README.md)  
**Siguiente →**: [Senior Level 1: Patrones de Diseño](../senior_1/README.md)

---

## Descripción del Módulo

En este módulo aprenderás a integrar HTML con CSS y JavaScript de manera avanzada. Dominarás la manipulación del DOM, eventos dinámicos, validación de formularios avanzada, y técnicas de accesibilidad dinámica para crear experiencias web interactivas y responsivas.

## Objetivos de Aprendizaje

Al finalizar este módulo serás capaz de:

- Integrar HTML con CSS y JavaScript de manera eficiente
- Manipular el DOM dinámicamente
- Implementar validación de formularios avanzada
- Crear interfaces interactivas accesibles
- Gestionar eventos y estados de la aplicación
- Implementar técnicas de accesibilidad dinámica

## Contenido Teórico

### 1. Integración HTML-CSS-JavaScript

#### Estructura de Integración
```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Integración HTML-CSS-JS</title>
  
  <!-- CSS externo -->
  <link rel="stylesheet" href="styles.css">
  
  <!-- CSS interno para estilos críticos -->
  <style>
    .loading { opacity: 0.5; pointer-events: none; }
    .error { border-color: #ff0000; }
    .success { border-color: #00ff00; }
  </style>
</head>
<body>
  <!-- HTML semántico con atributos data-* -->
  <main id="app" data-version="1.0" data-theme="light">
    <header class="app-header">
      <h1>Mi Aplicación</h1>
      <nav class="main-nav" role="navigation">
        <ul>
          <li><a href="#home" class="nav-link active" data-page="home">Inicio</a></li>
          <li><a href="#about" class="nav-link" data-page="about">Acerca de</a></li>
          <li><a href="#contact" class="nav-link" data-page="contact">Contacto</a></li>
        </ul>
      </nav>
    </header>
    
    <div id="content" class="content-area">
      <!-- Contenido dinámico -->
    </div>
  </main>
  
  <!-- JavaScript externo -->
  <script src="app.js"></script>
  
  <!-- JavaScript interno para funcionalidad crítica -->
  <script>
    // Inicialización inmediata
    document.addEventListener('DOMContentLoaded', function() {
      console.log('DOM cargado');
      initializeApp();
    });
  </script>
</body>
</html>
```

#### Atributos Data-* para Integración
```html
<!-- Elementos con atributos data para JavaScript -->
<div class="product-card" 
     data-id="123" 
     data-category="electronics" 
     data-price="299.99"
     data-available="true">
  <h3>Producto</h3>
  <button class="add-to-cart" 
          data-action="add" 
          data-product-id="123">
    Añadir al carrito
  </button>
</div>

<!-- Formulario con validación dinámica -->
<form id="user-form" data-validate="true" data-submit-url="/api/users">
  <div class="form-group">
    <label for="username">Usuario:</label>
    <input type="text" 
           id="username" 
           name="username"
           data-validate="required,minLength:3,maxLength:20"
           data-error-message="El usuario debe tener entre 3 y 20 caracteres">
    <div class="error-message" data-field="username"></div>
  </div>
</form>
```

### 2. Manipulación del DOM

#### Selección y Manipulación de Elementos
```html
<!-- HTML base para manipulación -->
<div id="container" class="content-wrapper">
  <ul id="item-list" class="item-list">
    <li class="list-item" data-id="1">Elemento 1</li>
    <li class="list-item" data-id="2">Elemento 2</li>
    <li class="list-item" data-id="3">Elemento 3</li>
  </ul>
  
  <div id="controls" class="controls">
    <button id="add-btn" class="btn btn-primary">Añadir</button>
    <button id="remove-btn" class="btn btn-danger">Eliminar</button>
    <button id="clear-btn" class="btn btn-secondary">Limpiar</button>
  </div>
  
  <div id="status" class="status-bar" aria-live="polite"></div>
</div>

<!-- JavaScript para manipulación -->
<script>
// Selección de elementos
const container = document.getElementById('container');
const itemList = document.querySelector('#item-list');
const listItems = document.querySelectorAll('.list-item');
const addBtn = document.getElementById('add-btn');
const removeBtn = document.getElementById('remove-btn');
const clearBtn = document.getElementById('clear-btn');
const statusBar = document.getElementById('status');

// Función para añadir elementos
function addItem() {
  const newId = listItems.length + 1;
  const newItem = document.createElement('li');
  newItem.className = 'list-item';
  newItem.setAttribute('data-id', newId);
  newItem.textContent = `Elemento ${newId}`;
  
  // Añadir funcionalidad de clic
  newItem.addEventListener('click', function() {
    this.classList.toggle('selected');
    updateStatus(`Elemento ${newId} seleccionado`);
  });
  
  itemList.appendChild(newItem);
  updateStatus(`Elemento ${newId} añadido`);
}

// Función para eliminar elementos seleccionados
function removeSelectedItems() {
  const selectedItems = document.querySelectorAll('.list-item.selected');
  selectedItems.forEach(item => {
    item.remove();
  });
  updateStatus(`${selectedItems.length} elementos eliminados`);
}

// Función para limpiar lista
function clearList() {
  itemList.innerHTML = '';
  updateStatus('Lista limpiada');
}

// Función para actualizar barra de estado
function updateStatus(message) {
  statusBar.textContent = message;
  statusBar.classList.add('active');
  
  setTimeout(() => {
    statusBar.classList.remove('active');
  }, 3000);
}

// Event listeners
addBtn.addEventListener('click', addItem);
removeBtn.addEventListener('click', removeSelectedItems);
clearBtn.addEventListener('click', clearList);

// Inicialización
document.addEventListener('DOMContentLoaded', function() {
  updateStatus('Aplicación lista');
});
</script>
```

#### Creación Dinámica de Contenido
```html
<!-- Template para contenido dinámico -->
<template id="product-template">
  <div class="product-card">
    <img class="product-image" src="" alt="">
    <div class="product-info">
      <h3 class="product-title"></h3>
      <p class="product-description"></p>
      <div class="product-price"></div>
      <button class="product-button">Ver detalles</button>
    </div>
  </div>
</template>

<!-- Contenedor para productos -->
<div id="products-container" class="products-grid"></div>

<script>
// Función para crear productos dinámicamente
function createProduct(productData) {
  const template = document.getElementById('product-template');
  const clone = template.content.cloneNode(true);
  
  // Llenar datos del producto
  const image = clone.querySelector('.product-image');
  image.src = productData.image;
  image.alt = productData.name;
  
  clone.querySelector('.product-title').textContent = productData.name;
  clone.querySelector('.product-description').textContent = productData.description;
  clone.querySelector('.product-price').textContent = `€${productData.price}`;
  
  // Añadir evento al botón
  const button = clone.querySelector('.product-button');
  button.addEventListener('click', () => showProductDetails(productData));
  
  return clone;
}

// Función para mostrar productos
function displayProducts(products) {
  const container = document.getElementById('products-container');
  container.innerHTML = '';
  
  products.forEach(product => {
    const productElement = createProduct(product);
    container.appendChild(productElement);
  });
}

// Datos de ejemplo
const sampleProducts = [
  {
    id: 1,
    name: "Laptop Gaming",
    description: "Potente laptop para gaming",
    price: 1299.99,
    image: "laptop.jpg"
  },
  {
    id: 2,
    name: "Smartphone Pro",
    description: "Último modelo de smartphone",
    price: 899.99,
    image: "smartphone.jpg"
  }
];

// Mostrar productos al cargar
document.addEventListener('DOMContentLoaded', () => {
  displayProducts(sampleProducts);
});
</script>
```

### 3. Eventos y Interactividad

#### Sistema de Eventos Avanzado
```html
<!-- Sistema de eventos personalizado -->
<div id="event-demo" class="event-demo">
  <div class="event-area" 
       data-event-type="click" 
       data-event-data='{"action": "demo", "value": "click"}'>
    Área de eventos
  </div>
  
  <div class="event-log" id="event-log"></div>
  
  <div class="event-controls">
    <button id="start-events">Iniciar Eventos</button>
    <button id="stop-events">Detener Eventos</button>
    <button id="clear-log">Limpiar Log</button>
  </div>
</div>

<script>
class EventManager {
  constructor() {
    this.events = new Map();
    this.isActive = false;
    this.eventLog = document.getElementById('event-log');
  }
  
  // Registrar evento personalizado
  registerEvent(element, eventType, handler, options = {}) {
    const eventId = `${element.id}-${eventType}`;
    
    if (!this.events.has(eventId)) {
      this.events.set(eventId, []);
    }
    
    this.events.get(eventId).push(handler);
    element.addEventListener(eventType, handler, options);
    
    this.logEvent('Evento registrado', { element: element.id, type: eventType });
  }
  
  // Remover evento
  removeEvent(element, eventType, handler) {
    const eventId = `${element.id}-${eventType}`;
    
    if (this.events.has(eventId)) {
      const handlers = this.events.get(eventId);
      const index = handlers.indexOf(handler);
      
      if (index > -1) {
        handlers.splice(index, 1);
        element.removeEventListener(eventType, handler);
        this.logEvent('Evento removido', { element: element.id, type: eventType });
      }
    }
  }
  
  // Log de eventos
  logEvent(message, data = {}) {
    const timestamp = new Date().toLocaleTimeString();
    const logEntry = document.createElement('div');
    logEntry.className = 'log-entry';
    logEntry.innerHTML = `
      <span class="timestamp">${timestamp}</span>
      <span class="message">${message}</span>
      <span class="data">${JSON.stringify(data)}</span>
    `;
    
    this.eventLog.appendChild(logEntry);
    this.eventLog.scrollTop = this.eventLog.scrollHeight;
  }
  
  // Iniciar sistema de eventos
  start() {
    this.isActive = true;
    this.logEvent('Sistema de eventos iniciado');
    
    // Ejemplo de eventos personalizados
    const eventArea = document.querySelector('.event-area');
    
    this.registerEvent(eventArea, 'click', (e) => {
      const eventData = JSON.parse(e.target.dataset.eventData);
      this.logEvent('Evento de clic detectado', eventData);
      
      // Crear evento personalizado
      const customEvent = new CustomEvent('productClick', {
        detail: eventData,
        bubbles: true
      });
      
      e.target.dispatchEvent(customEvent);
    });
    
    this.registerEvent(eventArea, 'mouseenter', (e) => {
      this.logEvent('Mouse entró en el área', { element: e.target.id });
    });
    
    this.registerEvent(eventArea, 'mouseleave', (e) => {
      this.logEvent('Mouse salió del área', { element: e.target.id });
    });
  }
  
  // Detener sistema de eventos
  stop() {
    this.isActive = false;
    this.logEvent('Sistema de eventos detenido');
    
    // Limpiar todos los eventos
    this.events.forEach((handlers, eventId) => {
      const [elementId, eventType] = eventId.split('-');
      const element = document.getElementById(elementId);
      
      handlers.forEach(handler => {
        element.removeEventListener(eventType, handler);
      });
    });
    
    this.events.clear();
  }
}

// Inicialización
const eventManager = new EventManager();

document.getElementById('start-events').addEventListener('click', () => {
  eventManager.start();
});

document.getElementById('stop-events').addEventListener('click', () => {
  eventManager.stop();
});

document.getElementById('clear-log').addEventListener('click', () => {
  document.getElementById('event-log').innerHTML = '';
});
</script>
```

### 4. Validación de Formularios Avanzada

#### Sistema de Validación Completo
```html
<!-- Formulario con validación avanzada -->
<form id="advanced-form" class="advanced-form" novalidate>
  <div class="form-section">
    <h3>Información Personal</h3>
    
    <div class="form-group">
      <label for="fullname">Nombre completo:</label>
      <input type="text" 
             id="fullname" 
             name="fullname"
             data-validate="required,minLength:2,maxLength:50,pattern:^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$"
             data-error-messages='{"required": "El nombre es obligatorio", "minLength": "Mínimo 2 caracteres", "maxLength": "Máximo 50 caracteres", "pattern": "Solo letras y espacios"}'>
      <div class="error-message" data-field="fullname"></div>
    </div>
    
    <div class="form-group">
      <label for="email">Email:</label>
      <input type="email" 
             id="email" 
             name="email"
             data-validate="required,email,uniqueEmail"
             data-error-messages='{"required": "El email es obligatorio", "email": "Formato de email inválido", "uniqueEmail": "Este email ya está registrado"}'>
      <div class="error-message" data-field="email"></div>
    </div>
    
    <div class="form-group">
      <label for="phone">Teléfono:</label>
      <input type="tel" 
             id="phone" 
             name="phone"
             data-validate="required,pattern:^[0-9]{9}$"
             data-error-messages='{"required": "El teléfono es obligatorio", "pattern": "Debe tener 9 dígitos"}'>
      <div class="error-message" data-field="phone"></div>
    </div>
  </div>
  
  <div class="form-section">
    <h3>Preferencias</h3>
    
    <div class="form-group">
      <label for="newsletter">Suscribirse al newsletter:</label>
      <input type="checkbox" 
             id="newsletter" 
             name="newsletter"
             data-validate="conditionalRequired:email">
      <div class="error-message" data-field="newsletter"></div>
    </div>
    
    <div class="form-group">
      <label for="interests">Intereses:</label>
      <select id="interests" 
              name="interests"
              data-validate="required,minSelection:1,maxSelection:3"
              data-error-messages='{"required": "Selecciona al menos un interés", "minSelection": "Mínimo 1 interés", "maxSelection": "Máximo 3 intereses"}'
              multiple>
        <option value="tech">Tecnología</option>
        <option value="sports">Deportes</option>
        <option value="music">Música</option>
        <option value="travel">Viajes</option>
        <option value="cooking">Cocina</option>
      </select>
      <div class="error-message" data-field="interests"></div>
    </div>
  </div>
  
  <div class="form-actions">
    <button type="submit" class="btn btn-primary">Enviar</button>
    <button type="reset" class="btn btn-secondary">Limpiar</button>
  </div>
</form>

<script>
class FormValidator {
  constructor(formId) {
    this.form = document.getElementById(formId);
    this.fields = this.form.querySelectorAll('[data-validate]');
    this.errors = new Map();
    this.isValid = true;
    
    this.init();
  }
  
  init() {
    // Event listeners para validación en tiempo real
    this.fields.forEach(field => {
      field.addEventListener('blur', () => this.validateField(field));
      field.addEventListener('input', () => this.clearFieldError(field));
    });
    
    // Validación al enviar
    this.form.addEventListener('submit', (e) => this.handleSubmit(e));
  }
  
  // Validar campo individual
  validateField(field) {
    const rules = field.dataset.validate.split(',');
    const fieldName = field.name;
    let fieldValid = true;
    
    this.errors.set(fieldName, []);
    
    rules.forEach(rule => {
      const [ruleName, ruleValue] = rule.split(':');
      
      if (!this.runValidation(ruleName, ruleValue, field)) {
        fieldValid = false;
        this.addFieldError(fieldName, ruleName);
      }
    });
    
    if (fieldValid) {
      this.clearFieldError(field);
    }
    
    return fieldValid;
  }
  
  // Ejecutar regla de validación
  runValidation(rule, value, field) {
    const fieldValue = field.value.trim();
    
    switch (rule) {
      case 'required':
        return fieldValue !== '';
        
      case 'email':
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        return emailRegex.test(fieldValue);
        
      case 'minLength':
        return fieldValue.length >= parseInt(value);
        
      case 'maxLength':
        return fieldValue.length <= parseInt(value);
        
      case 'pattern':
        const patternRegex = new RegExp(value);
        return patternRegex.test(fieldValue);
        
      case 'uniqueEmail':
        // Simulación de verificación de email único
        return !['admin@test.com', 'test@test.com'].includes(fieldValue);
        
      case 'conditionalRequired':
        const dependentField = document.getElementById(value);
        if (dependentField && dependentField.checked) {
          return fieldValue !== '';
        }
        return true;
        
      case 'minSelection':
        if (field.multiple) {
          const selectedOptions = Array.from(field.selectedOptions);
          return selectedOptions.length >= parseInt(value);
        }
        return true;
        
      case 'maxSelection':
        if (field.multiple) {
          const selectedOptions = Array.from(field.selectedOptions);
          return selectedOptions.length <= parseInt(value);
        }
        return true;
        
      default:
        return true;
    }
  }
  
  // Añadir error al campo
  addFieldError(fieldName, ruleName) {
    const field = this.form.querySelector(`[name="${fieldName}"]`);
    const errorContainer = this.form.querySelector(`[data-field="${fieldName}"]`);
    const errorMessages = JSON.parse(field.dataset.errorMessages);
    
    const errorMessage = errorMessages[ruleName] || `Error en ${fieldName}`;
    
    if (errorContainer) {
      errorContainer.textContent = errorMessage;
      errorContainer.style.display = 'block';
    }
    
    field.classList.add('error');
    this.errors.get(fieldName).push(ruleName);
  }
  
  // Limpiar error del campo
  clearFieldError(field) {
    const fieldName = field.name;
    const errorContainer = this.form.querySelector(`[data-field="${fieldName}"]`);
    
    if (errorContainer) {
      errorContainer.style.display = 'none';
    }
    
    field.classList.remove('error');
    this.errors.delete(fieldName);
  }
  
  // Validar todo el formulario
  validateForm() {
    this.isValid = true;
    
    this.fields.forEach(field => {
      if (!this.validateField(field)) {
        this.isValid = false;
      }
    });
    
    return this.isValid;
  }
  
  // Manejar envío del formulario
  handleSubmit(e) {
    e.preventDefault();
    
    if (this.validateForm()) {
      this.showSuccess('Formulario válido, enviando...');
      // Aquí iría la lógica de envío
      console.log('Formulario válido:', this.getFormData());
    } else {
      this.showError('Por favor, corrige los errores del formulario');
    }
  }
  
  // Obtener datos del formulario
  getFormData() {
    const formData = new FormData(this.form);
    const data = {};
    
    for (let [key, value] of formData.entries()) {
      if (this.form.querySelector(`[name="${key}"]`).type === 'checkbox') {
        data[key] = this.form.querySelector(`[name="${key}"]`).checked;
      } else {
        data[key] = value;
      }
    }
    
    return data;
  }
  
  // Mostrar mensaje de éxito
  showSuccess(message) {
    this.showMessage(message, 'success');
  }
  
  // Mostrar mensaje de error
  showError(message) {
    this.showMessage(message, 'error');
  }
  
  // Mostrar mensaje
  showMessage(message, type) {
    const messageDiv = document.createElement('div');
    messageDiv.className = `message message-${type}`;
    messageDiv.textContent = message;
    
    this.form.insertBefore(messageDiv, this.form.querySelector('.form-actions'));
    
    setTimeout(() => {
      messageDiv.remove();
    }, 5000);
  }
}

// Inicializar validador
document.addEventListener('DOMContentLoaded', () => {
  new FormValidator('advanced-form');
});
</script>
```

### 5. Accesibilidad Dinámica

#### Sistema de Accesibilidad Reactiva
```html
<!-- Sistema de accesibilidad dinámica -->
<div id="accessibility-demo" class="accessibility-demo">
  <div class="accessibility-controls">
    <button id="toggle-theme" aria-pressed="false">
      Cambiar tema
    </button>
    <button id="toggle-font-size" aria-pressed="false">
      Aumentar texto
    </button>
    <button id="toggle-contrast" aria-pressed="false">
      Alto contraste
    </button>
    <button id="toggle-focus" aria-pressed="false">
      Mostrar foco
    </button>
  </div>
  
  <main class="main-content" role="main">
    <h1>Demostración de Accesibilidad Dinámica</h1>
    
    <section class="content-section">
      <h2>Contenido Principal</h2>
      <p>Este es un ejemplo de cómo se puede implementar accesibilidad dinámica en HTML.</p>
      
      <div class="interactive-element" 
           tabindex="0" 
           role="button"
           aria-label="Elemento interactivo"
           aria-describedby="element-description">
        Haz clic o presiona Enter
      </div>
      
      <div id="element-description" class="element-description">
        Este elemento responde tanto a clics como a la tecla Enter para mejorar la accesibilidad.
      </div>
    </section>
  </main>
  
  <div id="accessibility-status" 
       class="accessibility-status" 
       role="status" 
       aria-live="polite">
    Estado de accesibilidad: Normal
  </div>
</div>

<script>
class AccessibilityManager {
  constructor() {
    this.currentTheme = 'light';
    this.currentFontSize = 'normal';
    this.currentContrast = 'normal';
    this.showFocus = false;
    
    this.init();
  }
  
  init() {
    // Controles de accesibilidad
    this.bindControls();
    
    // Event listeners para teclado
    this.bindKeyboardEvents();
    
    // Aplicar preferencias guardadas
    this.loadPreferences();
    
    // Actualizar estado inicial
    this.updateStatus();
  }
  
  // Vincular controles
  bindControls() {
    document.getElementById('toggle-theme').addEventListener('click', () => {
      this.toggleTheme();
    });
    
    document.getElementById('toggle-font-size').addEventListener('click', () => {
      this.toggleFontSize();
    });
    
    document.getElementById('toggle-contrast').addEventListener('click', () => {
      this.toggleContrast();
    });
    
    document.getElementById('toggle-focus').addEventListener('click', () => {
      this.toggleFocus();
    });
  }
  
  // Cambiar tema
  toggleTheme() {
    this.currentTheme = this.currentTheme === 'light' ? 'dark' : 'light';
    document.body.setAttribute('data-theme', this.currentTheme);
    
    const button = document.getElementById('toggle-theme');
    button.setAttribute('aria-pressed', this.currentTheme === 'dark');
    
    this.savePreferences();
    this.updateStatus();
  }
  
  // Cambiar tamaño de fuente
  toggleFontSize() {
    const sizes = ['normal', 'large', 'extra-large'];
    const currentIndex = sizes.indexOf(this.currentFontSize);
    const nextIndex = (currentIndex + 1) % sizes.length;
    
    this.currentFontSize = sizes[nextIndex];
    document.body.setAttribute('data-font-size', this.currentFontSize);
    
    const button = document.getElementById('toggle-font-size');
    button.setAttribute('aria-pressed', this.currentFontSize !== 'normal');
    
    this.savePreferences();
    this.updateStatus();
  }
  
  // Cambiar contraste
  toggleContrast() {
    this.currentContrast = this.currentContrast === 'normal' ? 'high' : 'normal';
    document.body.setAttribute('data-contrast', this.currentContrast);
    
    const button = document.getElementById('toggle-contrast');
    button.setAttribute('aria-pressed', this.currentContrast === 'high');
    
    this.savePreferences();
    this.updateStatus();
  }
  
  // Mostrar/ocultar foco
  toggleFocus() {
    this.showFocus = !this.showFocus;
    document.body.setAttribute('data-show-focus', this.showFocus);
    
    const button = document.getElementById('toggle-focus');
    button.setAttribute('aria-pressed', this.showFocus);
    
    this.savePreferences();
    this.updateStatus();
  }
  
  // Vincular eventos de teclado
  bindKeyboardEvents() {
    // Navegación por teclado
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Tab') {
        this.handleTabNavigation(e);
      }
      
      if (e.key === 'Enter' || e.key === ' ') {
        this.handleEnterSpace(e);
      }
    });
    
    // Indicadores de foco
    document.addEventListener('focusin', (e) => {
      if (this.showFocus) {
        e.target.classList.add('focus-visible');
      }
    });
    
    document.addEventListener('focusout', (e) => {
      e.target.classList.remove('focus-visible');
    });
  }
  
  // Manejar navegación por Tab
  handleTabNavigation(e) {
    const focusableElements = document.querySelectorAll(
      'a[href], button, input, textarea, select, [tabindex]:not([tabindex="-1"])'
    );
    
    const firstElement = focusableElements[0];
    const lastElement = focusableElements[focusableElements.length - 1];
    
    if (e.shiftKey && document.activeElement === firstElement) {
      e.preventDefault();
      lastElement.focus();
    } else if (!e.shiftKey && document.activeElement === lastElement) {
      e.preventDefault();
      firstElement.focus();
    }
  }
  
  // Manejar Enter y Espacio
  handleEnterSpace(e) {
    const target = e.target;
    
    if (target.getAttribute('role') === 'button' || 
        target.classList.contains('interactive-element')) {
      e.preventDefault();
      
      if (e.key === 'Enter' || e.key === ' ') {
        this.activateElement(target);
      }
    }
  }
  
  // Activar elemento
  activateElement(element) {
    element.classList.add('active');
    
    // Simular acción
    setTimeout(() => {
      element.classList.remove('active');
    }, 200);
    
    this.announceMessage(`Elemento activado: ${element.textContent}`);
  }
  
  // Anunciar mensaje
  announceMessage(message) {
    const announcement = document.createElement('div');
    announcement.className = 'announcement';
    announcement.setAttribute('aria-live', 'polite');
    announcement.textContent = message;
    
    document.body.appendChild(announcement);
    
    setTimeout(() => {
      announcement.remove();
    }, 3000);
  }
  
  // Actualizar estado
  updateStatus() {
    const status = document.getElementById('accessibility-status');
    const statusText = `Tema: ${this.currentTheme}, Texto: ${this.currentFontSize}, Contraste: ${this.currentContrast}, Foco: ${this.showFocus ? 'Visible' : 'Normal'}`;
    
    status.textContent = statusText;
  }
  
  // Guardar preferencias
  savePreferences() {
    const preferences = {
      theme: this.currentTheme,
      fontSize: this.currentFontSize,
      contrast: this.currentContrast,
      showFocus: this.showFocus
    };
    
    localStorage.setItem('accessibility-preferences', JSON.stringify(preferences));
  }
  
  // Cargar preferencias
  loadPreferences() {
    const saved = localStorage.getItem('accessibility-preferences');
    
    if (saved) {
      const preferences = JSON.parse(saved);
      
      this.currentTheme = preferences.theme || 'light';
      this.currentFontSize = preferences.fontSize || 'normal';
      this.currentContrast = preferences.contrast || 'normal';
      this.showFocus = preferences.showFocus || false;
      
      // Aplicar preferencias
      document.body.setAttribute('data-theme', this.currentTheme);
      document.body.setAttribute('data-font-size', this.currentFontSize);
      document.body.setAttribute('data-contrast', this.currentContrast);
      document.body.setAttribute('data-show-focus', this.showFocus);
      
      // Actualizar botones
      document.getElementById('toggle-theme').setAttribute('aria-pressed', this.currentTheme === 'dark');
      document.getElementById('toggle-font-size').setAttribute('aria-pressed', this.currentFontSize !== 'normal');
      document.getElementById('toggle-contrast').setAttribute('aria-pressed', this.currentContrast === 'high');
      document.getElementById('toggle-focus').setAttribute('aria-pressed', this.showFocus);
    }
  }
}

// Inicializar gestor de accesibilidad
document.addEventListener('DOMContentLoaded', () => {
  new AccessibilityManager();
});
</script>
```

## Ejercicios Prácticos

### Ejercicio 1: Sistema de Pestañas Dinámico
Crea un sistema de pestañas completamente funcional usando solo HTML, CSS y JavaScript.

**Requisitos:**
- Navegación por teclado (Tab, Enter, flechas)
- Indicadores ARIA apropiados
- Transiciones suaves
- Contenido dinámico

### Ejercicio 2: Formulario de Registro con Validación
Desarrolla un formulario de registro con validación en tiempo real y mensajes de error accesibles.

**Requisitos:**
- Validación de campos requeridos
- Validación de formato (email, teléfono)
- Mensajes de error en tiempo real
- Indicadores de progreso

### Ejercicio 3: Galería de Imágenes Interactiva
Crea una galería de imágenes con funcionalidades avanzadas de accesibilidad.

**Requisitos:**
- Navegación por teclado
- Descripciones de imágenes
- Controles de zoom
- Indicadores de estado

### Ejercicio 4: Sistema de Notificaciones
Implementa un sistema de notificaciones accesible y configurable.

**Requisitos:**
- Diferentes tipos de notificaciones
- Posicionamiento configurable
- Auto-ocultado
- Anuncios para lectores de pantalla

### Ejercicio 5: Menú Desplegable Accesible
Desarrolla un menú desplegable que cumpla con estándares de accesibilidad.

**Requisitos:**
- Navegación por teclado completa
- Indicadores ARIA apropiados
- Submenús anidados
- Cierre automático

### Ejercicio 6: Carrito de Compras Interactivo
Crea un carrito de compras con funcionalidades avanzadas de accesibilidad.

**Requisitos:**
- Añadir/eliminar productos
- Cálculo automático de totales
- Persistencia de datos
- Indicadores de estado

### Ejercicio 7: Sistema de Filtros Dinámico
Implementa un sistema de filtros para listas de productos o contenido.

**Requisitos:**
- Filtros múltiples
- Búsqueda en tiempo real
- Resultados contadores
- Navegación por teclado

### Ejercicio 8: Formulario de Contacto Avanzado
Desarrolla un formulario de contacto con validación avanzada y funcionalidades de accesibilidad.

**Requisitos:**
- Validación de campos
- Captcha accesible
- Confirmación de envío
- Historial de mensajes

### Ejercicio 9: Sistema de Temas Dinámico
Crea un sistema de temas que permita cambiar la apariencia del sitio web.

**Requisitos:**
- Múltiples temas
- Persistencia de preferencias
- Transiciones suaves
- Indicadores de estado

### Ejercicio 10: Dashboard Interactivo
Implementa un dashboard con widgets interactivos y funcionalidades de accesibilidad.

**Requisitos:**
- Widgets configurables
- Datos en tiempo real
- Controles de accesibilidad
- Responsive design

## Proyecto Integrador: Aplicación Web Completa

### Descripción
Crea una aplicación web completa que integre todas las funcionalidades aprendidas en este módulo.

### Características del Proyecto
- **Sistema de autenticación** con formularios validados
- **Dashboard principal** con widgets interactivos
- **Sistema de navegación** con menús desplegables
- **Formularios avanzados** con validación en tiempo real
- **Sistema de notificaciones** configurable
- **Gestión de temas** y preferencias de accesibilidad

### Requisitos Técnicos
- HTML5 semántico completo
- CSS responsive y accesible
- JavaScript modular y bien estructurado
- Validación de formularios avanzada
- Sistema de eventos personalizado
- Gestión de estado de la aplicación
- Accesibilidad WCAG 2.1 AA
- Persistencia de datos local

### Criterios de Evaluación
- Funcionalidad completa de todos los componentes
- Accesibilidad verificada con herramientas automáticas
- Código JavaScript limpio y bien documentado
- Manejo de errores robusto
- Performance optimizada
- Responsive design implementado

## Autoevaluación

### Cuestionario de Repaso
1. ¿Cómo se integra HTML con CSS y JavaScript de manera eficiente?
2. ¿Qué métodos se usan para manipular el DOM dinámicamente?
3. ¿Cómo se implementa un sistema de validación de formularios avanzado?
4. ¿Qué técnicas se usan para mejorar la accesibilidad dinámica?
5. ¿Cómo se gestionan los eventos personalizados en HTML?

### Conceptos Clave a Recordar
- **Integración HTML-CSS-JS**: Estructura modular y eficiente
- **Manipulación del DOM**: Creación, modificación y eliminación de elementos
- **Sistema de eventos**: Gestión de interacciones del usuario
- **Validación avanzada**: Reglas personalizables y mensajes de error
- **Accesibilidad dinámica**: Mejoras reactivas para usuarios con discapacidades

## Siguiente Nivel

En el siguiente nivel (Senior Level 1) aprenderemos sobre:
- **Patrones de diseño web y componentes**
- **Arquitectura de aplicaciones web**
- **Optimización de performance**
- **Testing y debugging avanzado**
- **Integración con frameworks modernos**

## Recursos Adicionales

### Documentación Oficial
- [MDN Web Docs - DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
- [MDN Web Docs - Events](https://developer.mozilla.org/en-US/docs/Web/Events)
- [MDN Web Docs - Form Validation](https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation)
- [W3C ARIA Practices](https://www.w3.org/WAI/ARIA/apg/)
- [HTML Living Standard](https://html.spec.whatwg.org/)

### Herramientas de Desarrollo
- [Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools)
- [Firefox Developer Tools](https://developer.mozilla.org/en-US/docs/Tools)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse)
- [axe DevTools](https://www.deque.com/axe/)
- [Web Developer Extension](https://chrispederick.com/work/web-developer/)

### Prácticas Recomendadas
- Usar event delegation para mejor performance
- Implementar debouncing en eventos frecuentes
- Validar formularios tanto en cliente como en servidor
- Testear con diferentes tecnologías asistivas
- Mantener consistencia en la interfaz de usuario

## Checklist de Competencias

- [ ] Integrar HTML con CSS y JavaScript eficientemente
- [ ] Manipular el DOM dinámicamente
- [ ] Implementar sistema de eventos personalizado
- [ ] Crear validación de formularios avanzada
- [ ] Implementar accesibilidad dinámica
- [ ] Gestionar estado de la aplicación
- [ ] Crear interfaces interactivas responsivas
- [ ] Implementar navegación por teclado completa
- [ ] Crear componentes reutilizables
- [ ] Gestionar preferencias del usuario
- [ ] Implementar persistencia de datos local
- [ ] Crear sistema de notificaciones accesible
- [ ] Implementar gestión de temas dinámica
- [ ] Crear formularios con validación en tiempo real
- [ ] Implementar sistema de eventos robusto

---

**Tiempo estimado de estudio:** 25-30 horas  
**Nivel de dificultad:** Intermedio-Avanzado  
**Prerrequisitos:** Mid Level 2 completado
