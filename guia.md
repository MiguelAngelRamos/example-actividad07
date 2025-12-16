# 📱 Guía Completa de Media Queries en CSS

## 📋 Índice
1. [¿Qué son los Media Queries?](#qué-son-los-media-queries)
2. [Sintaxis Básica](#sintaxis-básica)
3. [Breakpoints Comunes](#breakpoints-comunes)
4. [Ejemplos Prácticos](#ejemplos-prácticos)
5. [Mejores Prácticas](#mejores-prácticas)

---

## ¿Qué son los Media Queries?

Los **Media Queries** son una característica de CSS3 que permite aplicar estilos diferentes según las características del dispositivo que está visualizando la página web, como el ancho de la pantalla, la orientación, la resolución, etc.

### ¿Para qué sirven?

- 📱 Crear diseños **responsivos** que se adapten a móviles, tablets y computadoras
- 🎨 Cambiar colores, tamaños y diseños según el dispositivo
- ✨ Mejorar la experiencia del usuario en todos los dispositivos
- 📐 Reorganizar contenido para optimizar el espacio disponible

---

## Sintaxis Básica

### Estructura General

```css
@media tipo-medio and (condición) {
    /* Reglas CSS que se aplican cuando se cumple la condición */
}
```

### Componentes

1. **`@media`**: Palabra clave que inicia el media query
2. **`tipo-medio`**: Especifica el tipo de dispositivo (screen, print, all, etc.)
3. **`and`**: Operador lógico para combinar condiciones
4. **`(condición)`**: La característica que se evalúa

### Ejemplo Básico

```css
/* Estilos normales para todas las pantallas */
body {
    background-color: white;
    font-size: 16px;
}

/* Estilos que se aplican SOLO en pantallas menores a 768px */
@media screen and (max-width: 768px) {
    body {
        background-color: lightblue;
        font-size: 14px;
    }
}
```

---

## Tipos de Media

### `screen`
Para dispositivos con pantalla (computadoras, tablets, móviles)

```css
@media screen and (max-width: 768px) {
    /* Estilos para pantallas pequeñas */
}
```

### `print`
Para impresoras y vista de impresión

```css
@media print {
    /* Ocultar elementos al imprimir */
    .no-print {
        display: none;
    }
}
```

### `all`
Para todos los dispositivos (valor por defecto)

```css
@media all and (max-width: 768px) {
    /* Estilos para todos los dispositivos pequeños */
}
```

---

## Características Principales

### 1. `max-width` (Ancho Máximo)

Aplica estilos cuando la pantalla es **menor o igual** al valor especificado.

```css
/* Se aplica en pantallas de 768px o menos */
@media (max-width: 768px) {
    .container {
        width: 100%;
        padding: 10px;
    }
}
```

**Uso común**: Diseño **Desktop First** (diseñas primero para pantallas grandes)

### 2. `min-width` (Ancho Mínimo)

Aplica estilos cuando la pantalla es **mayor o igual** al valor especificado.

```css
/* Se aplica en pantallas de 768px o más */
@media (min-width: 768px) {
    .container {
        width: 750px;
        margin: 0 auto;
    }
}
```

**Uso común**: Diseño **Mobile First** (diseñas primero para móviles)

### 3. Rangos de Ancho

Combinar `min-width` y `max-width` para rangos específicos.

```css
/* Se aplica SOLO entre 768px y 1024px (tablets) */
@media (min-width: 768px) and (max-width: 1024px) {
    .container {
        width: 720px;
    }
}
```

### 4. `orientation` (Orientación)

```css
/* Modo vertical (portrait) */
@media (orientation: portrait) {
    .image {
        width: 100%;
    }
}

/* Modo horizontal (landscape) */
@media (orientation: landscape) {
    .image {
        width: 50%;
    }
}
```

---

## Breakpoints Comunes

Los **breakpoints** son los puntos donde el diseño cambia para adaptarse a diferentes tamaños de pantalla.

### Breakpoints Estándar

```css
/* Móviles pequeños */
@media (max-width: 480px) {
    /* Estilos para móviles muy pequeños */
}

/* Móviles */
@media (max-width: 768px) {
    /* Estilos para móviles y tablets pequeñas */
}

/* Tablets */
@media (max-width: 1024px) {
    /* Estilos para tablets */
}

/* Desktop pequeño */
@media (max-width: 1280px) {
    /* Estilos para pantallas medianas */
}

/* Desktop grande */
@media (min-width: 1281px) {
    /* Estilos para pantallas grandes */
}
```

### Tabla de Referencia

| Dispositivo | Ancho | Breakpoint |
|------------|-------|------------|
| 📱 Móvil pequeño | < 480px | `max-width: 480px` |
| 📱 Móvil | < 768px | `max-width: 768px` |
| 📱 Tablet | 768px - 1024px | `min-width: 768px` and `max-width: 1024px` |
| 💻 Desktop | 1024px - 1280px | `min-width: 1024px` |
| 🖥️ Desktop grande | > 1280px | `min-width: 1280px` |

---

## Ejemplos Prácticos

### Ejemplo 1: Cambiar Colores

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ejemplo 1 - Colores</title>
    <style>
        body {
            background-color: lightblue;
            color: black;
            padding: 20px;
            font-family: Arial, sans-serif;
        }
        
        h1 {
            font-size: 2rem;
        }
        
        /* MEDIA QUERY: Pantallas pequeñas */
        @media (max-width: 768px) {
            body {
                background-color: lightgreen;
                color: darkgreen;
            }
            
            h1 {
                font-size: 1.5rem;
            }
        }
    </style>
</head>
<body>
    <h1>Redimensiona tu navegador</h1>
    <p>El color de fondo cambia según el tamaño de pantalla</p>
</body>
</html>
```

**Resultado**:
- 🖥️ Pantalla grande: Fondo azul claro
- 📱 Pantalla pequeña (< 768px): Fondo verde claro

---

### Ejemplo 2: Layout de Columnas Responsivo

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ejemplo 2 - Grid Responsivo</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
        }
        
        .container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
        }
        
        .card {
            background-color: #f0f0f0;
            padding: 20px;
            border-radius: 8px;
            text-align: center;
        }
        
        /* MEDIA QUERY: Tablets */
        @media (max-width: 1024px) {
            .container {
                grid-template-columns: repeat(2, 1fr);
            }
        }
        
        /* MEDIA QUERY: Móviles */
        @media (max-width: 768px) {
            .container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <h1>Grid Responsivo</h1>
    <div class="container">
        <div class="card">Card 1</div>
        <div class="card">Card 2</div>
        <div class="card">Card 3</div>
        <div class="card">Card 4</div>
        <div class="card">Card 5</div>
        <div class="card">Card 6</div>
    </div>
</body>
</html>
```

**Resultado**:
- 🖥️ Desktop: 3 columnas
- 📱 Tablet: 2 columnas
- 📱 Móvil: 1 columna

---

### Ejemplo 3: Menú de Navegación Responsivo

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ejemplo 3 - Menú Responsivo</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        nav {
            background-color: #333;
            padding: 15px;
        }
        
        .nav-menu {
            list-style: none;
            display: flex;
            gap: 20px;
            justify-content: center;
        }
        
        .nav-menu a {
            color: white;
            text-decoration: none;
            font-size: 1.1rem;
        }
        
        /* MEDIA QUERY: Móviles */
        @media (max-width: 768px) {
            .nav-menu {
                flex-direction: column;
                align-items: center;
                gap: 10px;
            }
            
            .nav-menu a {
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>
    <nav>
        <ul class="nav-menu">
            <li><a href="#home">Inicio</a></li>
            <li><a href="#about">Acerca de</a></li>
            <li><a href="#services">Servicios</a></li>
            <li><a href="#contact">Contacto</a></li>
        </ul>
    </nav>
</body>
</html>
```

**Resultado**:
- 🖥️ Desktop: Menú horizontal
- 📱 Móvil: Menú vertical

---

### Ejemplo 4: Imágenes Responsivas

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ejemplo 4 - Imágenes</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
        }
        
        .image-container {
            max-width: 1000px;
            margin: 0 auto;
        }
        
        img {
            width: 100%;
            height: auto;
            border-radius: 10px;
        }
        
        .caption {
            text-align: center;
            margin-top: 10px;
            font-size: 1.2rem;
        }
        
        /* MEDIA QUERY: Móviles */
        @media (max-width: 768px) {
            body {
                padding: 10px;
            }
            
            .caption {
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>
    <div class="image-container">
        <img src="https://picsum.photos/1000/600" alt="Imagen de ejemplo">
        <p class="caption">Esta imagen se adapta al tamaño de pantalla</p>
    </div>
</body>
</html>
```

---

### Ejemplo 5: Tipografía Responsiva

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ejemplo 5 - Tipografía</title>
    <style>
        body {
            font-family: Georgia, serif;
            padding: 30px;
            line-height: 1.6;
        }
        
        h1 {
            font-size: 3rem;
            color: #2c3e50;
        }
        
        h2 {
            font-size: 2rem;
            color: #34495e;
        }
        
        p {
            font-size: 1.2rem;
            color: #555;
        }
        
        /* MEDIA QUERY: Tablets */
        @media (max-width: 1024px) {
            h1 { font-size: 2.5rem; }
            h2 { font-size: 1.8rem; }
            p { font-size: 1.1rem; }
        }
        
        /* MEDIA QUERY: Móviles */
        @media (max-width: 768px) {
            body {
                padding: 15px;
            }
            
            h1 { font-size: 2rem; }
            h2 { font-size: 1.5rem; }
            p { font-size: 1rem; }
        }
        
        /* MEDIA QUERY: Móviles pequeños */
        @media (max-width: 480px) {
            h1 { font-size: 1.6rem; }
            h2 { font-size: 1.3rem; }
            p { font-size: 0.95rem; }
        }
    </style>
</head>
<body>
    <h1>Título Principal</h1>
    <h2>Subtítulo</h2>
    <p>
        Este es un ejemplo de tipografía responsiva. Los tamaños de texto
        se ajustan automáticamente según el tamaño de la pantalla para
        garantizar una lectura cómoda en todos los dispositivos.
    </p>
</body>
</html>
```

---

## Operadores Lógicos

### `and` - Y lógico

Todas las condiciones deben cumplirse.

```css
/* Pantallas entre 768px y 1024px */
@media (min-width: 768px) and (max-width: 1024px) {
    .container {
        width: 750px;
    }
}
```

### `,` (coma) - O lógico

Al menos una condición debe cumplirse.

```css
/* Pantallas muy pequeñas O muy grandes */
@media (max-width: 480px), (min-width: 1920px) {
    body {
        font-size: 16px;
    }
}
```

### `not` - Negación

Invierte la condición.

```css
/* Aplica a todos EXCEPTO pantallas */
@media not screen {
    body {
        color: black;
    }
}
```

---

## Mejores Prácticas

### 1. 📱 Mobile First

Diseña primero para móviles y luego expande para pantallas grandes usando `min-width`.

```css
/* Estilos base para móviles */
.container {
    width: 100%;
    padding: 10px;
}

/* Expandir para tablets */
@media (min-width: 768px) {
    .container {
        width: 750px;
        padding: 20px;
    }
}

/* Expandir para desktop */
@media (min-width: 1024px) {
    .container {
        width: 1000px;
        padding: 30px;
    }
}
```

### 2. 🎯 Usa Breakpoints Comunes

Mantén consistencia usando breakpoints estándar:
- 480px (móviles pequeños)
- 768px (tablets)
- 1024px (desktop)
- 1280px (desktop grande)

### 3. 📏 Usa Unidades Relativas

Prefiere `rem`, `em`, `%` sobre píxeles fijos.

```css
/* ✅ BIEN - Unidades relativas */
h1 {
    font-size: 2rem;
}

@media (max-width: 768px) {
    h1 {
        font-size: 1.5rem;
    }
}

/* ❌ EVITAR - Píxeles fijos */
h1 {
    font-size: 32px;
}
```

### 4. 🧪 Prueba en Dispositivos Reales

No confíes solo en el simulador del navegador. Prueba en:
- Móviles reales
- Tablets
- Diferentes navegadores

### 5. 📱 Viewport Meta Tag

**Siempre** incluye esta etiqueta en el `<head>`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Sin esta etiqueta, los media queries no funcionarán correctamente en móviles.

### 6. 🎨 Mantén la Simplicidad

No sobrecargues con demasiados breakpoints. 2-3 breakpoints son suficientes para la mayoría de proyectos.

---

## Ejemplo Completo: Página Responsiva

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Página Responsiva Completa</title>
    <style>
        /* === ESTILOS BASE === */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            color: #333;
        }
        
        /* Header */
        header {
            background-color: #3498db;
            color: white;
            padding: 20px;
            text-align: center;
        }
        
        h1 {
            font-size: 2.5rem;
        }
        
        /* Navegación */
        nav {
            background-color: #2c3e50;
            padding: 15px;
        }
        
        .nav-menu {
            list-style: none;
            display: flex;
            justify-content: center;
            gap: 30px;
        }
        
        .nav-menu a {
            color: white;
            text-decoration: none;
            font-size: 1.1rem;
        }
        
        /* Main Content */
        main {
            max-width: 1200px;
            margin: 30px auto;
            padding: 0 20px;
        }
        
        .grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin: 30px 0;
        }
        
        .card {
            background-color: #f8f9fa;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        
        .card h2 {
            color: #3498db;
            margin-bottom: 10px;
        }
        
        /* Footer */
        footer {
            background-color: #2c3e50;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }
        
        /* === MEDIA QUERIES === */
        
        /* Tablets */
        @media (max-width: 1024px) {
            .grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }
        
        /* Móviles */
        @media (max-width: 768px) {
            h1 {
                font-size: 2rem;
            }
            
            .nav-menu {
                flex-direction: column;
                align-items: center;
                gap: 10px;
            }
            
            .grid {
                grid-template-columns: 1fr;
            }
            
            main {
                padding: 0 15px;
            }
        }
        
        /* Móviles pequeños */
        @media (max-width: 480px) {
            h1 {
                font-size: 1.6rem;
            }
            
            header {
                padding: 15px;
            }
            
            .card {
                padding: 15px;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>Página Responsiva Completa</h1>
        <p>Redimensiona tu navegador para ver los cambios</p>
    </header>
    
    <nav>
        <ul class="nav-menu">
            <li><a href="#home">Inicio</a></li>
            <li><a href="#about">Acerca de</a></li>
            <li><a href="#services">Servicios</a></li>
            <li><a href="#contact">Contacto</a></li>
        </ul>
    </nav>
    
    <main>
        <section>
            <h2>Bienvenido</h2>
            <p>Esta página se adapta automáticamente a diferentes tamaños de pantalla usando media queries.</p>
        </section>
        
        <div class="grid">
            <div class="card">
                <h2>🎨 Diseño</h2>
                <p>Diseño moderno y atractivo que funciona en todos los dispositivos.</p>
            </div>
            <div class="card">
                <h2>📱 Responsivo</h2>
                <p>Se adapta perfectamente a móviles, tablets y computadoras.</p>
            </div>
            <div class="card">
                <h2>⚡ Rápido</h2>
                <p>Código optimizado para carga rápida y buen rendimiento.</p>
            </div>
        </div>
    </main>
    
    <footer>
        <p>&copy; 2025 - Ejemplo de Página Responsiva</p>
    </footer>
</body>
</html>
```

---

## 🔍 Herramientas de Prueba

### Herramientas de Desarrollador del Navegador

1. **Chrome/Edge**: Presiona `F12` → Click en icono de móvil 📱
2. **Firefox**: Presiona `F12` → Click en "Diseño Responsivo"
3. **Safari**: Menú Desarrollo → Entrar al modo de diseño responsivo

### Emuladores Online

- [Responsinator](https://www.responsinator.com/)
- [Responsive Design Checker](https://responsivedesignchecker.com/)
- [BrowserStack](https://www.browserstack.com/)

---

## 📚 Recursos Adicionales

- [MDN Web Docs - Media Queries](https://developer.mozilla.org/es/docs/Web/CSS/Media_Queries)
- [CSS-Tricks - Media Queries](https://css-tricks.com/a-complete-guide-to-css-media-queries/)
- [Can I Use - Compatibilidad](https://caniuse.com/?search=media%20queries)

---

## 🎯 Resumen

Los **Media Queries** son esenciales para crear sitios web modernos y responsivos. Recuerda:

1. ✅ Usa `@media` para aplicar estilos condicionales
2. ✅ `max-width` para diseño Desktop First
3. ✅ `min-width` para diseño Mobile First (recomendado)
4. ✅ Incluye `<meta name="viewport">` en tu HTML
5. ✅ Prueba en múltiples dispositivos
6. ✅ Mantén breakpoints simples y consistentes

---

**¡Felicidades! Ahora dominas los Media Queries en CSS.** 🎉
