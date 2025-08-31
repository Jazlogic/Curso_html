# MÓDULO 3: FORMULARIOS AVANZADOS, MULTIMEDIA Y ACCESIBILIDAD
## Nivel: Intermedio

### Formularios HTML Avanzados

#### Estructura Básica de Formulario
```html
<form action="/procesar" method="POST" enctype="multipart/form-data">
    <!-- Campos del formulario -->
    <button type="submit">Enviar</button>
</form>
```

#### Tipos de Campos de Entrada

##### Campos de Texto
```html
<!-- Texto simple -->
<input type="text" name="nombre" placeholder="Tu nombre" required>

<!-- Email -->
<input type="email" name="email" placeholder="tu@email.com" required>

<!-- Contraseña -->
<input type="password" name="password" minlength="8" required>

<!-- Número -->
<input type="number" name="edad" min="18" max="100" step="1">

<!-- Teléfono -->
<input type="tel" name="telefono" pattern="[0-9]{9}">

<!-- URL -->
<input type="url" name="sitio-web" placeholder="https://ejemplo.com">

<!-- Búsqueda -->
<input type="search" name="busqueda" placeholder="Buscar...">
```

##### Campos de Fecha y Hora
```html
<!-- Fecha -->
<input type="date" name="fecha-nacimiento">

<!-- Hora -->
<input type="time" name="hora-cita">

<!-- Fecha y hora -->
<input type="datetime-local" name="fecha-hora">

<!-- Mes -->
<input type="month" name="mes">

<!-- Semana -->
<input type="week" name="semana">
```

##### Campos de Selección
```html
<!-- Checkbox -->
<input type="checkbox" name="terminos" id="terminos" required>
<label for="terminos">Acepto los términos y condiciones</label>

<!-- Radio buttons -->
<input type="radio" name="genero" value="masculino" id="masculino">
<label for="masculino">Masculino</label>

<input type="radio" name="genero" value="femenino" id="femenino">
<label for="femenino">Femenino</label>

<!-- Select -->
<select name="pais" required>
    <option value="">Selecciona un país</option>
    <option value="es">España</option>
    <option value="mx">México</option>
    <option value="ar">Argentina</option>
    <option value="co">Colombia</option>
</select>

<!-- Select múltiple -->
<select name="idiomas" multiple>
    <option value="es">Español</option>
    <option value="en">Inglés</option>
    <option value="fr">Francés</option>
    <option value="de">Alemán</option>
</select>
```

##### Campos Especiales
```html
<!-- Rango -->
<input type="range" name="satisfaccion" min="1" max="10" value="5">
<label for="satisfaccion">Nivel de satisfacción: <span id="valor-rango">5</span></label>

<!-- Color -->
<input type="color" name="color-favorito">

<!-- Archivo -->
<input type="file" name="documento" accept=".pdf,.doc,.docx" multiple>

<!-- Textarea -->
<textarea name="comentario" rows="4" cols="50" placeholder="Escribe tu comentario aquí..."></textarea>
```

#### Atributos de Validación
```html
<!-- Campos requeridos -->
<input type="text" name="nombre" required>

<!-- Longitud mínima y máxima -->
<input type="text" name="usuario" minlength="3" maxlength="20">

<!-- Patrón de validación -->
<input type="text" name="codigo-postal" pattern="[0-9]{5}" title="5 dígitos numéricos">

<!-- Valor por defecto -->
<input type="text" name="ciudad" value="Madrid">

<!-- Solo lectura -->
<input type="text" name="id-usuario" value="12345" readonly>

<!-- Deshabilitado -->
<input type="text" name="campo-deshabilitado" disabled>
```

### Elementos Multimedia

#### Imágenes
```html
<!-- Imagen básica -->
<img src="imagen.jpg" alt="Descripción de la imagen" width="300" height="200">

<!-- Imagen responsiva -->
<img src="imagen.jpg" alt="Descripción" style="max-width: 100%; height: auto;">

<!-- Imagen con mapa de imagen -->
<img src="imagen.jpg" alt="Mapa del mundo" usemap="#mapamundo">
<map name="mapamundo">
    <area shape="rect" coords="0,0,100,100" href="#europa" alt="Europa">
    <area shape="rect" coords="100,0,200,100" href="#america" alt="América">
</map>
```

#### Audio
```html
<audio controls>
    <source src="musica.mp3" type="audio/mpeg">
    <source src="musica.ogg" type="audio/ogg">
    Tu navegador no soporta el elemento de audio.
</audio>

<!-- Audio con atributos -->
<audio controls autoplay loop muted preload="auto">
    <source src="musica.mp3" type="audio/mpeg">
</audio>
```

#### Video
```html
<video width="640" height="360" controls>
    <source src="video.mp4" type="video/mp4">
    <source src="video.webm" type="video/webm">
    Tu navegador no soporta el elemento de video.
</video>

<!-- Video con poster y atributos -->
<video controls poster="poster.jpg" preload="metadata">
    <source src="video.mp4" type="video/mp4">
</video>
```

#### Iframe (Contenido Embebido)
```html
<!-- Video de YouTube -->
<iframe width="560" height="315" 
        src="https://www.youtube.com/embed/dQw4w9WgXcQ" 
        frameborder="0" 
        allowfullscreen>
</iframe>

<!-- Mapa de Google -->
<iframe src="https://www.google.com/maps/embed?pb=..." 
        width="600" height="450" 
        style="border:0;" 
        allowfullscreen="" 
        loading="lazy">
</iframe>
```

