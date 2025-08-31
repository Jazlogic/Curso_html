# 🌱 Junior Level 2: Elementos Semánticos y Estructuras

## 🧭 Navegación del Curso

**← Anterior**: [Junior Level 1: Fundamentos Básicos](../junior_1/README.md)  
**Siguiente →**: [Junior Level 3: Formularios y Multimedia](../junior_3/README.md)

---

# 🎯 Junior Level 2: Elementos Semánticos y Estructuras Avanzadas

## 📚 Descripción

En este nivel aprenderás sobre elementos semánticos HTML5, listas, tablas y estructuras avanzadas para crear páginas web bien organizadas y accesibles.

## 🎯 Objetivos de Aprendizaje

- Entender qué son los elementos semánticos y su importancia
- Usar elementos semánticos para estructurar páginas web
- Crear y manipular listas HTML (ordenadas, no ordenadas, de definición)
- Construir tablas HTML con estructura avanzada
- Aplicar mejores prácticas de estructuración web
- Mejorar la accesibilidad y SEO con HTML semántico

## 📖 Contenido Teórico

### 1. ¿Qué son los Elementos Semánticos?

Los elementos semánticos son etiquetas HTML que describen claramente su significado tanto para el navegador como para el desarrollador. Hacen que el código sea más legible y accesible.

**Beneficios de los elementos semánticos:**
- **Mejor accesibilidad**: Los lectores de pantalla entienden mejor la estructura
- **SEO mejorado**: Los motores de búsqueda comprenden mejor el contenido
- **Código más limpio**: Más fácil de mantener y entender
- **Mejor experiencia de usuario**: Navegación más intuitiva

### 2. Elementos Semánticos Principales

#### Header (Encabezado)
El `<header>` contiene información introductoria o navegación:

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

#### Nav (Navegación)
El `<nav>` contiene enlaces de navegación principales:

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

#### Main (Contenido Principal)
El `<main>` contiene el contenido principal de la página:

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

#### Article (Artículo)
El `<article>` representa contenido independiente y autocontenido:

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

#### Section (Sección)
El `<section>` representa una sección temática del contenido:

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

#### Aside (Contenido Lateral)
El `<aside>` contiene contenido relacionado pero separado del contenido principal:

```html
<aside>
    <h3>Publicidad</h3>
    <div class="anuncio">
        <img src="anuncio.jpg" alt="Anuncio">
        <p>¡Oferta especial!</p>
    </div>
</aside>
```

#### Footer (Pie de Página)
El `<footer>` contiene información del pie de página:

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

### 3. Listas HTML

#### Listas No Ordenadas
Las listas no ordenadas se crean con `<ul>`:

```html
<ul>
    <li>Elemento 1</li>
    <li>Elemento 2</li>
    <li>Elemento 3</li>
</ul>
```

**Atributos de lista:**
- `type`: Tipo de marcador (disc, circle, square)
- `start`: Número de inicio (solo para listas ordenadas)

#### Listas Ordenadas
Las listas ordenadas se crean con `<ol>`:

```html
<ol>
    <li>Primer paso</li>
    <li>Segundo paso</li>
    <li>Tercer paso</li>
</ol>
```

**Tipos de numeración:**
- `type="1"`: Números (1, 2, 3...)
- `type="A"`: Letras mayúsculas (A, B, C...)
- `type="a"`: Letras minúsculas (a, b, c...)
- `type="I"`: Números romanos mayúsculos (I, II, III...)
- `type="i"`: Números romanos minúsculos (i, ii, iii...)

#### Listas de Definición
Las listas de definición se crean con `<dl>`, `<dt>` y `<dd>`:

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

#### Listas Anidadas
Las listas pueden contener otras listas:

```html
<ul>
    <li>Frutas
        <ul>
            <li>Manzanas</li>
            <li>Plátanos</li>
            <li>Naranjas</li>
        </ul>
    </li>
    <li>Verduras
        <ul>
            <li>Lechuga</li>
            <li>Tomates</li>
            <li>Zanahorias</li>
        </ul>
    </li>
</ul>
```

### 4. Tablas HTML

#### Estructura Básica de Tabla
Las tablas se crean con elementos semánticos:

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

#### Elementos de Tabla
- `<table>`: Contenedor principal de la tabla
- `<thead>`: Encabezados de la tabla
- `<tbody>`: Cuerpo de la tabla
- `<tfoot>`: Pie de la tabla
- `<tr>`: Fila de la tabla
- `<th>`: Celda de encabezado
- `<td>`: Celda de datos

#### Atributos de Tabla
- `colspan`: Combinar columnas
- `rowspan`: Combinar filas
- `border`: Borde de la tabla
- `cellpadding`: Espaciado interno de celdas
- `cellspacing`: Espaciado entre celdas

#### Tabla con Celdas Combinadas
```html
<table border="1">
    <tr>
        <th rowspan="2">Nombre</th>
        <th colspan="2">Información</th>
    </tr>
    <tr>
        <th>Edad</th>
        <th>Ciudad</th>
    </tr>
    <tr>
        <td>Juan Pérez</td>
        <td>25</td>
        <td>Madrid</td>
    </tr>
</table>
```

### 5. Mejores Prácticas de Estructuración

#### Jerarquía de Encabezados
```html
<h1>Título Principal de la Página</h1>

<section>
    <h2>Sección Principal</h2>
    
    <article>
        <h3>Artículo 1</h3>
        <p>Contenido del artículo...</p>
        
        <section>
            <h4>Subsección del Artículo</h4>
            <p>Contenido de la subsección...</p>
        </section>
    </article>
    
    <article>
        <h3>Artículo 2</h3>
        <p>Contenido del segundo artículo...</p>
    </article>
</section>
```

