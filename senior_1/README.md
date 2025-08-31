# 🏆 Senior Level 1: Patrones de Diseño Web y Componentes

## 🧭 Navegación del Curso

**← Anterior**: [Mid Level 3: Integración CSS/JS](../midLevel_3/README.md)  
**Siguiente →**: [Senior Level 2: Performance](../senior_2/README.md)

---

## Descripción del Módulo

En este módulo aprenderás patrones de diseño web avanzados, arquitectura de componentes reutilizables, y técnicas de optimización para crear aplicaciones web escalables y mantenibles. Dominarás el diseño de sistemas de componentes, patrones de arquitectura web, y mejores prácticas para aplicaciones empresariales.

## Objetivos de Aprendizaje

- Diseñar sistemas de componentes reutilizables
- Implementar patrones de arquitectura web avanzados
- Crear aplicaciones web escalables y mantenibles
- Optimizar performance y experiencia del usuario
- Implementar testing y debugging avanzado

## Contenido Teórico

### 1. Patrones de Diseño Web

#### Patrón de Componentes
```html
<!-- Componente base reutilizable -->
<template id="base-component">
  <div class="component" data-component-type="base">
    <header class="component-header">
      <h3 class="component-title"></h3>
      <div class="component-controls">
        <button class="btn-close" aria-label="Cerrar componente">×</button>
      </div>
    </header>
    <div class="component-body">
      <slot name="content"></slot>
    </div>
    <footer class="component-footer">
      <slot name="actions"></slot>
    </footer>
  </div>
</template>

<!-- Implementación del componente -->
<div class="component-container">
  <div class="card-component" data-component="card">
    <header class="component-header">
      <h3 class="component-title">Tarjeta de Usuario</h3>
      <div class="component-controls">
        <button class="btn-close" aria-label="Cerrar tarjeta">×</button>
      </div>
    </header>
    <div class="component-body">
      <div class="user-info">
        <img src="avatar.jpg" alt="Avatar del usuario" class="user-avatar">
        <div class="user-details">
          <h4 class="user-name">Juan Pérez</h4>
          <p class="user-role">Desarrollador Senior</p>
        </div>
      </div>
    </div>
    <footer class="component-footer">
      <button class="btn btn-primary">Ver Perfil</button>
      <button class="btn btn-secondary">Editar</button>
    </footer>
  </div>
</div>
```

#### Patrón de Layout
```html
<!-- Sistema de grid responsivo -->
<div class="layout-system">
  <div class="grid-container" data-grid="12">
    <header class="grid-item" data-span="12" data-breakpoint="all">
      <nav class="main-navigation">
        <ul class="nav-list">
          <li class="nav-item"><a href="#home">Inicio</a></li>
          <li class="nav-item"><a href="#about">Acerca de</a></li>
          <li class="nav-item"><a href="#contact">Contacto</a></li>
        </ul>
      </nav>
    </header>
    
    <aside class="grid-item" data-span="3" data-breakpoint="desktop">
      <div class="sidebar-content">
        <h3>Menú Lateral</h3>
        <ul class="sidebar-menu">
          <li><a href="#dashboard">Dashboard</a></li>
          <li><a href="#settings">Configuración</a></li>
          <li><a href="#help">Ayuda</a></li>
        </ul>
      </div>
    </aside>
    
    <main class="grid-item" data-span="9" data-breakpoint="desktop">
      <div class="main-content">
        <h1>Contenido Principal</h1>
        <p>Este es el contenido principal de la aplicación.</p>
      </div>
    </main>
    
    <footer class="grid-item" data-span="12" data-breakpoint="all">
      <div class="footer-content">
        <p>&copy; 2024 Mi Aplicación. Todos los derechos reservados.</p>
      </div>
    </footer>
  </div>
</div>
```

### 2. Arquitectura de Componentes

