# Senior Level 4: Arquitectura de Aplicaciones Web

## 🧭 Navegación del Curso

**← Anterior**: [Senior Level 3: PWA y Tecnologías](../senior_3/README.md)  
**Siguiente →**: [Final del Curso](../README.md)

---

## Descripción del Módulo

En este módulo aprenderás a diseñar y implementar arquitecturas de aplicaciones web escalables y mantenibles. Dominarás patrones arquitectónicos avanzados, testing automatizado, deployment y CI/CD, seguridad web, y optimización para producción.

## Objetivos de Aprendizaje

- Diseñar arquitecturas web escalables
- Implementar testing automatizado completo
- Configurar pipelines de CI/CD
- Implementar seguridad web avanzada
- Optimizar aplicaciones para producción

## Contenido Teórico

### 1. Patrones Arquitectónicos

#### Arquitectura de Capas
```html
<!-- Estructura de aplicación con arquitectura de capas -->
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Aplicación Arquitectura de Capas</title>
  
  <!-- Capa de Presentación -->
  <link rel="stylesheet" href="/styles/presentation.css">
  
  <!-- Capa de Lógica de Negocio -->
  <script src="/scripts/business-logic.js" defer></script>
  
  <!-- Capa de Datos -->
  <script src="/scripts/data-layer.js" defer></script>
  
  <!-- Capa de Utilidades -->
  <script src="/scripts/utilities.js" defer></script>
</head>
<body>
  <!-- Capa de Presentación: UI Components -->
  <div id="app" class="application-container">
    <header class="app-header">
      <nav class="main-navigation" role="navigation">
        <ul class="nav-list">
          <li class="nav-item"><a href="#dashboard" class="nav-link">Dashboard</a></li>
          <li class="nav-item"><a href="#users" class="nav-link">Usuarios</a></li>
          <li class="nav-item"><a href="#settings" class="nav-link">Configuración</a></li>
        </ul>
      </nav>
    </header>
    
    <main class="app-main">
      <div id="content-area" class="content-container">
        <!-- Contenido dinámico cargado por la capa de lógica -->
      </div>
    </main>
    
    <footer class="app-footer">
      <p>&copy; 2024 Aplicación Arquitectura de Capas</p>
    </footer>
  </div>
  
  <!-- Capa de Lógica de Negocio: Inicialización -->
  <script>
    // Inicialización de la aplicación con arquitectura de capas
    class ApplicationArchitecture {
      constructor() {
        this.layers = {
          presentation: new PresentationLayer(),
          business: new BusinessLogicLayer(),
          data: new DataLayer(),
          utilities: new UtilitiesLayer()
        };
        
        this.init();
      }
      
      async init() {
        try {
          // Inicializar capas en orden
          await this.layers.utilities.init();
          await this.layers.data.init();
          await this.layers.business.init();
          await this.layers.presentation.init();
          
          console.log('Aplicación inicializada correctamente');
        } catch (error) {
          console.error('Error inicializando aplicación:', error);
        }
      }
    }
    
    // Inicializar cuando el DOM esté listo
    document.addEventListener('DOMContentLoaded', () => {
      new ApplicationArchitecture();
    });
  </script>
</body>
</html>
```