### Accesibilidad Web

#### Atributos de Accesibilidad
```html
<!-- Labels asociados -->
<label for="nombre">Nombre:</label>
<input type="text" id="nombre" name="nombre" aria-describedby="nombre-help">
<div id="nombre-help">Ingresa tu nombre completo</div>

<!-- ARIA labels -->
<button aria-label="Cerrar ventana" aria-describedby="cerrar-desc">
    <span aria-hidden="true">&times;</span>
</button>
<div id="cerrar-desc">Presiona para cerrar la ventana actual</div>

<!-- Roles ARIA -->
<div role="banner">Encabezado del sitio</div>
<div role="main">Contenido principal</div>
<div role="complementary">Información adicional</div>
<div role="contentinfo">Pie de página</div>

<!-- Estados ARIA -->
<button aria-expanded="false" aria-controls="menu">
    Menú
</button>
<div id="menu" aria-hidden="true">
    <!-- Contenido del menú -->
</div>
```

#### Navegación por Teclado
```html
<!-- Tabindex para orden de navegación -->
<a href="#inicio" tabindex="1">Inicio</a>
<a href="#servicios" tabindex="2">Servicios</a>
<a href="#contacto" tabindex="3">Contacto</a>

<!-- Skip links para accesibilidad -->
<a href="#contenido-principal" class="skip-link">
    Saltar al contenido principal
</a>
```

---

## EJERCICIOS PRÁCTICOS

### Ejercicio 1: Formulario de Registro Completo
**Objetivo**: Crear un formulario de registro de usuario completo.

**Requisitos**:
- Campos: nombre, apellido, email, contraseña, confirmar contraseña
- Validación HTML5 nativa
- Campos de fecha de nacimiento y género
- Checkbox para términos y condiciones
- Botón de envío y reset

### Ejercicio 2: Formulario de Reserva de Hotel
**Objetivo**: Crear un formulario de reserva de hotel.

**Requisitos**:
- Fechas de llegada y salida
- Número de huéspedes y habitaciones
- Selección de tipo de habitación
- Servicios adicionales (checkboxes)
- Información de contacto
- Validación de fechas

### Ejercicio 3: Formulario de Encuesta de Satisfacción
**Objetivo**: Crear una encuesta de satisfacción del cliente.

**Requisitos**:
- Escala de satisfacción (1-10)
- Preguntas de opción múltiple
- Campos de texto para comentarios
- Selección de categoría de producto
- Botón de envío

### Ejercicio 4: Galería Multimedia Responsiva
**Objetivo**: Crear una galería con imágenes, audio y video.

**Requisitos**:
- 6 imágenes con descripciones
- 2 archivos de audio
- 1 video con poster
- Navegación por teclado
- Atributos de accesibilidad

### Ejercicio 5: Formulario de Pedido Online
**Objetivo**: Crear un formulario de pedido para una tienda.

**Requisitos**:
- Selección de productos con cantidades
- Información de envío
- Métodos de pago
- Código de descuento
- Resumen del pedido

### Ejercicio 6: Página de Contacto Accesible
**Objetivo**: Crear una página de contacto con máxima accesibilidad.

**Requisitos**:
- Formulario de contacto
- Información de la empresa
- Mapa embebido
- Navegación por teclado
- Roles ARIA apropiados

### Ejercicio 7: Formulario de Inscripción a Evento
**Objetivo**: Crear un formulario de inscripción a evento.

**Requisitos**:
- Información personal
- Selección de talleres
- Requisitos dietéticos
- Información de emergencia
- Validación de campos

### Ejercicio 8: Panel de Administración
**Objetivo**: Crear un panel de administración con formularios.

**Requisitos**:
- Login de administrador
- Formulario de gestión de usuarios
- Formulario de configuración del sitio
- Validación de permisos
- Interfaz accesible

### Ejercicio 9: Formulario de Solicitud de Empleo
**Objetivo**: Crear un formulario de solicitud de empleo.

**Requisitos**:
- Información personal y de contacto
- Experiencia laboral
- Educación
- Subida de CV
- Carta de presentación

### Ejercicio 10: Sistema de Comentarios
**Objetivo**: Crear un sistema de comentarios para un blog.

**Requisitos**:
- Formulario de comentario
- Campos: nombre, email, comentario
- Validación de spam
- Moderación de contenido
- Interfaz accesible

---

## CONCEPTOS CLAVE A RECORDAR

1. **Los formularios HTML5 tienen validación nativa**
2. **Usar `label` para asociar texto con campos de entrada**
3. **Los atributos ARIA mejoran la accesibilidad**
4. **El multimedia debe tener alternativas de texto**
5. **La navegación por teclado es esencial para la accesibilidad**

## PRÓXIMO MÓDULO
En el siguiente módulo aprenderemos sobre HTML avanzado, APIs del navegador y mejores prácticas.

---

## RECURSOS ADICIONALES
- [HTML Forms](https://developer.mozilla.org/es/docs/Learn/Forms)
- [HTML5 Input Types](https://developer.mozilla.org/es/docs/Web/HTML/Element/input)
- [Web Accessibility Initiative (WAI)](https://www.w3.org/WAI/)
- [ARIA Best Practices](https://www.w3.org/TR/wai-aria-practices/)
