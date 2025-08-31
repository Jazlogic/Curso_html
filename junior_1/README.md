# 🎯 Junior Level 1: Fundamentos Básicos de HTML

## 🧭 Navegación del Curso

**← Anterior**: [Inicio del Curso](../README.md)  
**Siguiente →**: [Junior Level 2: Elementos Semánticos](../junior_2/README.md)

---

## 📚 Descripción

En este nivel aprenderás los conceptos más fundamentales de HTML: estructura básica, elementos principales, encabezados, párrafos, enlaces e imágenes.

## 🎯 Objetivos de Aprendizaje

- Entender qué es HTML y su importancia en la web
- Crear tu primera página web "Hello World"
- Declarar y usar elementos HTML básicos
- Conocer la estructura HTML5 correcta
- Usar encabezados, párrafos, enlaces e imágenes
- Entender los atributos HTML básicos

## 📖 Contenido Teórico

### 1. ¿Qué es HTML?

HTML (HyperText Markup Language) es el lenguaje de marcado estándar para crear páginas web. Es la base fundamental de toda la web.

**Características principales:**
- **Lenguaje de marcado**: Define la estructura del contenido
- **No es un lenguaje de programación**: No tiene lógica ni algoritmos
- **Estándar web**: Definido por el W3C (World Wide Web Consortium)
- **Semántico**: Los elementos tienen significado y propósito

### 2. Estructura Básica de un Documento HTML

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Primera Página</title>
</head>
<body>
    <h1>¡Hola Mundo!</h1>
    <p>Esta es mi primera página web.</p>
</body>
</html>
```

**Explicación de cada parte:**
- `<!DOCTYPE html>`: Declara que es un documento HTML5
- `<html lang="es">`: Elemento raíz con idioma español
- `<head>`: Contiene metadatos y configuración
- `<meta charset="UTF-8">`: Codificación de caracteres
- `<meta name="viewport">`: Configuración para dispositivos móviles
- `<title>`: Título de la página (aparece en la pestaña del navegador)
- `<body>`: Contenido visible de la página

### 3. Elementos Básicos

#### Encabezados (h1-h6)
Los encabezados definen la jerarquía del contenido:

```html
<h1>Encabezado Principal</h1>
<h2>Subencabezado</h2>
<h3>Sub-subencabezado</h3>
<h4>Encabezado de nivel 4</h4>
<h5>Encabezado de nivel 5</h5>
<h6>Encabezado de nivel 6</h6>
```

**Reglas importantes:**
- Solo debe haber un `<h1>` por página
- Los encabezados deben seguir una jerarquía lógica
- No saltar niveles (ej: h1 → h3)

#### Párrafos
Los párrafos contienen texto del cuerpo:

```html
<p>Este es un párrafo de texto.</p>
<p>Este es otro párrafo separado.</p>
```

#### Enlaces
Los enlaces permiten navegar entre páginas:

```html
<!-- Enlace externo -->
<a href="https://www.google.com">Ir a Google</a>

<!-- Enlace interno -->
<a href="pagina2.html">Ir a Página 2</a>

<!-- Enlace con atributo target -->
<a href="https://www.ejemplo.com" target="_blank">Abrir en nueva pestaña</a>
```

**Atributos importantes:**
- `href`: URL de destino
- `target="_blank"`: Abre en nueva pestaña
- `title`: Información adicional al hacer hover

#### Imágenes
Las imágenes se insertan con el elemento `<img>`:

```html
<!-- Imagen básica -->
<img src="imagen.jpg" alt="Descripción de la imagen">

<!-- Imagen con dimensiones -->
<img src="imagen.jpg" alt="Descripción" width="300" height="200">