#### Sistema de Componentes
```html
<!-- Definición de componentes -->
<script>
class ComponentSystem {
  constructor() {
    this.components = new Map();
    this.templates = new Map();
    this.registry = new Map();
  }
  
  // Registrar componente
  register(name, config) {
    this.registry.set(name, {
      template: config.template,
      styles: config.styles,
      behaviors: config.behaviors,
      lifecycle: config.lifecycle
    });
  }
  
  // Crear instancia de componente
  create(name, data = {}) {
    const component = this.registry.get(name);
    if (!component) {
      throw new Error(`Componente ${name} no encontrado`);
    }
    
    const instance = {
      id: this.generateId(),
      name: name,
      data: data,
      element: null,
      state: {}
    };
    
    this.components.set(instance.id, instance);
    return this.render(instance);
  }
  
  // Renderizar componente
  render(instance) {
    const component = this.registry.get(instance.name);
    const template = this.processTemplate(component.template, instance.data);
    
    instance.element = this.createElement(template);
    this.attachBehaviors(instance, component.behaviors);
    this.triggerLifecycle(instance, 'mounted');
    
    return instance;
  }
  
  // Procesar template
  processTemplate(template, data) {
    return template.replace(/\{\{(\w+)\}\}/g, (match, key) => {
      return data[key] || '';
    });
  }
  
  // Crear elemento DOM
  createElement(template) {
    const div = document.createElement('div');
    div.innerHTML = template;
    return div.firstElementChild;
  }
  
  // Adjuntar comportamientos
  attachBehaviors(instance, behaviors) {
    if (behaviors) {
      Object.keys(behaviors).forEach(event => {
        const handler = behaviors[event];
        instance.element.addEventListener(event, (e) => {
          handler.call(instance, e, instance);
        });
      });
    }
  }
  
  // Trigger del ciclo de vida
  triggerLifecycle(instance, phase) {
    const component = this.registry.get(instance.name);
    if (component.lifecycle && component.lifecycle[phase]) {
      component.lifecycle[phase].call(instance);
    }
  }
  
  // Generar ID único
  generateId() {
    return 'comp_' + Date.now() + '_' + Math.random().toString(36).substr(2, 9);
  }
}

// Inicializar sistema
const componentSystem = new ComponentSystem();

// Registrar componentes
componentSystem.register('user-card', {
  template: `
    <div class="user-card" data-component="user-card">
      <div class="user-avatar">
        <img src="{{avatar}}" alt="{{name}}" class="avatar-image">
      </div>
      <div class="user-info">
        <h3 class="user-name">{{name}}</h3>
        <p class="user-role">{{role}}</p>
        <p class="user-email">{{email}}</p>
      </div>
      <div class="user-actions">
        <button class="btn btn-primary" data-action="view">Ver Perfil</button>
        <button class="btn btn-secondary" data-action="edit">Editar</button>
      </div>
    </div>
  `,
  behaviors: {
    click: function(e, instance) {
      const action = e.target.dataset.action;
      if (action) {
        this.handleAction(action);
      }
    }
  },
  lifecycle: {
    mounted: function() {
      console.log('Componente montado:', this.id);
    }
  }
});
</script>
```

### 3. Patrones de Navegación

