---
title: "Encabezados y Párrafos"
categoria: HTML
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [html, encabezados, h1, h2, p, br, hr, texto]
---

# Encabezados y Párrafos

## ¿Qué es?

Los encabezados (`<h1>` a `<h6>`) definen la jerarquía de títulos y subtítulos en una página HTML. No son simplemente texto en negrita con distinto tamaño: representan la estructura semántica del contenido. `<h1>` es el título principal (debe usarse una sola vez por página), `<h2>` para secciones principales, `<h3>` para subsecciones, y así sucesivamente. Esta jerarquía es fundamental para el SEO y la accesibilidad.

Los párrafos `<p>` son el bloque de texto más común en HTML. Agrupan oraciones relacionadas y añaden un margen vertical por defecto para separar bloques de contenido. Los saltos de línea `<br>` se usan dentro de un mismo bloque (como en direcciones o poemas), mientras que `<hr>` representa un cambio temático entre secciones.

Usar correctamente estos elementos mejora la legibilidad tanto para humanos como para tecnologías asistivas, y permite a los motores de búsqueda entender la estructura del contenido.

## Sintaxis

```html
<h1>Título principal de la página</h1>
<h2>Sección importante</h2>
<p>Este es un párrafo de texto que contiene información relevante sobre el tema. Los párrafos agrupan oraciones y proporcionan una separación visual natural.</p>
<h3>Subsección</h3>
<p>Otro párrafo con más detalles. Puedes usar <br>un salto de línea<br>sin salir del párrafo actual.</p>
<hr>
<h2>Nueva sección temática</h2>
<p>La línea horizontal anterior indica un cambio de tema.</p>
```

## Ejemplo práctico

Imagina una página "Sobre mí" con la siguiente estructura:

```html
<h1>Juan Pérez — Desarrollador Web</h1>
<h2>Experiencia Profesional</h2>
<p>Más de 5 años creando aplicaciones web con tecnologías modernas...</p>
<h3>Frontend</h3>
<p>Amplia experiencia en HTML, CSS y JavaScript.</p>
<h3>Backend</h3>
<p>Desarrollo de APIs con Node.js y Python.</p>
<hr>
<h2>Contacto</h2>
<p>Email: juan@ejemplo.com<br>Teléfono: +34 600 000 000</p>
```

## Buenas prácticas

- Usar un solo `<h1>` por página, que describa el tema principal del documento.
- No saltarse niveles de encabezado (evitar pasar de `<h2>` a `<h4>` sin un `<h3>` intermedio).
- No usar encabezados solo por el estilo visual; usar CSS para el diseño y HTML para la semántica.
- Reservar `<br>` para casos puntuales (direcciones, poemas), no para crear espaciado entre párrafos.

## Recursos
- [MDN - Elementos de encabezado h1-h6](https://developer.mozilla.org/es/docs/Web/HTML/Element/Heading_Elements)
- [MDN - Elemento p](https://developer.mozilla.org/es/docs/Web/HTML/Element/p)
- [MDN - Elemento br](https://developer.mozilla.org/es/docs/Web/HTML/Element/br)
- [MDN - Elemento hr](https://developer.mozilla.org/es/docs/Web/HTML/Element/hr)