#### Patrón MVC (Model-View-Controller)
```html
<!-- Implementación del patrón MVC -->
<div class="mvc-application">
  <!-- View: Interfaz de usuario -->
  <div class="user-management-view">
    <h2>Gestión de Usuarios</h2>
    
    <!-- Formulario de usuario -->
    <form id="user-form" class="user-form">
      <div class="form-group">
        <label for="user-name">Nombre:</label>
        <input type="text" id="user-name" name="name" required>
      </div>
      
      <div class="form-group">
        <label for="user-email">Email:</label>
        <input type="email" id="user-email" name="email" required>
      </div>
      
      <div class="form-group">
        <label for="user-role">Rol:</label>
        <select id="user-role" name="role">
          <option value="user">Usuario</option>
          <option value="admin">Administrador</option>
          <option value="moderator">Moderador</option>
        </select>
      </div>
      
      <button type="submit" class="btn btn-primary">Guardar Usuario</button>
    </form>
    
    <!-- Lista de usuarios -->
    <div id="users-list" class="users-list">
      <!-- Usuarios cargados dinámicamente -->
    </div>
  </div>
</div>

<script>
// Model: Datos y lógica de negocio
class UserModel {
  constructor() {
    this.users = [];
    this.observers = [];
  }
  
  addObserver(observer) {
    this.observers.push(observer);
  }
  
  notifyObservers() {
    this.observers.forEach(observer => observer.update(this.users));
  }
  
  async getUsers() {
    try {
      const response = await fetch('/api/users');
      this.users = await response.json();
      this.notifyObservers();
      return this.users;
    } catch (error) {
      console.error('Error obteniendo usuarios:', error);
      throw error;
    }
  }
  
  async createUser(userData) {
    try {
      const response = await fetch('/api/users', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(userData)
      });
      
      const newUser = await response.json();
      this.users.push(newUser);
      this.notifyObservers();
      return newUser;
    } catch (error) {
      console.error('Error creando usuario:', error);
      throw error;
    }
  }
  
  async updateUser(id, userData) {
    try {
      const response = await fetch(`/api/users/${id}`, {
        method: 'PUT',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(userData)
      });
      
      const updatedUser = await response.json();
      const index = this.users.findIndex(user => user.id === id);
      
      if (index !== -1) {
        this.users[index] = updatedUser;
        this.notifyObservers();
      }
      
      return updatedUser;
    } catch (error) {
      console.error('Error actualizando usuario:', error);
      throw error;
    }
  }
  
  async deleteUser(id) {
    try {
      await fetch(`/api/users/${id}`, {
        method: 'DELETE'
      });
      
      this.users = this.users.filter(user => user.id !== id);
      this.notifyObservers();
    } catch (error) {
      console.error('Error eliminando usuario:', error);
      throw error;
    }
  }
}

// View: Interfaz de usuario
class UserView {
  constructor() {
    this.userForm = document.getElementById('user-form');
    this.usersList = document.getElementById('users-list');
    this.bindEvents();
  }
  
  bindEvents() {
    this.userForm.addEventListener('submit', (e) => {
      e.preventDefault();
      this.handleFormSubmit();
    });
  }
  
  handleFormSubmit() {
    const formData = new FormData(this.userForm);
    const userData = {
      name: formData.get('name'),
      email: formData.get('email'),
      role: formData.get('role')
    };
    
    // Notificar al controlador
    this.onUserSubmit(userData);
    
    // Limpiar formulario
    this.userForm.reset();
  }
  
  onUserSubmit(userData) {
    // Callback que será establecido por el controlador
    if (this.userSubmitCallback) {
      this.userSubmitCallback(userData);
    }
  }
  
  renderUsers(users) {
    this.usersList.innerHTML = users.map(user => `
      <div class="user-item" data-user-id="${user.id}">
        <div class="user-info">
          <h3>${user.name}</h3>
          <p>${user.email}</p>
          <span class="user-role">${user.role}</span>
        </div>
        <div class="user-actions">
          <button class="btn btn-secondary edit-user" data-user-id="${user.id}">Editar</button>
          <button class="btn btn-danger delete-user" data-user-id="${user.id}">Eliminar</button>
        </div>
      </div>
    `).join('');
    
    // Bindear eventos de acciones
    this.bindUserActions();
  }
  
  bindUserActions() {
    // Eventos de edición
    this.usersList.querySelectorAll('.edit-user').forEach(button => {
      button.addEventListener('click', (e) => {
        const userId = e.target.dataset.userId;
        this.onUserEdit(userId);
      });
    });
    
    // Eventos de eliminación
    this.usersList.querySelectorAll('.delete-user').forEach(button => {
      button.addEventListener('click', (e) => {
        const userId = e.target.dataset.userId;
        this.onUserDelete(userId);
      });
    });
  }
  
  onUserEdit(userId) {
    if (this.userEditCallback) {
      this.userEditCallback(userId);
    }
  }
  
  onUserDelete(userId) {
    if (this.userDeleteCallback) {
      this.userDeleteCallback(userId);
    }
  }
  
  showMessage(message, type = 'info') {
    const messageDiv = document.createElement('div');
    messageDiv.className = `message message-${type}`;
    messageDiv.textContent = message;
    
    document.body.appendChild(messageDiv);
    
    setTimeout(() => {
      messageDiv.remove();
    }, 3000);
  }
}

// Controller: Lógica de control
class UserController {
  constructor(model, view) {
    this.model = model;
    this.view = view;
    
    this.setupCallbacks();
    this.model.addObserver(this.view);
  }
  
  setupCallbacks() {
    this.view.userSubmitCallback = (userData) => this.handleUserSubmit(userData);
    this.view.userEditCallback = (userId) => this.handleUserEdit(userId);
    this.view.userDeleteCallback = (userId) => this.handleUserDelete(userId);
  }
  
  async init() {
    try {
      await this.model.getUsers();
    } catch (error) {
      this.view.showMessage('Error cargando usuarios', 'error');
    }
  }
  
  async handleUserSubmit(userData) {
    try {
      await this.model.createUser(userData);
      this.view.showMessage('Usuario creado exitosamente', 'success');
    } catch (error) {
      this.view.showMessage('Error creando usuario', 'error');
    }
  }
  
  async handleUserEdit(userId) {
    // Implementar lógica de edición
    console.log('Editando usuario:', userId);
  }
  
  async handleUserDelete(userId) {
    try {
      await this.model.deleteUser(userId);
      this.view.showMessage('Usuario eliminado exitosamente', 'success');
    } catch (error) {
      this.view.showMessage('Error eliminando usuario', 'error');
    }
  }
}

// Inicialización del patrón MVC
document.addEventListener('DOMContentLoaded', () => {
  const userModel = new UserModel();
  const userView = new UserView();
  const userController = new UserController(userModel, userView);
  
  userController.init();
});
</script>
```

