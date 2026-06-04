---
title: "Open Graph y Twitter Cards"
categoria: HTML
subcategoria: SEO
nivel: intermedio
fecha: 2026-06-03
tags: [html, seo, open-graph, twitter-cards, og, redes-sociales]
---

# Open Graph y Twitter Cards

## ¿Qué es?

Open Graph (OG) y Twitter Cards son protocolos de metadatos que controlan cómo se muestra una página web cuando se comparte en redes sociales y aplicaciones de mensajería. Sin estos meta tags, las plataformas intentan adivinar qué título, descripción e imagen mostrar, a menudo con resultados pobres o incorrectos. Con ellos, defines exactamente la apariencia del preview compartido.

Open Graph fue creado por Facebook y es el estándar más adoptado: lo usan Facebook, LinkedIn, WhatsApp, Telegram, Slack, Discord, iMessage, Pinterest y muchas otras plataformas. Utiliza el prefijo `og:` en los atributos `property` de las etiquetas `<meta>`. Los campos esenciales son `og:title`, `og:description`, `og:image` y `og:url`. También existen `og:type` (website, article, video, product), `og:site_name`, y `og:locale`.

Twitter Cards es el protocolo propio de Twitter (X) y funciona de forma similar pero con el atributo `name` con prefijo `twitter:`. Si Twitter no encuentra sus propios meta tags, utilizará los de Open Graph como fallback. Los tipos principales son `summary` (tarjeta pequeña con thumbnail cuadrado) y `summary_large_image` (tarjeta grande con imagen prominente a ancho completo). Para contenido multimedia, existen `player` y `app`.

Una estrategia común es definir ambos conjuntos de meta tags para asegurar una presentación óptima en todas las plataformas sin depender del fallback.

## Sintaxis

```html
<head>
    <!-- ===== Open Graph (Facebook, LinkedIn, WhatsApp, Discord, etc.) ===== -->

    <!-- Título del contenido compartido (recomendado: 40-60 caracteres) -->
    <meta property="og:title" content="Guía completa de HTML semántico 2026">

    <!-- Descripción (recomendado: 2-4 frases, 150-200 caracteres) -->
    <meta property="og:description" content="Aprende a usar etiquetas semánticas como article, section, nav y aside para mejorar la accesibilidad y el SEO de tus páginas web.">

    <!-- Imagen (recomendado: 1200x630 px, formato JPG o PNG) -->
    <meta property="og:image" content="https://www.ejemplo.com/img/html-semantico-og.jpg">
    <meta property="og:image:alt" content="Portada de la guía de HTML semántico con ejemplos de código">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">

    <!-- URL canónica de la página -->
    <meta property="og:url" content="https://www.ejemplo.com/guias/html-semantico">

    <!-- Tipo de contenido -->
    <meta property="og:type" content="article">

    <!-- Nombre del sitio (aparece debajo del título en Facebook) -->
    <meta property="og:site_name" content="Dev Academy">

    <!-- Idioma (es_ES para español de España) -->
    <meta property="og:locale" content="es_ES">

    <!-- ===== Twitter Cards (Twitter / X) ===== -->

    <!-- Tipo de tarjeta: summary (pequeña) o summary_large_image (grande) -->
    <meta name="twitter:card" content="summary_large_image">

    <!-- Usuario de Twitter del sitio o del autor -->
    <meta name="twitter:site" content="@devacademy">
    <meta name="twitter:creator" content="@autor_ejemplo">

    <!-- Título, descripción e imagen (si no se definen, Twitter usa OG como fallback) -->
    <meta name="twitter:title" content="Guía completa de HTML semántico 2026">
    <meta name="twitter:description" content="Aprende HTML semántico con ejemplos prácticos y buenas prácticas de accesibilidad.">
    <meta name="twitter:image" content="https://www.ejemplo.com/img/html-semantico-og.jpg">
    <meta name="twitter:image:alt" content="Portada de la guía de HTML semántico con ejemplos de código">
</head>
```

## Ejemplo práctico

Meta tags completos para un artículo de un blog técnico:

```html
<head>
    <!-- Open Graph -->
    <meta property="og:title" content="Cómo optimizar imágenes para web sin perder calidad">
    <meta property="og:description" content="Aprende a comprimir imágenes, usar formatos modernos como WebP y AVIF, y configurar srcset para un rendimiento óptimo en cualquier dispositivo.">
    <meta property="og:image" content="https://blog.ejemplo.com/img/optimizacion-imagenes-og.jpg">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta property="og:url" content="https://blog.ejemplo.com/articulos/optimizacion-imagenes-web">
    <meta property="og:type" content="article">
    <meta property="og:site_name" content="DevBlog">
    <meta property="article:published_time" content="2026-06-03T10:00:00Z">
    <meta property="article:author" content="Carlos Méndez">

    <!-- Twitter Card -->
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:site" content="@devblog_es">
    <meta name="twitter:creator" content="@carlosmendez_dev">
    <meta name="twitter:title" content="Cómo optimizar imágenes para web sin perder calidad">
    <meta name="twitter:description" content="WebP, AVIF, srcset y lazy loading: todo lo que necesitas para imágenes web rápidas.">
    <meta name="twitter:image" content="https://blog.ejemplo.com/img/optimizacion-imagenes-og.jpg">
</head>
```

## Buenas prácticas

- La imagen OG debe ser de al menos 1200x630 píxeles, con un ratio 1.91:1, y no superar los 5-8 MB. Formatos recomendados: JPEG o PNG.
- Definir tanto Open Graph como Twitter Cards, incluso si Twitter puede usar OG como fallback. Tener control explícito evita comportamientos inesperados tras cambios en los algoritmos.
- Usar `og:image:alt` para describir la imagen OG, mejorando la accesibilidad del contenido compartido.
- Validar las tarjetas con las herramientas oficiales: [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) y [Twitter Card Validator](https://cards-dev.twitter.com/validator).
- Cada página del sitio debe tener sus propios meta tags OG/Twitter únicos; no reutilizar los mismos para todo el sitio.
- Usar URLs absolutas para `og:image`, `og:url` y `twitter:image`, ya que las URLs relativas no se resuelven correctamente al compartir.

## Recursos
- [MDN - Metadatos en HTML](https://developer.mozilla.org/es/docs/Learn/HTML/Introduction_to_HTML/The_head_metadata_in_HTML)
- [Open Graph Protocol - Documentación oficial](https://ogp.me/)
- [Twitter Cards - Documentación oficial](https://developer.twitter.com/en/docs/twitter-for-websites/cards/overview/abouts-cards)
- [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/)