#### Navegación Semántica
```html
<nav aria-label="Navegación principal">
    <ul>
        <li><a href="#inicio" aria-current="page">Inicio</a></li>
        <li><a href="#servicios">Servicios</a></li>
        <li><a href="#contacto">Contacto</a></li>
    </ul>
</nav>
```

---

## 🎯 EJERCICIOS PRÁCTICOS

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

## 🎯 PROYECTO INTEGRADOR: Blog Personal

**Descripción**: Crea un blog personal completo usando todos los elementos semánticos aprendidos.

**Requisitos del Proyecto**:
1. **Header semántico** con navegación principal
2. **Main con contenido principal** organizado en artículos
3. **Aside con información adicional** del autor y enlaces relacionados
4. **Footer con información de contacto** y redes sociales
5. **Navegación interna** entre secciones del blog
6. **Listas organizadas** de categorías y tags
7. **Tabla de contenido** del blog
8. **Estructura semántica correcta** usando todos los elementos aprendidos
9. **Accesibilidad básica** con navegación por teclado
10. **Validación HTML** sin errores

**Criterios de Evaluación**:
- ✅ Uso correcto de elementos semánticos
- ✅ Estructura de navegación clara
- ✅ Listas y tablas bien organizadas
- ✅ Jerarquía de encabezados lógica
- ✅ Código HTML válido y semántico
- ✅ Navegación accesible
- ✅ Contenido bien estructurado

---

## 🧠 Quiz de Autoevaluación

### Pregunta 1
¿Cuál es el propósito principal de los elementos semánticos?
- [ ] Hacer la página más bonita
- [ ] Mejorar la accesibilidad y SEO
- [ ] Reducir el tamaño del archivo
- [ ] Agregar efectos visuales

### Pregunta 2
¿Qué elemento HTML se usa para el contenido principal de la página?
- [ ] `<content>`
- [ ] `<main>`
- [ ] `<body>`
- [ ] `<primary>`

### Pregunta 3
¿Cuál es la diferencia entre `<article>` y `<section>`?
- [ ] No hay diferencia
- [ ] `<article>` es para contenido independiente, `<section>` para agrupar contenido
- [ ] `<section>` es más importante que `<article>`
- [ ] `<article>` solo se usa en blogs

### Pregunta 4
¿Qué elemento se usa para crear listas ordenadas?
- [ ] `<ul>`
- [ ] `<ol>`
- [ ] `<li>`
- [ ] `<list>`

### Pregunta 5
¿Cuál es el atributo para combinar columnas en una tabla?
- [ ] `rowspan`
- [ ] `colspan`
- [ ] `merge`
- [ ] `combine`

---

## 📚 CONCEPTOS CLAVE A RECORDAR

1. **Los elementos semánticos mejoran la accesibilidad y SEO**
2. **Usar `header`, `nav`, `main`, `article`, `section`, `aside`, `footer` apropiadamente**
3. **Las tablas son para datos tabulares, no para diseño**
4. **Las listas ayudan a organizar información de manera clara**
5. **La estructura semántica facilita el mantenimiento del código**
6. **Los encabezados deben seguir una jerarquía lógica**
7. **El contenido debe estar organizado de manera coherente**
8. **La navegación debe ser clara y accesible**

## 🚀 PRÓXIMO NIVEL

En el siguiente nivel (Junior Level 3) aprenderemos sobre:
- Formularios HTML5 avanzados
- Elementos multimedia (audio, video, iframes)
- Validación de formularios
- Accesibilidad básica
- Integración con CSS

---

## 📚 RECURSOS ADICIONALES

### Documentación Oficial
- [HTML5 Semantic Elements](https://www.w3schools.com/html/html5_semantic_elements.asp)
- [MDN - HTML Tables](https://developer.mozilla.org/es/docs/Learn/HTML/Tables)
- [HTML Lists](https://developer.mozilla.org/es/docs/Learn/HTML/Introduction_to_HTML/HTML_text_fundamentals#lists)

### Herramientas de Validación
- [HTML Validator](https://validator.w3.org/)
- [Nu HTML Checker](https://validator.nu/)
- [W3C Markup Validation Service](https://validator.w3.org/)

### Recursos de Accesibilidad
- [Web Accessibility Initiative (WAI)](https://www.w3.org/WAI/)
- [WebAIM](https://webaim.org/)
- [A11Y Project](https://www.a11yproject.com/)

---

## 🎯 Checklist de Competencias

### ✅ Al finalizar este nivel podrás:
- [ ] Usar elementos semánticos HTML5 apropiadamente
- [ ] Crear estructuras de navegación claras
- [ ] Organizar contenido con listas y tablas
- [ ] Estructurar páginas web de manera semántica
- [ ] Mejorar la accesibilidad básica
- [ ] Crear jerarquías de encabezados lógicas
- [ ] Usar elementos `<article>`, `<section>`, `<aside>` correctamente
- [ ] Construir tablas HTML con estructura avanzada
- [ ] Crear listas anidadas y complejas
- [ ] Aplicar mejores prácticas de estructuración

**¡Excelente trabajo! Has dominado los elementos semánticos y estructuras avanzadas de HTML. Estás listo para aprender sobre formularios y multimedia.** 🎉