### 2. Testing y Debugging Avanzado

#### Testing Unitario con Jest
```html
<!-- Aplicación con testing integrado -->
<div class="testable-application">
  <div class="calculator">
    <h3>Calculadora</h3>
    
    <div class="calculator-display">
      <input type="text" id="display" readonly value="0">
    </div>
    
    <div class="calculator-buttons">
      <button class="calc-btn" data-action="clear">C</button>
      <button class="calc-btn" data-action="backspace">⌫</button>
      <button class="calc-btn" data-action="operator" data-value="/">÷</button>
      
      <button class="calc-btn" data-action="number" data-value="7">7</button>
      <button class="calc-btn" data-action="number" data-value="8">8</button>
      <button class="calc-btn" data-action="number" data-value="9">9</button>
      <button class="calc-btn" data-action="operator" data-value="*">×</button>
      
      <button class="calc-btn" data-action="number" data-value="4">4</button>
      <button class="calc-btn" data-action="number" data-action="5">5</button>
      <button class="calc-btn" data-action="number" data-value="6">6</button>
      <button class="calc-btn" data-action="operator" data-value="-">-</button>
      
      <button class="calc-btn" data-action="number" data-value="1">1</button>
      <button class="calc-btn" data-action="number" data-value="2">2</button>
      <button class="calc-btn" data-action="number" data-value="3">3</button>
      <button class="calc-btn" data-action="operator" data-value="+">+</button>
      
      <button class="calc-btn" data-action="number" data-value="0">0</button>
      <button class="calc-btn" data-action="decimal">.</button>
      <button class="calc-btn" data-action="equals" style="grid-column: span 2;">=</button>
    </div>
  </div>
  
  <!-- Panel de testing -->
  <div class="testing-panel">
    <h4>Panel de Testing</h4>
    <button id="run-tests" class="btn btn-primary">Ejecutar Tests</button>
    <div id="test-results" class="test-results"></div>
  </div>
</div>

<script>
// Clase Calculadora para testing
class Calculator {
  constructor() {
    this.currentValue = 0;
    this.previousValue = null;
    this.operation = null;
    this.newNumber = true;
  }
  
  // Métodos principales
  add(a, b) {
    return a + b;
  }
  
  subtract(a, b) {
    return a - b;
  }
  
  multiply(a, b) {
    return a * b;
  }
  
  divide(a, b) {
    if (b === 0) {
      throw new Error('División por cero');
    }
    return a / b;
  }
  
  // Métodos de la calculadora
  inputNumber(number) {
    if (this.newNumber) {
      this.currentValue = number;
      this.newNumber = false;
    } else {
      this.currentValue = this.currentValue * 10 + number;
    }
    return this.currentValue;
  }
  
  inputDecimal() {
    if (this.newNumber) {
      this.currentValue = 0;
      this.newNumber = false;
    }
    
    const currentString = this.currentValue.toString();
    if (!currentString.includes('.')) {
      this.currentValue = parseFloat(currentString + '.');
    }
    
    return this.currentValue;
  }
  
  setOperation(operation) {
    if (this.operation && !this.newNumber) {
      this.calculate();
    }
    
    this.previousValue = this.currentValue;
    this.operation = operation;
    this.newNumber = true;
  }
  
  calculate() {
    if (this.operation && this.previousValue !== null) {
      switch (this.operation) {
        case '+':
          this.currentValue = this.add(this.previousValue, this.currentValue);
          break;
        case '-':
          this.currentValue = this.subtract(this.previousValue, this.currentValue);
          break;
        case '*':
          this.currentValue = this.multiply(this.previousValue, this.currentValue);
          break;
        case '/':
          this.currentValue = this.divide(this.previousValue, this.currentValue);
          break;
      }
      
      this.operation = null;
      this.previousValue = null;
      this.newNumber = true;
    }
    
    return this.currentValue;
  }
  
  clear() {
    this.currentValue = 0;
    this.previousValue = null;
    this.operation = null;
    this.newNumber = true;
  }
  
  backspace() {
    if (!this.newNumber) {
      this.currentValue = Math.floor(this.currentValue / 10);
      if (this.currentValue === 0) {
        this.newNumber = true;
      }
    }
    return this.currentValue;
  }
  
  getCurrentValue() {
    return this.currentValue;
  }
}

// Framework de testing simple
class TestFramework {
  constructor() {
    this.tests = [];
    this.results = [];
  }
  
  test(name, testFunction) {
    this.tests.push({ name, testFunction });
  }
  
  expect(value) {
    return {
      toBe: (expected) => {
        if (value === expected) {
          return { pass: true };
        } else {
          return { 
            pass: false, 
            message: `Expected ${expected}, but got ${value}` 
          };
        }
      },
      
      toEqual: (expected) => {
        if (JSON.stringify(value) === JSON.stringify(expected)) {
          return { pass: true };
        } else {
          return { 
            pass: false, 
            message: `Expected ${JSON.stringify(expected)}, but got ${JSON.stringify(value)}` 
          };
        }
      },
      
      toThrow: (expectedError) => {
        try {
          value();
          return { 
            pass: false, 
            message: 'Expected function to throw an error' 
          };
        } catch (error) {
          if (expectedError && error.message !== expectedError) {
            return { 
              pass: false, 
              message: `Expected error "${expectedError}", but got "${error.message}"` 
            };
          }
          return { pass: true };
        }
      }
    };
  }
  
  runTests() {
    this.results = [];
    
    this.tests.forEach(test => {
      try {
        test.testFunction();
        this.results.push({ name: test.name, status: 'PASS' });
      } catch (error) {
        this.results.push({ 
          name: test.name, 
          status: 'FAIL', 
          error: error.message 
        });
      }
    });
    
    return this.results;
  }
  
  getSummary() {
    const total = this.results.length;
    const passed = this.results.filter(r => r.status === 'PASS').length;
    const failed = total - passed;
    
    return {
      total,
      passed,
      failed,
      successRate: (passed / total) * 100
    };
  }
}

// Tests para la calculadora
const testFramework = new TestFramework();

testFramework.test('Calculator.add should add two numbers correctly', () => {
  const calc = new Calculator();
  const result = calc.add(2, 3);
  const expectation = testFramework.expect(result).toBe(5);
  
  if (!expectation.pass) {
    throw new Error(expectation.message);
  }
});

testFramework.test('Calculator.subtract should subtract two numbers correctly', () => {
  const calc = new Calculator();
  const result = calc.subtract(5, 3);
  const expectation = testFramework.expect(result).toBe(2);
  
  if (!expectation.pass) {
    throw new Error(expectation.message);
  }
});

testFramework.test('Calculator.multiply should multiply two numbers correctly', () => {
  const calc = new Calculator();
  const result = calc.multiply(4, 3);
  const expectation = testFramework.expect(result).toBe(12);
  
  if (!expectation.pass) {
    throw new Error(expectation.message);
  }
});

testFramework.test('Calculator.divide should divide two numbers correctly', () => {
  const calc = new Calculator();
  const result = calc.divide(10, 2);
  const expectation = testFramework.expect(result).toBe(5);
  
  if (!expectation.pass) {
    throw new Error(expectation.message);
  }
});

testFramework.test('Calculator.divide should throw error for division by zero', () => {
  const calc = new Calculator();
  const expectation = testFramework.expect(() => calc.divide(10, 0)).toThrow('División por cero');
  
  if (!expectation.pass) {
    throw new Error(expectation.message);
  }
});

testFramework.test('Calculator.inputNumber should handle number input correctly', () => {
  const calc = new Calculator();
  calc.inputNumber(1);
  calc.inputNumber(2);
  calc.inputNumber(3);
  
  const expectation = testFramework.expect(calc.getCurrentValue()).toBe(123);
  
  if (!expectation.pass) {
    throw new Error(expectation.message);
  }
});

testFramework.test('Calculator.clear should reset calculator state', () => {
  const calc = new Calculator();
  calc.inputNumber(5);
  calc.setOperation('+');
  calc.inputNumber(3);
  calc.clear();
  
  const expectation = testFramework.expect(calc.getCurrentValue()).toBe(0);
  
  if (!expectation.pass) {
    throw new Error(expectation.message);
  }
});

// Ejecutar tests cuando se haga clic en el botón
document.getElementById('run-tests').addEventListener('click', () => {
  const results = testFramework.runTests();
  const summary = testFramework.getSummary();
  
  const resultsDiv = document.getElementById('test-results');
  resultsDiv.innerHTML = `
    <h5>Resumen de Tests</h5>
    <p>Total: ${summary.total} | Pasados: ${summary.passed} | Fallidos: ${summary.failed}</p>
    <p>Éxito: ${summary.successRate.toFixed(1)}%</p>
    
    <h6>Resultados Detallados:</h6>
    <ul>
      ${results.map(result => `
        <li class="${result.status === 'PASS' ? 'test-pass' : 'test-fail'}">
          ${result.name}: ${result.status}
          ${result.error ? ` - ${result.error}` : ''}
        </li>
      `).join('')}
    </ul>
  `;
});
</script>
```

