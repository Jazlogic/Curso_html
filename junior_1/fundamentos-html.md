# MÓDULO 1: FUNDAMENTOS DE HTML
## Nivel: Principiante

### ¿Qué es HTML?
HTML (HyperText Markup Language) es el lenguaje de marcado estándar para crear páginas web. Es la base fundamental de toda la web.

### Estructura Básica de un Documento HTML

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

### Elementos Básicos

#### 1. Encabezados (h1-h6)
```html
<h1>Encabezado Principal</h1>
<h2>Subencabezado</h2>
<h3>Sub-subencabezado</h3>
```

#### 2. Párrafos
```html
<p>Este es un párrafo de texto.</p>
<p>Este es otro párrafo separado.</p>
```

#### 3. Enlaces
```html
<a href="https://www.google.com">Ir a Google</a>
<a href="pagina2.html">Ir a Página 2</a>
```

#### 4. Imágenes
```html
<img src="imagen.jpg" alt="Descripción de la imagen">
```

### Atributos Importantes
- `id`: Identificador único
- `class`: Clase para estilos CSS
- `style`: Estilos en línea
- `title`: Información adicional al hacer hover

---

## EJERCICIOS PRÁCTICOS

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

## CONCEPTOS CLAVE A RECORDAR

1. **HTML es un lenguaje de marcado, no de programación**
2. **Siempre usar la estructura HTML5 correcta**
3. **Los elementos deben estar correctamente anidados**
4. **Usar atributos alt en imágenes para accesibilidad**
5. **El HTML define la estructura, no el diseño**

## PRÓXIMO MÓDULO
En el siguiente módulo aprenderemos sobre elementos semánticos, listas, tablas y formularios más avanzados.

---

## RECURSOS ADICIONALES
- [MDN Web Docs - HTML](https://developer.mozilla.org/es/docs/Web/HTML)
- [W3Schools HTML Tutorial](https://www.w3schools.com/html/)
- [HTML Validator](https://validator.w3.org/)
