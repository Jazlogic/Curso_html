# MÓDULO 2: ELEMENTOS SEMÁNTICOS Y ESTRUCTURAS AVANZADAS
## Nivel: Principiante - Intermedio

### ¿Qué son los Elementos Semánticos?
Los elementos semánticos son etiquetas HTML que describen claramente su significado tanto para el navegador como para el desarrollador. Hacen que el código sea más legible y accesible.

### Elementos Semánticos Principales

#### 1. Header (Encabezado)
```html
<header>
    <h1>Nombre del Sitio</h1>
    <nav>
        <ul>
            <li><a href="#inicio">Inicio</a></li>
            <li><a href="#servicios">Servicios</a></li>
            <li><a href="#contacto">Contacto</a></li>
        </ul>
    </nav>
</header>
```

#### 2. Nav (Navegación)
```html
<nav>
    <ul>
        <li><a href="#inicio">Inicio</a></li>
        <li><a href="#productos">Productos</a></li>
        <li><a href="#sobre-nosotros">Sobre Nosotros</a></li>
        <li><a href="#contacto">Contacto</a></li>
    </ul>
</nav>
```

#### 3. Main (Contenido Principal)
```html
<main>
    <article>
        <h2>Artículo Principal</h2>
        <p>Contenido del artículo...</p>
    </article>
    
    <aside>
        <h3>Información Adicional</h3>
        <p>Contenido relacionado...</p>
    </aside>
</main>
```

#### 4. Article (Artículo)
```html
<article>
    <header>
        <h2>Título del Artículo</h2>
        <time datetime="2024-01-15">15 de Enero, 2024</time>
    </header>
    
    <section>
        <h3>Introducción</h3>
        <p>Texto de introducción...</p>
    </section>
    
    <footer>
        <p>Autor: Juan Pérez</p>
    </footer>
</article>
```

#### 5. Section (Sección)
```html
<section>
    <h2>Nuestros Servicios</h2>
    <div class="servicio">
        <h3>Diseño Web</h3>
        <p>Creamos sitios web modernos y responsivos.</p>
    </div>
    <div class="servicio">
        <h3>Desarrollo de Apps</h3>
        <p>Desarrollamos aplicaciones móviles nativas.</p>
    </div>
</section>
```

#### 6. Aside (Contenido Lateral)
```html
<aside>
    <h3>Publicidad</h3>
    <div class="anuncio">
        <img src="anuncio.jpg" alt="Anuncio">
        <p>¡Oferta especial!</p>
    </div>
</aside>
```

#### 7. Footer (Pie de Página)
```html
<footer>
    <div class="info-contacto">
        <h4>Contacto</h4>
        <p>Email: info@empresa.com</p>
        <p>Teléfono: +1 234 567 890</p>
    </div>
    
    <div class="redes-sociales">
        <h4>Síguenos</h4>
        <a href="#facebook">Facebook</a>
        <a href="#twitter">Twitter</a>
        <a href="#instagram">Instagram</a>
    </div>
    
    <p>&copy; 2024 Empresa. Todos los derechos reservados.</p>
</footer>
```

### Listas HTML

#### Listas No Ordenadas
```html
<ul>
    <li>Elemento 1</li>
    <li>Elemento 2</li>
    <li>Elemento 3</li>
</ul>
```

#### Listas Ordenadas
```html
<ol>
    <li>Primer paso</li>
    <li>Segundo paso</li>
    <li>Tercer paso</li>
</ol>
```

#### Listas de Definición
```html
<dl>
    <dt>HTML</dt>
    <dd>Lenguaje de marcado para crear páginas web.</dd>
    
    <dt>CSS</dt>
    <dd>Lenguaje de estilos para diseñar páginas web.</dd>
    
    <dt>JavaScript</dt>
    <dd>Lenguaje de programación para hacer páginas interactivas.</dd>
</dl>
```

### Tablas HTML

#### Estructura Básica de Tabla
```html
<table>
    <thead>
        <tr>
            <th>Nombre</th>
            <th>Edad</th>
            <th>Ciudad</th>
        </tr>
    </thead>
    
    <tbody>
        <tr>
            <td>Juan Pérez</td>
            <td>25</td>
            <td>Madrid</td>
        </tr>
        <tr>
            <td>María García</td>
            <td>30</td>
            <td>Barcelona</td>
        </tr>
    </tbody>
    
    <tfoot>
        <tr>
            <td colspan="3">Total: 2 personas</td>
        </tr>
    </tfoot>
</table>
```