<!-- Imagen responsiva -->
<img src="imagen.jpg" alt="Descripción" style="max-width: 100%; height: auto;">
```

**Atributos obligatorios:**
- `src`: Ruta de la imagen
- `alt`: Texto alternativo para accesibilidad

### 4. Atributos Importantes

#### Atributos Globales
- `id`: Identificador único en la página
- `class`: Clase para estilos CSS
- `style`: Estilos en línea (no recomendado para producción)
- `title`: Información adicional al hacer hover

#### Atributos Específicos
- `lang`: Idioma del elemento
- `dir`: Dirección del texto (ltr, rtl)
- `tabindex`: Orden de navegación por teclado

### 5. Comentarios HTML
Los comentarios no se muestran en la página:

```html
<!-- Este es un comentario HTML -->
<!-- Los comentarios son útiles para explicar el código -->
```

---

## 🎯 EJERCICIOS PRÁCTICOS

### Ejercicio 1: Mi Primera Página Web
**Objetivo**: Crear una página web básica con información personal.

**Requisitos**:
- Usar la estructura HTML5 correcta
- Incluir tu nombre como título principal
- Agregar 3 párrafos sobre ti
- Incluir un enlace a tu red social favorita
- Agregar una imagen (puede ser un placeholder)

**Código de ejemplo**:
```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Página Personal</title>
</head>
<body>
    <h1>Juan Pérez</h1>
    <p>Soy un desarrollador web apasionado por crear experiencias digitales únicas.</p>
    <p>Me encanta aprender nuevas tecnologías y resolver problemas complejos.</p>
    <p>En mi tiempo libre disfruto de la música y los videojuegos.</p>
    
    <a href="https://linkedin.com/in/juanperez">Mi LinkedIn</a>
    <img src="https://via.placeholder.com/200x200" alt="Mi foto de perfil">