### 3. Seguridad Web Avanzada

#### Implementación de Seguridad
```html
<!-- Aplicación con medidas de seguridad -->
<div class="secure-application">
  <h2>Aplicación Segura</h2>
  
  <!-- Formulario seguro -->
  <form id="secure-form" class="secure-form">
    <div class="form-group">
      <label for="username">Usuario:</label>
      <input type="text" id="username" name="username" required>
    </div>
    
    <div class="form-group">
      <label for="password">Contraseña:</label>
      <input type="password" id="password" name="password" required>
    </div>
    
    <div class="form-group">
      <label for="email">Email:</label>
      <input type="email" id="email" name="email" required>
    </div>
    
    <button type="submit" class="btn btn-primary">Registrar</button>
  </form>
  
  <!-- Panel de seguridad -->
  <div class="security-panel">
    <h3>Estado de Seguridad</h3>
    <div id="security-status" class="security-status"></div>
  </div>
</div>

<script>
class SecurityManager {
  constructor() {
    this.securityConfig = {
      csrfToken: this.generateCSRFToken(),
      contentSecurityPolicy: this.getCSP(),
      rateLimit: {
        maxRequests: 100,
        timeWindow: 60000 // 1 minuto
      }
    };
    
    this.requestCount = 0;
    this.lastRequestTime = Date.now();
    
    this.init();
  }
  
  init() {
    this.setupSecurityHeaders();
    this.setupFormSecurity();
    this.setupRateLimiting();
    this.setupXSSProtection();
    this.updateSecurityStatus();
  }
  
  generateCSRFToken() {
    return 'csrf_' + Math.random().toString(36).substr(2, 9) + '_' + Date.now();
  }
  
  getCSP() {
    return {
      'default-src': ["'self'"],
      'script-src': ["'self'", "'unsafe-inline'"],
      'style-src': ["'self'", "'unsafe-inline'"],
      'img-src': ["'self'", "data:", "https:"],
      'connect-src': ["'self'"],
      'font-src': ["'self'"],
      'object-src': ["'none'"],
      'media-src': ["'self'"],
      'frame-src': ["'none'"]
    };
  }
  
  setupSecurityHeaders() {
    // Simular headers de seguridad
    const securityHeaders = {
      'X-Content-Type-Options': 'nosniff',
      'X-Frame-Options': 'DENY',
      'X-XSS-Protection': '1; mode=block',
      'Referrer-Policy': 'strict-origin-when-cross-origin',
      'Permissions-Policy': 'geolocation=(), microphone=(), camera=()'
    };
    
    console.log('Headers de seguridad configurados:', securityHeaders);
  }
  
  setupFormSecurity() {
    const form = document.getElementById('secure-form');
    
    // Añadir token CSRF
    const csrfInput = document.createElement('input');
    csrfInput.type = 'hidden';
    csrfInput.name = '_csrf';
    csrfInput.value = this.securityConfig.csrfToken;
    form.appendChild(csrfInput);
    
    // Validación de entrada
    form.addEventListener('submit', (e) => {
      e.preventDefault();
      
      if (this.validateFormSecurity(form)) {
        this.handleSecureSubmission(form);
      }
    });
  }
  
  validateFormSecurity(form) {
    const formData = new FormData(form);
    const username = formData.get('username');
    const password = formData.get('password');
    const email = formData.get('email');
    const csrfToken = formData.get('_csrf');
    
    // Validar token CSRF
    if (csrfToken !== this.securityConfig.csrfToken) {
      this.showSecurityError('Token CSRF inválido');
      return false;
    }
    
    // Validar entrada contra XSS
    if (this.containsXSS(username) || this.containsXSS(password) || this.containsXSS(email)) {
      this.showSecurityError('Entrada potencialmente peligrosa detectada');
      return false;
    }
    
    // Validar longitud de contraseña
    if (password.length < 8) {
      this.showSecurityError('La contraseña debe tener al menos 8 caracteres');
      return false;
    }
    
    // Validar formato de email
    if (!this.isValidEmail(email)) {
      this.showSecurityError('Formato de email inválido');
      return false;
    }
    
    return true;
  }
  
  containsXSS(input) {
    if (!input) return false;
    
    const xssPatterns = [
      /<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi,
      /javascript:/gi,
      /on\w+\s*=/gi,
      /<iframe\b[^<]*(?:(?!<\/iframe>)<[^<]*)*<\/iframe>/gi,
      /<object\b[^<]*(?:(?!<\/object>)<[^<]*)*<\/object>/gi
    ];
    
    return xssPatterns.some(pattern => pattern.test(input));
  }
  
  isValidEmail(email) {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
  }
  
  setupRateLimiting() {
    // Simular rate limiting
    setInterval(() => {
      this.requestCount = 0;
      this.lastRequestTime = Date.now();
    }, this.securityConfig.rateLimit.timeWindow);
  }
  
  checkRateLimit() {
    const now = Date.now();
    
    if (now - this.lastRequestTime > this.securityConfig.rateLimit.timeWindow) {
      this.requestCount = 0;
      this.lastRequestTime = now;
    }
    
    if (this.requestCount >= this.securityConfig.rateLimit.maxRequests) {
      return false;
    }
    
    this.requestCount++;
    return true;
  }
  
  setupXSSProtection() {
    // Sanitizar contenido dinámico
    const observer = new MutationObserver((mutations) => {
      mutations.forEach((mutation) => {
        if (mutation.type === 'childList') {
          mutation.addedNodes.forEach((node) => {
            if (node.nodeType === Node.TEXT_NODE) {
              node.textContent = this.sanitizeText(node.textContent);
            }
          });
        }
      });
    });
    
    observer.observe(document.body, {
      childList: true,
      subtree: true
    });
  }
  
  sanitizeText(text) {
    if (!text) return text;
    
    // Escapar caracteres HTML
    return text
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;')
      .replace(/'/g, '&#x27;');
  }
  
  async handleSecureSubmission(form) {
    if (!this.checkRateLimit()) {
      this.showSecurityError('Demasiadas solicitudes. Intenta más tarde.');
      return;
    }
    
    try {
      const formData = new FormData(form);
      const data = Object.fromEntries(formData);
      
      // Simular envío seguro
      const response = await this.sendSecureRequest('/api/register', data);
      
      if (response.success) {
        this.showSecuritySuccess('Registro exitoso');
        form.reset();
      } else {
        this.showSecurityError('Error en el registro');
      }
    } catch (error) {
      this.showSecurityError('Error de conexión');
    }
  }
  
  async sendSecureRequest(url, data) {
    // Simular request seguro
    return new Promise((resolve) => {
      setTimeout(() => {
        resolve({ success: true, message: 'Usuario registrado' });
      }, 1000);
    });
  }
  
  showSecurityError(message) {
    this.updateSecurityStatus('error', message);
  }
  
  showSecuritySuccess(message) {
    this.updateSecurityStatus('success', message);
  }
  
  updateSecurityStatus(type, message) {
    const statusDiv = document.getElementById('security-status');
    statusDiv.innerHTML = `
      <div class="security-message security-${type}">
        ${message}
      </div>
      <div class="security-info">
        <p><strong>Token CSRF:</strong> ${this.securityConfig.csrfToken}</p>
        <p><strong>Requests/min:</strong> ${this.requestCount}/${this.securityConfig.rateLimit.maxRequests}</p>
        <p><strong>XSS Protection:</strong> Activo</p>
        <p><strong>CSP:</strong> Configurado</p>
      </div>
    `;
  }
}

// Inicializar gestor de seguridad
document.addEventListener('DOMContentLoaded', () => {
  new SecurityManager();
});
</script>
```

