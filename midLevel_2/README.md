# 🚀 Mid Level 2: Accesibilidad y SEO

## 🧭 Navegación del Curso

**← Anterior**: [Mid Level 1: HTML Avanzado](../midLevel_1/README.md)  
**Siguiente →**: [Mid Level 3: Integración CSS/JS](../midLevel_3/README.md)

---

## Descripción del Módulo

En este módulo aprenderás las técnicas avanzadas de accesibilidad web y optimización para motores de búsqueda (SEO). Dominarás la implementación de estándares WCAG, la creación de contenido accesible, y las mejores prácticas para posicionamiento web.

## Objetivos de Aprendizaje

Al finalizar este módulo serás capaz de:

- Implementar estándares de accesibilidad WCAG 2.1 AA
- Crear contenido web completamente accesible
- Optimizar sitios web para motores de búsqueda
- Implementar microdatos y schema.org
- Crear meta tags efectivos para redes sociales
- Aplicar técnicas avanzadas de SEO on-page

## Contenido Teórico

### 1. Accesibilidad Web Avanzada

#### Estándares WCAG 2.1
- **Principio 1: Perceptible**
  - Alternativas de texto para contenido no textual
  - Contenido multimedia accesible
  - Contraste de color adecuado (mínimo 4.5:1)
  - Redimensionamiento de texto sin pérdida de funcionalidad

- **Principio 2: Operable**
  - Navegación por teclado completa
  - Tiempo suficiente para leer y usar el contenido
  - No contenido que pueda causar convulsiones
  - Navegación accesible

- **Principio 3: Comprensible**
  - Texto legible y comprensible
  - Páginas web que operan de manera predecible
  - Asistencia para evitar y corregir errores

- **Principio 4: Robusto**
  - Compatibilidad con tecnologías asistivas actuales y futuras

#### Atributos ARIA Avanzados
```html
<!-- Navegación por breadcrumbs -->
<nav aria-label="Breadcrumb">
  <ol class="breadcrumb">
    <li><a href="/">Inicio</a></li>
    <li><a href="/productos">Productos</a></li>
    <li aria-current="page">Categoría Actual</li>
  </ol>
</nav>

<!-- Contenido colapsable -->
<button aria-expanded="false" aria-controls="contenido-colapsable">
  Mostrar más información
</button>
<div id="contenido-colapsable" aria-hidden="true">
  Contenido oculto...
</div>

<!-- Formulario con validación -->
<label for="email">Email:</label>
<input type="email" id="email" 
       aria-describedby="email-error email-help"
       aria-invalid="false"
       aria-required="true">
<div id="email-error" role="alert" aria-live="polite"></div>
<div id="email-help">Ingresa tu dirección de email válida</div>
```

#### Skip Links y Navegación
```html
<!-- Skip links para navegación rápida -->
<a href="#main-content" class="skip-link">
  Saltar al contenido principal
</a>
<a href="#navigation" class="skip-link">
  Saltar a la navegación
</a>

<!-- Navegación principal con roles -->
<nav role="navigation" aria-label="Navegación principal">
  <ul>
    <li><a href="/" aria-current="page">Inicio</a></li>
    <li><a href="/servicios">Servicios</a></li>
    <li><a href="/contacto">Contacto</a></li>
  </ul>
</nav>
```

### 2. SEO On-Page Avanzado

#### Meta Tags Esenciales
```html
<head>
  <!-- Meta tags básicos -->
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Descripción única y atractiva de la página (150-160 caracteres)">
  <meta name="keywords" content="palabra clave 1, palabra clave 2, palabra clave 3">
  <meta name="author" content="Nombre del Autor">
  <meta name="robots" content="index, follow">
  
  <!-- Meta tags de idioma -->
  <meta name="language" content="es">
  <meta http-equiv="content-language" content="es">
  
  <!-- Meta tags de geolocalización -->
  <meta name="geo.region" content="ES">
  <meta name="geo.placename" content="Madrid">
  <meta name="geo.position" content="40.4168;-3.7038">
  
  <!-- Meta tags de copyright -->
  <meta name="copyright" content="Nombre de la Empresa">
  <meta name="rights" content="Todos los derechos reservados">
</head>
```