</body>
</html>
```

### Ejercicio 2: Página de Recetas
**Objetivo**: Crear una página web para una receta de cocina.

**Requisitos**:
- Título de la receta
- Lista de ingredientes
- Pasos numerados
- Tiempo de preparación
- Dificultad

### Ejercicio 3: Galería de Fotos
**Objetivo**: Crear una galería simple con 6 imágenes.

**Requisitos**:
- Título de la galería
- 6 imágenes con descripciones
- Organizar en filas de 3

### Ejercicio 4: Formulario de Contacto
**Objetivo**: Crear un formulario básico de contacto.

**Requisitos**:
- Campo de nombre
- Campo de email
- Campo de mensaje
- Botón de envío

### Ejercicio 5: Página de Noticias
**Objetivo**: Crear una página de noticias con múltiples artículos.

**Requisitos**:
- Encabezado principal
- 3 artículos de noticias
- Cada artículo debe tener título, fecha y contenido

### Ejercicio 6: Lista de Tareas
**Objetivo**: Crear una lista de tareas diarias.

**Requisitos**:
- Título "Mis Tareas del Día"
- Lista ordenada de 5 tareas
- Cada tarea debe tener prioridad (alta, media, baja)

### Ejercicio 7: Página de Productos
**Objetivo**: Crear una página de catálogo de productos.

**Requisitos**:
- Título del catálogo
- 4 productos con nombres, precios e imágenes
- Organizar en una cuadrícula 2x2

### Ejercicio 8: Biografía de Personaje Famoso
**Objetivo**: Crear una página biográfica.

**Requisitos**:
- Nombre y foto del personaje
- Fecha de nacimiento y muerte
- Biografía en párrafos
- Lista de logros importantes

### Ejercicio 9: Horario de Clases
**Objetivo**: Crear un horario semanal de clases.

**Requisitos**:
- Días de la semana como encabezados
- Horarios de clase
- Nombres de las materias
- Usar tablas HTML

### Ejercicio 10: Página de Eventos
**Objetivo**: Crear una página de eventos próximos.

**Requisitos**:
- Título "Próximos Eventos"
- 3 eventos con fechas, lugares y descripciones
- Enlaces a más información
- Botones de registro

---

## 🎯 PROYECTO INTEGRADOR: Página Personal

**Descripción**: Crea una página web personal completa que incluya todos los elementos aprendidos.

**Requisitos del Proyecto**:
1. **Estructura HTML5 correcta** con todos los meta tags necesarios
2. **Sección de presentación** con tu nombre, foto y descripción
3. **Sección de habilidades** con lista de tus competencias
4. **Sección de proyectos** con enlaces a trabajos realizados
5. **Sección de contacto** con formulario básico
6. **Navegación interna** entre secciones
7. **Enlaces externos** a redes sociales profesionales
8. **Imágenes optimizadas** con textos alternativos
9. **Estructura semántica** usando encabezados apropiados
10. **Validación HTML** sin errores

**Criterios de Evaluación**:
- ✅ Estructura HTML5 correcta
- ✅ Uso apropiado de encabezados
- ✅ Enlaces funcionales
- ✅ Imágenes con alt text
- ✅ Formulario básico
- ✅ Navegación interna
- ✅ Código limpio y comentado
- ✅ Página funcional en navegador

---

## 🧠 Quiz de Autoevaluación

### Pregunta 1
¿Cuál es la diferencia entre `<h1>` y `<h6>`?
- [ ] No hay diferencia
- [ ] `<h1>` es más grande que `<h6>`
- [ ] `<h1>` es para títulos principales, `<h6>` para subtítulos menores
- [ ] `<h1>` es obligatorio, `<h6>` es opcional

### Pregunta 2
¿Qué atributo es obligatorio en el elemento `<img>`?
- [ ] `width`
- [ ] `height`
- [ ] `src` y `alt`
- [ ] `style`

### Pregunta 3
¿Cuál es la estructura correcta de un enlace HTML?
- [ ] `<link href="url">texto</link>`
- [ ] `<a href="url">texto</a>`
- [ ] `<href="url">texto</href>`
- [ ] `<url>texto</url>`

### Pregunta 4
¿Qué significa HTML?
- [ ] HyperText Markup Language
- [ ] High Tech Modern Language
- [ ] Hyper Transfer Markup Language
- [ ] Home Tool Markup Language

### Pregunta 5
¿Cuál es el elemento raíz de un documento HTML?
- [ ] `<head>`
- [ ] `<body>`
- [ ] `<html>`
- [ ] `<DOCTYPE>`

---

## 📚 CONCEPTOS CLAVE A RECORDAR

1. **HTML es un lenguaje de marcado, no de programación**
2. **Siempre usar la estructura HTML5 correcta**
3. **Los elementos deben estar correctamente anidados**
4. **Usar atributos alt en imágenes para accesibilidad**
5. **El HTML define la estructura, no el diseño**
6. **Los encabezados deben seguir una jerarquía lógica**
7. **Los enlaces deben ser descriptivos y funcionales**
8. **Comentar el código para mejor mantenimiento**

## 🚀 PRÓXIMO NIVEL

En el siguiente nivel (Junior Level 2) aprenderemos sobre:
- Elementos semánticos (header, nav, main, article, section, aside, footer)
- Listas HTML (ordenadas, no ordenadas, de definición)
- Tablas HTML con estructura avanzada
- Mejores prácticas de estructuración

---

## 📚 RECURSOS ADICIONALES

### Documentación Oficial
- [MDN Web Docs - HTML](https://developer.mozilla.org/es/docs/Web/HTML)
- [W3Schools HTML Tutorial](https://www.w3schools.com/html/)
- [HTML Validator](https://validator.w3.org/)

### Herramientas de Desarrollo
- [Visual Studio Code](https://code.visualstudio.com/)
- [Live Server Extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)
- [HTML CSS Support](https://marketplace.visualstudio.com/items?itemName=ecmel.vscode-html-css-support)

### Práctica Online
- [CodePen](https://codepen.io/)
- [JSFiddle](https://jsfiddle.net/)
- [Replit](https://replit.com/)

---

## 🎯 Checklist de Competencias

### ✅ Al finalizar este nivel podrás:
- [ ] Crear documentos HTML5 válidos
- [ ] Usar encabezados apropiadamente
- [ ] Insertar imágenes con atributos correctos
- [ ] Crear enlaces internos y externos
- [ ] Estructurar contenido con párrafos
- [ ] Usar atributos HTML básicos
- [ ] Comentar código HTML
- [ ] Validar código HTML
- [ ] Crear páginas web funcionales
- [ ] Entender la estructura HTML5

**¡Felicidades! Has completado el nivel básico de HTML. Estás listo para continuar con elementos más avanzados.** 🎉