#### Atributos de Tabla
- `colspan`: Combinar columnas
- `rowspan`: Combinar filas
- `border`: Borde de la tabla
- `cellpadding`: Espaciado interno de celdas
- `cellspacing`: Espaciado entre celdas

---

## EJERCICIOS PRÁCTICOS

### Ejercicio 1: Blog Personal Semántico
**Objetivo**: Crear un blog personal usando elementos semánticos.

**Requisitos**:
- Header con navegación
- Main con 2 artículos
- Aside con información del autor
- Footer con enlaces sociales
- Usar `article`, `section`, `header`, `footer`

### Ejercicio 2: Sitio Web de Restaurante
**Objetivo**: Crear la estructura de un sitio web de restaurante.

**Requisitos**:
- Header con logo y menú de navegación
- Hero section con imagen principal
- Sección de menú con tablas
- Sección de ubicación y horarios
- Footer con información de contacto

### Ejercicio 3: Portafolio de Trabajo
**Objetivo**: Crear un portafolio profesional.

**Requisitos**:
- Header con información personal
- Main con proyectos organizados en secciones
- Aside con habilidades técnicas
- Footer con enlaces profesionales
- Usar `section` para cada categoría de proyecto

### Ejercicio 4: Página de Noticias Completa
**Objetivo**: Crear una página de noticias con estructura semántica.

**Requisitos**:
- Header con navegación y logo
- Main con noticia principal y secundarias
- Aside con noticias relacionadas
- Footer con información del periódico
- Usar `article` para cada noticia

### Ejercicio 5: E-commerce Básico
**Objetivo**: Crear la estructura de una tienda online.

**Requisitos**:
- Header con carrito y búsqueda
- Main con catálogo de productos
- Aside con filtros y categorías
- Footer con políticas y contacto
- Usar `section` para categorías de productos

### Ejercicio 6: Página de Servicios Profesionales
**Objetivo**: Crear una página de servicios con estructura semántica.

**Requisitos**:
- Header con información de la empresa
- Main con descripción de servicios
- Aside con testimonios de clientes
- Footer con información legal
- Usar `article` para cada servicio

### Ejercicio 7: Galería de Fotos Avanzada
**Objetivo**: Crear una galería con elementos semánticos.

**Requisitos**:
- Header con título y navegación
- Main con galería organizada en secciones
- Aside con información de la galería
- Footer con créditos de fotos
- Usar `figure` y `figcaption` para imágenes

### Ejercicio 8: Página de Eventos Corporativos
**Objetivo**: Crear una página de eventos empresariales.

**Requisitos**:
- Header con información de la empresa
- Main con calendario de eventos
- Aside con registro y contacto
- Footer con información legal
- Usar `time` para fechas y `section` para eventos

### Ejercicio 9: Sitio Web de Agencia de Viajes
**Objetivo**: Crear un sitio web de agencia de viajes.

**Requisitos**:
- Header con destinos populares
- Main con ofertas de viajes
- Aside con formulario de búsqueda
- Footer con información de contacto
- Usar `article` para cada destino

### Ejercicio 10: Página de Recursos Educativos
**Objetivo**: Crear una página de recursos educativos.

**Requisitos**:
- Header con navegación por materias
- Main con recursos organizados por categorías
- Aside con recursos destacados
- Footer con información de contacto
- Usar `section` para cada materia y `article` para cada recurso

---

## CONCEPTOS CLAVE A RECORDAR

1. **Los elementos semánticos mejoran la accesibilidad y SEO**
2. **Usar `header`, `nav`, `main`, `article`, `section`, `aside`, `footer` apropiadamente**
3. **Las tablas son para datos tabulares, no para diseño**
4. **Las listas ayudan a organizar información de manera clara**
5. **La estructura semántica facilita el mantenimiento del código**

## PRÓXIMO MÓDULO
En el siguiente módulo aprenderemos sobre formularios avanzados, multimedia y accesibilidad.

---

## RECURSOS ADICIONALES
- [HTML5 Semantic Elements](https://www.w3schools.com/html/html5_semantic_elements.asp)
- [MDN - HTML Tables](https://developer.mozilla.org/es/docs/Learn/HTML/Tables)
- [HTML Lists](https://developer.mozilla.org/es/docs/Learn/HTML/Introduction_to_HTML/HTML_text_fundamentals#lists)