## Ejercicios Prácticos

### Ejercicio 1: Arquitectura de Capas
Implementa una aplicación web con arquitectura de capas bien definida.

**Requisitos:**
- Capa de presentación
- Capa de lógica de negocio
- Capa de datos
- Capa de utilidades

### Ejercicio 2: Patrón MVC Completo
Crea una aplicación completa implementando el patrón MVC.

**Requisitos:**
- Modelo de datos
- Vista de usuario
- Controlador principal
- Comunicación entre capas

### Ejercicio 3: Testing Unitario
Implementa un sistema completo de testing unitario.

**Requisitos:**
- Framework de testing
- Tests para todas las funciones
- Cobertura de código
- Reportes de testing

### Ejercicio 4: Testing de Integración
Crea tests de integración para la aplicación completa.

**Requisitos:**
- Tests de flujo completo
- Tests de API
- Tests de base de datos
- Tests de interfaz

### Ejercicio 5: Testing E2E
Implementa testing end-to-end automatizado.

**Requisitos:**
- Tests de usuario
- Automatización de navegador
- Tests de regresión
- Reportes visuales

### Ejercicio 6: Seguridad Web
Implementa medidas de seguridad web avanzadas.

**Requisitos:**
- Protección XSS
- Protección CSRF
- Rate limiting
- Validación de entrada

