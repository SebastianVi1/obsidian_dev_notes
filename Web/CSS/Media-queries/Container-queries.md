---
title: "Container Queries"
categoria: CSS
subcategoria: Media-queries
nivel: avanzado
fecha: 2026-06-03
tags: [css, container-queries, responsive, componentes, @container]
---

# Container Queries

## ¿Qué es?

Las Container Queries permiten aplicar estilos basados en el tamaño de un contenedor padre, no del viewport completo. Esto resuelve la mayor limitación de las Media Queries tradicionales: un componente no sabe en qué contexto se renderiza. La misma card puede estar en un sidebar estrecho o en un grid ancho — con Container Queries, el componente se adapta automáticamente a su contenedor.

El sistema funciona en dos pasos:
1. **Definir un containment context** en el elemento contenedor con `container-type` (o el shorthand `container`).
2. **Usar la regla `@container`** para consultar el tamaño del ancestro contenedor y aplicar estilos condicionales.

Tipos de container:
- `container-type: inline-size` — consulta el ancho (el caso más común).
- `container-type: size` — consulta ancho y alto (menos usado, requiere dimensiones definidas en el contenedor).
- `container-type: normal` — permite consultar estilos (style queries) pero no dimensiones.

También puedes nombrar contenedores con `container-name` para crear ámbitos de consulta específicos y evitar ambigüedades en layouts anidados.

**Style Queries** (complemento más reciente) permiten consultar valores de propiedades CSS del contenedor: `@container style(--theme: dark)`. Esto permite temas por contenedor sin depender de clases globales.

## Sintaxis

```css
/* Definir un contenedor consultable */
.tarjetas {
  container: tarjetas / inline-size;
  /* Equivalente: container-name: tarjetas; container-type: inline-size; */
}

/* Consultar el contenedor */
@container tarjetas (min-width: 400px) {
  .card {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }
}

@container (max-width: 300px) {
  .card-title { font-size: 1rem; }
  .card-img { display: none; }
}
```

## Ejemplo práctico

```html
<!-- Sidebar estrecho vs zona principal -->
<main>
  <aside class="sidebar">
    <div class="card">
      <img src="foto.jpg" alt="" class="card-img">
      <div class="card-body">
        <h3 class="card-title">Título de la tarjeta</h3>
        <p class="card-text">Descripción del contenido que se adapta al espacio disponible.</p>
      </div>
    </div>
  </aside>

  <section class="main-content">
    <div class="card">
      <img src="foto.jpg" alt="" class="card-img">
      <div class="card-body">
        <h3 class="card-title">Título de la tarjeta</h3>
        <p class="card-text">Descripción del contenido — misma card, distinto layout.</p>
      </div>
    </div>
  </section>
</main>
```

```css
.sidebar { width: 280px; }
.main-content { width: 700px; }

.card {
  container: card / inline-size;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  overflow: hidden;
}

/* Layout base: apilado (contenedor pequeño) */
.card { display: block; padding: 1rem; }
.card-img { width: 100%; height: 150px; object-fit: cover; }

/* Contenedor >= 400px: layout horizontal */
@container card (min-width: 400px) {
  .card {
    display: grid;
    grid-template-columns: 150px 1fr;
    gap: 1rem;
    padding: 0;
  }
  .card-img { height: 100%; }
  .card-body { padding: 1rem; }
}
```

El resultado: en el sidebar (280px) la card usa el layout apilado; en la zona principal (700px) la card usa el layout horizontal con imagen a la izquierda. Mismo CSS, mismo HTML, pero el componente se adapta según el espacio real que tiene disponible.

## Buenas practicas

- Usa `container-type` solo en contenedores que realmente necesitan ser consultados. Cada container context tiene un costo de rendimiento (layout containment). No hagas contenedor a cada `<div>`.
- Nombra tus contenedores con `container-name` cuando tengas ancestros múltiples que también son containers. Una consulta `@container (min-width: 500px)` buscará el ancestro container más cercano; con nombre `@container sidebar (min-width: 500px)` es explícito.
- Combina Container Queries con Media Queries, no las reemplaces. Media Queries siguen siendo ideales para cambios globales de layout (header, footer, navegación). Container Queries son para componentes individuales.

## Recursos
- [MDN - CSS Container Queries](https://developer.mozilla.org/es/docs/Web/CSS/CSS_container_queries)
- [CSS-Tricks - A Complete Guide to Container Queries](https://css-tricks.com/can-we-container-query/)
- [web.dev - Container Queries](https://web.dev/articles/new-responsive)