#### Navegación por Estados
```html
<!-- Sistema de navegación por estados -->
<div class="state-navigation" data-current-state="home">
  <nav class="state-nav" role="navigation" aria-label="Navegación por estados">
    <ul class="state-list">
      <li class="state-item" data-state="home">
        <a href="#home" class="state-link active" aria-current="page">
          <span class="state-icon">🏠</span>
          <span class="state-label">Inicio</span>
        </a>
      </li>
      <li class="state-item" data-state="dashboard">
        <a href="#dashboard" class="state-link">
          <span class="state-icon">📊</span>
          <span class="state-label">Dashboard</span>
        </a>
      </li>
      <li class="state-item" data-state="profile">
        <a href="#profile" class="state-link">
          <span class="state-icon">👤</span>
          <span class="state-label">Perfil</span>
        </a>
      </li>
      <li class="state-item" data-state="settings">
        <a href="#settings" class="state-link">
          <span class="state-icon">⚙️</span>
          <span class="state-label">Configuración</span>
        </a>
      </li>
    </ul>
  </nav>
  
  <div class="state-content" id="state-content">
    <!-- Contenido dinámico basado en estado -->
  </div>
</div>

<script>
class StateNavigation {
  constructor() {
    this.currentState = 'home';
    this.states = new Map();
    this.init();
  }
  
  init() {
    this.bindEvents();
    this.loadState(this.currentState);
  }
  
  bindEvents() {
    document.addEventListener('click', (e) => {
      if (e.target.classList.contains('state-link')) {
        e.preventDefault();
        const state = e.target.closest('.state-item').dataset.state;
        this.navigateToState(state);
      }
    });
    
    // Navegación por teclado
    document.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowRight' || e.key === 'ArrowLeft') {
        this.navigateWithKeyboard(e.key);
      }
    });
  }
  
  navigateToState(state) {
    if (this.states.has(state)) {
      this.currentState = state;
      this.updateActiveState();
      this.loadState(state);
      this.updateURL(state);
    }
  }
  
  updateActiveState() {
    document.querySelectorAll('.state-link').forEach(link => {
      link.classList.remove('active');
      link.removeAttribute('aria-current');
    });
    
    const activeLink = document.querySelector(`[data-state="${this.currentState}"] .state-link`);
    if (activeLink) {
      activeLink.classList.add('active');
      activeLink.setAttribute('aria-current', 'page');
    }
  }
  
  loadState(state) {
    const content = document.getElementById('state-content');
    const stateData = this.states.get(state);
    
    if (stateData) {
      content.innerHTML = stateData.template;
      this.triggerStateChange(state);
    }
  }
  
  updateURL(state) {
    history.pushState({ state }, '', `#${state}`);
  }
  
  navigateWithKeyboard(direction) {
    const stateItems = Array.from(document.querySelectorAll('.state-item'));
    const currentIndex = stateItems.findIndex(item => 
      item.dataset.state === this.currentState
    );
    
    let newIndex;
    if (direction === 'ArrowRight') {
      newIndex = (currentIndex + 1) % stateItems.length;
    } else {
      newIndex = currentIndex === 0 ? stateItems.length - 1 : currentIndex - 1;
    }
    
    const newState = stateItems[newIndex].dataset.state;
    this.navigateToState(newState);
  }
  
  triggerStateChange(state) {
    const event = new CustomEvent('stateChange', {
      detail: { previousState: this.currentState, newState: state }
    });
    document.dispatchEvent(event);
  }
}