#### Open Graph para Redes Sociales
```html
<!-- Open Graph para Facebook y LinkedIn -->
<meta property="og:title" content="Título de la página">
<meta property="og:description" content="Descripción para redes sociales">
<meta property="og:image" content="https://ejemplo.com/imagen.jpg">
<meta property="og:url" content="https://ejemplo.com/pagina">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Nombre del Sitio">
<meta property="og:locale" content="es_ES">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:site" content="@usuario">
<meta name="twitter:creator" content="@autor">
<meta name="twitter:title" content="Título para Twitter">
<meta name="twitter:description" content="Descripción para Twitter">
<meta name="twitter:image" content="https://ejemplo.com/imagen-twitter.jpg">
```

#### Estructura de Datos Schema.org
```html
<!-- Información de la organización -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Nombre de la Empresa",
  "url": "https://ejemplo.com",
  "logo": "https://ejemplo.com/logo.png",
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+34-123-456-789",
    "contactType": "customer service",
    "areaServed": "ES",
    "availableLanguage": "Spanish"
  },
  "sameAs": [
    "https://www.facebook.com/empresa",
    "https://twitter.com/empresa",
    "https://www.linkedin.com/company/empresa"
  ]
}
</script>

<!-- Información del artículo -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Título del artículo",
  "author": {
    "@type": "Person",
    "name": "Nombre del Autor"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Nombre del Sitio",
    "logo": {
      "@type": "ImageObject",
      "url": "https://ejemplo.com/logo.png"
    }
  },
  "datePublished": "2024-01-15",
  "dateModified": "2024-01-20",
  "image": "https://ejemplo.com/imagen-articulo.jpg",
  "description": "Descripción del artículo"
}
</script>

<!-- Información del producto -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Nombre del Producto",
  "description": "Descripción del producto",
  "brand": {
    "@type": "Brand",
    "name": "Marca del Producto"
  },
  "offers": {
    "@type": "Offer",
    "price": "99.99",
    "priceCurrency": "EUR",
    "availability": "https://schema.org/InStock"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.5",
    "reviewCount": "150"
  }
}
</script>
```

### 3. Optimización para Motores de Búsqueda

#### Estructura de URLs SEO-friendly
```html
<!-- URLs semánticas y descriptivas -->
<a href="/productos/electronica/smartphones/samsung-galaxy-s24">
  Samsung Galaxy S24
</a>

<!-- URLs con parámetros limpios -->
<a href="/categoria/tecnologia?orden=precio-asc&marca=samsung">
  Tecnología Samsung por precio
</a>
```

#### Sitemap XML
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://ejemplo.com/</loc>
    <lastmod>2024-01-20</lastmod>
    <changefreq>daily</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://ejemplo.com/productos</loc>
    <lastmod>2024-01-19</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://ejemplo.com/contacto</loc>
    <lastmod>2024-01-15</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.6</priority>
  </url>
