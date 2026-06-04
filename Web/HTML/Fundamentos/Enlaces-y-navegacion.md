---
title: "Enlaces y Navegación"
categoria: HTML
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [html, enlaces, a, href, target, navegacion, anchors]
---

# Enlaces y Navegación

## ¿Qué es?

El elemento `<a>` (anchor) es la base de la navegación web. Los enlaces o hipervínculos permiten conectar páginas entre sí, dirigir al usuario a secciones dentro del mismo documento, iniciar descargas, enviar correos electrónicos o realizar llamadas telefónicas. Sin ellos, la web no sería una "red" sino un conjunto de documentos aislados.

El atributo principal de `<a>` es `href` (Hypertext REFerence), que define el destino del enlace. Puede contener URLs absolutas (`https://ejemplo.com`), URLs relativas (`/pagina.html` o `../carpeta/archivo.html`), fragmentos de página (`#seccion`), o protocolos especiales (`mailto:`, `tel:`). El atributo `target` controla dónde se abre el enlace, siendo `_blank` el valor para abrir en una pestaña nueva.

Los enlaces internos con anclas (`#id`) permiten crear una tabla de contenidos navegable, mejorando la experiencia de usuario en documentos largos.

## Sintaxis

```html
<!-- Enlace externo absoluto -->
<a href="https://developer.mozilla.org/es/">MDN Web Docs</a>

<!-- Enlace relativo a otra página del sitio -->
<a href="/contacto.html">Página de contacto</a>

<!-- Enlace que abre en nueva pestaña -->
<a href="https://github.com" target="_blank" rel="noopener noreferrer">GitHub</a>

<!-- Ancla a una sección dentro de la misma página -->
<a href="#preguntas-frecuentes">Ir a Preguntas Frecuentes</a>

<!-- Enlace para enviar correo -->
<a href="mailto:info@ejemplo.com">Enviar correo</a>

<!-- Enlace para llamar por teléfono -->
<a href="tel:+34600000000">Llamar al +34 600 000 000</a>
```

## Ejemplo práctico

Una barra de navegación con enlaces relativos y un ancla interna:

```html
<nav>
    <a href="/">Inicio</a>
    <a href="/servicios">Servicios</a>
    <a href="/blog">Blog</a>
    <a href="#contacto">Contacto</a>
</nav>

<main>
    <h1>Nuestros Servicios</h1>
    <p>Texto extenso...</p>

    <h2 id="contacto">Formulario de Contacto</h2>
    <p>Puedes escribirnos a <a href="mailto:hola@miweb.com">hola@miweb.com</a></p>
</main>
```

## Buenas prácticas

- Usar texto de enlace descriptivo que indique claramente el destino. Evitar "haz clic aquí".
- Añadir `rel="noopener noreferrer"` al usar `target="_blank"` para evitar riesgos de seguridad con `window.opener`.
- Mantener una estructura de navegación consistente en todo el sitio para no desorientar al usuario.
- Verificar periódicamente que los enlaces externos sigan funcionando (evitar enlaces rotos).
- Para enlaces a archivos descargables, indicar el formato y peso entre paréntesis.

## Recursos
- [MDN - Elemento a](https://developer.mozilla.org/es/docs/Web/HTML/Element/a)
- [MDN - Creando hipervínculos](https://developer.mozilla.org/es/docs/Learn/HTML/Introduction_to_HTML/Creating_hyperlinks)
- [MDN - Atributo rel](https://developer.mozilla.org/es/docs/Web/HTML/Attributes/rel)