// Inicializar navegación
const stateNav = new StateNavigation();
</script>
```

## Ejercicios Prácticos

### Ejercicio 1: Sistema de Componentes
Crea un sistema de componentes reutilizables para una aplicación web.

**Requisitos:**
- Registro de componentes
- Sistema de templates
- Ciclo de vida de componentes
- Comunicación entre componentes

### Ejercicio 2: Patrón de Layout Responsivo
Implementa un sistema de layout que se adapte a diferentes dispositivos.

**Requisitos:**
- Grid system flexible
- Breakpoints configurables
- Componentes adaptativos
- Navegación responsiva

### Ejercicio 3: Sistema de Estados
Crea un sistema de gestión de estados para la aplicación.

**Requisitos:**
- Estados centralizados
- Transiciones de estado
- Persistencia de estado
- Historial de navegación

### Ejercicio 4: Patrón de Navegación
Desarrolla un sistema de navegación avanzado.

**Requisitos:**
- Navegación por teclado
- Breadcrumbs dinámicos
- Menús contextuales
- Indicadores de estado

### Ejercicio 5: Sistema de Temas
Implementa un sistema de temas dinámico.

**Requisitos:**
- Múltiples temas
- Variables CSS personalizables
- Transiciones suaves
- Persistencia de preferencias

### Ejercicio 6: Patrón de Formularios
Crea un sistema de formularios reutilizable.

**Requisitos:**
- Validación centralizada
- Campos personalizables
- Manejo de errores
- Auto-guardado

### Ejercicio 7: Sistema de Notificaciones
Desarrolla un sistema de notificaciones escalable.

**Requisitos:**
- Diferentes tipos de notificación
- Cola de notificaciones
- Posicionamiento inteligente
- Anuncios accesibles

### Ejercicio 8: Patrón de Modales
Implementa un sistema de modales reutilizable.

**Requisitos:**
- Gestión de focus
- Navegación por teclado
- Overlays configurables
- Animaciones personalizables

### Ejercicio 9: Sistema de Filtros
Crea un sistema de filtros avanzado.

**Requisitos:**
- Filtros múltiples
- Búsqueda en tiempo real
- Historial de filtros
- Exportación de resultados

### Ejercicio 10: Dashboard Modular
Implementa un dashboard completamente modular.

**Requisitos:**
- Widgets configurables
- Drag & drop
- Persistencia de layout
- Responsive design

## Proyecto Integrador: Sistema de Gestión Empresarial

### Descripción
Crea un sistema de gestión empresarial completo que implemente todos los patrones aprendidos.

### Características
- **Dashboard principal** con widgets configurables
- **Sistema de usuarios** con roles y permisos
- **Gestión de productos** con catálogo dinámico
- **Sistema de reportes** con gráficos interactivos
- **Configuración avanzada** con temas y personalización

### Requisitos Técnicos
- Arquitectura de componentes modular
- Sistema de estados centralizado
- Navegación por estados
- Layout system responsivo
- Sistema de temas dinámico
- Componentes reutilizables
- Testing automatizado
- Documentación completa

## Autoevaluación

### Cuestionario
1. ¿Qué es un patrón de diseño web?
2. ¿Cómo se implementa un sistema de componentes?
3. ¿Qué ventajas tiene la navegación por estados?
4. ¿Cómo se optimiza el performance de componentes?
5. ¿Qué patrones se usan para escalabilidad?

### Conceptos Clave
- **Patrones de diseño**: Soluciones reutilizables para problemas comunes
- **Arquitectura de componentes**: Sistema modular y mantenible
- **Navegación por estados**: Gestión centralizada de la interfaz
- **Optimización**: Performance y experiencia del usuario
- **Escalabilidad**: Crecimiento sostenible de la aplicación

## Siguiente Nivel

En Senior Level 2 aprenderemos sobre:
- **Performance y optimización**
- **Testing y debugging avanzado**
- **Integración con frameworks**
- **Arquitectura de aplicaciones**
- **Deployment y CI/CD**

## Recursos Adicionales

### Documentación
- [Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components)
- [Design Patterns](https://refactoring.guru/design-patterns)
- [Web Architecture](https://developer.mozilla.org/en-US/docs/Web/Architecture)

### Herramientas
- [Storybook](https://storybook.js.org/)
- [Web Components DevTools](https://github.com/GoogleChromeLabs/web-components-devtools)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse)

## Checklist de Competencias

- [ ] Diseñar sistemas de componentes reutilizables
- [ ] Implementar patrones de arquitectura web
- [ ] Crear sistemas de navegación avanzados
- [ ] Optimizar performance de componentes
- [ ] Implementar testing automatizado
- [ ] Crear documentación técnica
- [ ] Gestionar estados de aplicación
- [ ] Implementar sistemas de temas
- [ ] Crear layouts responsivos
- [ ] Optimizar accesibilidad

---

**Tiempo estimado:** 30-35 horas  
**Nivel:** Senior  
**Prerrequisitos:** Mid Level 3 completado