</urlset>
```

#### Robots.txt
```txt
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /private/
Disallow: /temp/
Disallow: /*.pdf$

Sitemap: https://ejemplo.com/sitemap.xml
```

### 4. Accesibilidad de Contenido

#### Imágenes y Multimedia
```html
<!-- Imágenes con descripción detallada -->
<img src="grafico-ventas.jpg" 
     alt="Gráfico de barras mostrando las ventas mensuales de 2024. Enero: 15,000€, Febrero: 18,500€, Marzo: 22,000€"
     longdesc="grafico-ventas-detalle.html">

<!-- Imágenes decorativas -->
<img src="separador.jpg" alt="" role="presentation">

<!-- Contenido multimedia accesible -->
<video controls>
  <source src="video.mp4" type="video/mp4">
  <source src="video.webm" type="video/webm">
  <track kind="subtitles" src="subtitulos-es.vtt" srclang="es" label="Español">
  <track kind="descriptions" src="descripcion-es.vtt" srclang="es" label="Descripción en español">
  Tu navegador no soporta el elemento video.
</video>
```

#### Formularios Accesibles
```html
<!-- Formulario con validación y mensajes de error -->
<form>
  <fieldset>
    <legend>Información Personal</legend>
    
    <div class="form-group">
      <label for="nombre">Nombre completo: <span aria-label="requerido">*</span></label>
      <input type="text" id="nombre" name="nombre" 
             required aria-required="true"
             aria-describedby="nombre-error">
      <div id="nombre-error" class="error-message" role="alert" aria-live="polite"></div>
    </div>
    
    <div class="form-group">
      <label for="email">Email: <span aria-label="requerido">*</span></label>
      <input type="email" id="email" name="email" 
             required aria-required="true"
             aria-describedby="email-error email-help">
      <div id="email-error" class="error-message" role="alert" aria-live="polite"></div>
      <div id="email-help" class="help-text">Formato: usuario@dominio.com</div>
    </div>
    
    <div class="form-group">
      <label for="telefono">Teléfono:</label>
      <input type="tel" id="telefono" name="telefono"
             pattern="[0-9]{9}"
             aria-describedby="telefono-help">
      <div id="telefono-help" class="help-text">Formato: 9 dígitos</div>
    </div>
  </fieldset>
  
  <button type="submit" aria-describedby="submit-help">
    Enviar formulario
  </button>
  <div id="submit-help">Al hacer clic se enviará tu información</div>
</form>
```

## Ejercicios Prácticos

### Ejercicio 1: Implementar Skip Links
Crea una página web con múltiples secciones y implementa skip links para mejorar la navegación por teclado.

**Requisitos:**
- Mínimo 3 skip links
- Estilos CSS para hacerlos visibles al enfocarlos
- Navegación completa por teclado

### Ejercicio 2: Formulario Accesible Completo
Desarrolla un formulario de contacto completamente accesible con validación en tiempo real.

**Requisitos:**
- Labels asociados correctamente
- Mensajes de error accesibles
- Validación con ARIA
- Navegación por teclado fluida

### Ejercicio 3: Implementar Schema.org
Crea una página de producto con microdatos Schema.org completos.

**Requisitos:**
- Información del producto
- Información de la organización
- Breadcrumbs estructurados
- Reseñas y calificaciones

### Ejercicio 4: Meta Tags para Redes Sociales
Optimiza una página web para compartir en redes sociales.

**Requisitos:**
- Open Graph completo
- Twitter Cards
- Imágenes optimizadas
- Meta tags de geolocalización

### Ejercicio 5: Sitemap XML y Robots.txt
Crea un sitemap XML y archivo robots.txt para un sitio web ficticio.

**Requisitos:**
- Sitemap con al menos 10 URLs
- Prioridades y frecuencias de cambio apropiadas
- Robots.txt con reglas de exclusión lógicas

### Ejercicio 6: Página con Navegación ARIA
Desarrolla una página con navegación compleja usando atributos ARIA avanzados.

**Requisitos:**
- Menú desplegable accesible
- Breadcrumbs con ARIA
- Contenido colapsable
- Indicadores de estado

### Ejercicio 7: Optimización SEO On-Page
Optimiza una página web existente para SEO.

**Requisitos:**
- Meta tags optimizados
- Estructura de encabezados correcta
- URLs amigables
- Contenido estructurado

### Ejercicio 8: Accesibilidad de Imágenes
Crea una galería de imágenes completamente accesible.

**Requisitos:**
- Alt text descriptivo
- Longdesc para imágenes complejas
- Navegación por teclado
- Descripciones para lectores de pantalla

### Ejercicio 9: Formulario de Búsqueda Accesible
Implementa un formulario de búsqueda con funcionalidades avanzadas de accesibilidad.

**Requisitos:**
- Autocompletado accesible
- Sugerencias de búsqueda
- Historial de búsquedas
- Filtros avanzados

### Ejercicio 10: Página de Error 404 Accesible
Crea una página de error 404 que sea útil y accesible.

**Requisitos:**
- Mensaje claro del error
- Opciones de navegación
- Búsqueda integrada
- Enlaces útiles

## Proyecto Integrador: Sitio Web Corporativo Accesible

### Descripción
Crea un sitio web corporativo completo que cumpla con todos los estándares de accesibilidad WCAG 2.1 AA y esté optimizado para SEO.

### Características del Proyecto
- **Página de inicio** con hero section y llamadas a la acción
- **Página de servicios** con catálogo de productos
- **Página de contacto** con formulario accesible
- **Blog** con artículos optimizados para SEO
- **Página "Acerca de"** con información de la empresa

### Requisitos Técnicos
- HTML5 semántico completo
- Meta tags optimizados para SEO
- Open Graph y Twitter Cards
- Microdatos Schema.org
- Skip links y navegación accesible
- Formularios con validación ARIA
- Sitemap XML y robots.txt
- Contraste de color adecuado
- Navegación por teclado completa

### Criterios de Evaluación
- Cumplimiento WCAG 2.1 AA (90%+)
- Puntuación SEO de 90+ en herramientas de análisis
- Navegación fluida por teclado
- Contenido accesible para lectores de pantalla
- Meta tags completos y optimizados
- Estructura de datos implementada correctamente

## Autoevaluación

### Cuestionario de Repaso
1. ¿Cuáles son los cuatro principios de WCAG 2.1?
2. ¿Qué atributos ARIA se usan para formularios accesibles?
3. ¿Cómo se implementan los microdatos Schema.org?
4. ¿Qué meta tags son esenciales para Open Graph?
5. ¿Cómo se crea un sitemap XML válido?

### Conceptos Clave a Recordar
- **WCAG 2.1**: Estándar internacional de accesibilidad web
- **ARIA**: Atributos para mejorar la accesibilidad
- **Schema.org**: Vocabulario para datos estructurados
- **Open Graph**: Protocolo para redes sociales
- **SEO On-Page**: Optimización interna del sitio web

## Siguiente Nivel

En el siguiente nivel (Mid Level 3) aprenderemos sobre:
- **Integración con CSS y JavaScript**
- **Manipulación del DOM**
- **Eventos y interactividad**
- **Validación de formularios avanzada**
- **Accesibilidad dinámica**

## Recursos Adicionales

### Documentación Oficial
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [Schema.org Documentation](https://schema.org/)
- [Open Graph Protocol](https://ogp.me/)
- [Google SEO Guide](https://developers.google.com/search/docs)

### Herramientas de Validación
- [WAVE Web Accessibility Evaluator](https://wave.webaim.org/)
- [Lighthouse Accessibility Audit](https://developers.google.com/web/tools/lighthouse)
- [Schema.org Validator](https://validator.schema.org/)
- [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/)
- [Twitter Card Validator](https://cards-dev.twitter.com/validator)

### Prácticas Recomendadas
- Testear con lectores de pantalla reales
- Validar con usuarios con discapacidades
- Usar herramientas automatizadas de accesibilidad
- Implementar testing de accesibilidad en CI/CD
- Mantener documentación de accesibilidad actualizada

## Checklist de Competencias

- [ ] Implementar skip links y navegación accesible
- [ ] Crear formularios con validación ARIA
- [ ] Aplicar atributos ARIA avanzados
- [ ] Implementar microdatos Schema.org
- [ ] Crear meta tags para redes sociales
- [ ] Optimizar contenido para SEO
- [ ] Generar sitemap XML y robots.txt
- [ ] Aplicar estándares WCAG 2.1 AA
- [ ] Crear contenido multimedia accesible
- [ ] Implementar navegación por teclado completa
- [ ] Validar accesibilidad con herramientas automáticas
- [ ] Optimizar para motores de búsqueda
- [ ] Crear estructura de datos estructurados
- [ ] Implementar breadcrumbs accesibles
- [ ] Aplicar técnicas de SEO on-page

---

**Tiempo estimado de estudio:** 20-25 horas  
**Nivel de dificultad:** Intermedio  
**Prerrequisitos:** Mid Level 1 completado