### Ejercicio 7: Auditoría de Seguridad
Realiza una auditoría completa de seguridad.

**Requisitos:**
- Análisis de vulnerabilidades
- Testing de penetración
- Reporte de seguridad
- Plan de mitigación

### Ejercicio 8: Performance Testing
Implementa testing de performance completo.

**Requisitos:**
- Tests de carga
- Tests de estrés
- Métricas de performance
- Optimización basada en resultados

### Ejercicio 9: CI/CD Pipeline
Configura un pipeline completo de CI/CD.

**Requisitos:**
- Integración continua
- Testing automatizado
- Deployment automático
- Monitoreo de producción

### Ejercicio 10: Arquitectura Escalable
Diseña una arquitectura web escalable.

**Requisitos:**
- Microservicios
- Load balancing
- Cache distribuido
- Base de datos escalable

## Proyecto Integrador: Plataforma Web Empresarial

### Descripción
Crea una plataforma web empresarial completa con arquitectura escalable.

### Características
- **Arquitectura de microservicios**
- **Testing automatizado completo**
- **Pipeline CI/CD**
- **Seguridad avanzada**
- **Monitoreo y logging**

### Requisitos Técnicos
- Arquitectura de capas bien definida
- Patrón MVC implementado
- Testing unitario, integración y E2E
- Medidas de seguridad implementadas
- Pipeline de CI/CD configurado
- Documentación técnica completa

