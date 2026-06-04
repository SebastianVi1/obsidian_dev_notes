---
title: "Estructura Básica de un Documento HTML"
categoria: HTML
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [html, estructura, DOCTYPE, html, head, body]
---

# Estructura Básica de un Documento HTML

## ¿Qué es?

La estructura básica de un documento HTML es el esqueleto que todo archivo web debe tener para ser interpretado correctamente por el navegador. Comienza con la declaración `<!DOCTYPE html>`, que indica al navegador que el documento sigue el estándar HTML5 y evita que entre en modo "quirks" (compatibilidad con navegadores antiguos).

El elemento raíz `<html>` envuelve todo el contenido y suele incluir el atributo `lang` para declarar el idioma principal de la página, lo cual es esencial para lectores de pantalla y motores de búsqueda. Dentro de `<html>` encontramos dos secciones principales: `<head>` (metadatos, estilos, scripts) y `<body>` (contenido visible de la página).

Cada una de estas partes tiene un propósito específico y sigue una jerarquía bien definida que forma la base sobre la cual se construyen páginas accesibles y bien indexadas.

## Sintaxis

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Título de la página</title>
    <meta name="description" content="Descripción para motores de búsqueda">
    <link rel="stylesheet" href="estilos.css">
</head>
<body>
    <header>
        <h1>Mi Sitio Web</h1>
    </header>
    <main>
        <p>Contenido principal de la página.</p>
    </main>
    <footer>
        <p>&copy; 2026 Mi Sitio Web</p>
    </footer>
</body>
</html>
```

## Ejemplo práctico

Si creas un archivo `index.html` con el código anterior y lo abres en cualquier navegador, verás una página funcional con un encabezado, un párrafo principal y un pie de página. El `<title>` se muestra en la pestaña del navegador, y la etiqueta `<meta charset="UTF-8">` garantiza que los caracteres especiales como tildes y eñes se rendericen correctamente.

## Buenas prácticas

- Declarar siempre `<!DOCTYPE html>` en la primera línea del documento para activar el modo estándar.
- Incluir el atributo `lang` en `<html>` para mejorar la accesibilidad y el SEO.
- Especificar `<meta charset="UTF-8">` lo antes posible dentro de `<head>` para evitar problemas de codificación.
- Usar `<meta name="viewport">` para garantizar una experiencia responsiva en dispositivos móviles.

## Recursos
- [MDN - Estructura básica de un documento HTML](https://developer.mozilla.org/es/docs/Learn/HTML/Introduction_to_HTML/Document_and_website_structure)
- [MDN - Elemento html](https://developer.mozilla.org/es/docs/Web/HTML/Element/html)
- [MDN - El elemento head](https://developer.mozilla.org/es/docs/Web/HTML/Element/head)
- [MDN - El elemento body](https://developer.mozilla.org/es/docs/Web/HTML/Element/body)