## Autoevaluación

### Cuestionario
1. ¿Qué es la arquitectura de capas?
2. ¿Cómo funciona el patrón MVC?
3. ¿Qué tipos de testing existen?
4. ¿Cómo se implementa la seguridad web?
5. ¿Qué es CI/CD y por qué es importante?

### Conceptos Clave
- **Arquitectura de capas**: Separación de responsabilidades
- **Patrón MVC**: Modelo-Vista-Controlador
- **Testing**: Verificación de funcionalidad
- **Seguridad**: Protección contra amenazas
- **CI/CD**: Integración y despliegue continuo

## Recursos Adicionales

### Documentación
- [Web Architecture](https://developer.mozilla.org/en-US/docs/Web/Architecture)
- [Testing Best Practices](https://web.dev/testing/)
- [Web Security](https://owasp.org/www-project-top-ten/)

### Herramientas
- [Jest](https://jestjs.io/)
- [Cypress](https://www.cypress.io/)
- [OWASP ZAP](https://owasp.org/www-project-zap/)

## Checklist de Competencias

- [ ] Diseñar arquitectura de capas
- [ ] Implementar patrón MVC
- [ ] Crear tests unitarios
- [ ] Implementar tests de integración
- [ ] Configurar testing E2E
- [ ] Implementar seguridad web
- [ ] Realizar auditoría de seguridad
- [ ] Configurar CI/CD pipeline
- [ ] Diseñar arquitectura escalable
- [ ] Documentar arquitectura

---

**Tiempo estimado:** 35-40 horas  
**Nivel:** Senior  
**Prerrequisitos:** Senior Level 3 completado
