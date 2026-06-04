---
title: "Justify-content y align-items"
categoria: CSS
subcategoria: Flexbox-y-Grid
nivel: intermedio
fecha: 2026-06-03
tags: [css, flexbox, alineacion, justify-content, align-items]
---

# Justify-content y align-items

## ¿Qué es?

Estas dos propiedades controlan la alineación de los flex items dentro del contenedor, pero en ejes diferentes. Son probablemente las propiedades más usadas de Flexbox porque resuelven el eterno problema del centrado y la distribución espacial en CSS.

- **`justify-content`**: alinea los items a lo largo del **eje principal** (horizontal si `flex-direction: row`, vertical si `flex-direction: column`). Controla cómo se distribuye el espacio sobrante entre y alrededor de los items.
- **`align-items`**: alinea los items a lo largo del **eje transversal** (vertical en `row`, horizontal en `column`). Define la posición de los items en la dirección perpendicular al flujo.

### Valores de `justify-content`:
- `flex-start` — al inicio del eje (default)
- `flex-end` — al final del eje
- `center` — centrados
- `space-between` — distribuidos uniformemente, sin espacio en extremos
- `space-around` — espacio igual alrededor de cada item
- `space-evenly` — espacio igual entre items y extremos

### Valores de `align-items`:
- `stretch` — se estiran para llenar el contenedor (default)
- `flex-start` — al inicio del eje transversal
- `flex-end` — al final del eje transversal
- `center` — centrados
- `baseline` — alineados por la línea base del texto

## Sintaxis

```css
.barra-superior {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 1rem;
}

.hero-centrado {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

.galeria {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
}
```

## Ejemplo práctico

```html
<header class="header">
  <div class="logo">LOGO</div>
  <nav class="menu">
    <a href="#">Inicio</a>
    <a href="#">Productos</a>
    <a href="#">Contacto</a>
  </nav>
  <button>Login</button>
</header>

<section class="hero">
  <h1>Bienvenidos</h1>
  <p>Subtítulo descriptivo centrado</p>
  <button>Comenzar</button>
</section>
```

```css
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background: #0f172a;
  color: white;
}

.menu { display: flex; gap: 1.5rem; }
.menu a { color: #cbd5e1; text-decoration: none; }

.hero {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  height: 400px;
  background: linear-gradient(135deg, #2563eb, #7c3aed);
  color: white;
  text-align: center;
  gap: 1rem;
}
```

## Buenas practicas

- `justify-content: space-between` + `align-items: center` es el patrón por excelencia para headers con logo a la izquierda, navegación al centro y acciones a la derecha.
- Para centrar un solo elemento tanto horizontal como verticalmente, usa `display: flex; justify-content: center; align-items: center` en el contenedor. Es más robusto que los antiguos trucos con `position: absolute` o `text-align`.
- Recuerda que `align-items` alinea items **dentro de una línea** flex. Si tienes múltiples líneas (`flex-wrap: wrap`), usa `align-content` para controlar la distribución de las líneas en el eje transversal.

## Recursos
- [MDN - justify-content](https://developer.mozilla.org/es/docs/Web/CSS/justify-content)
- [MDN - align-items](https://developer.mozilla.org/es/docs/Web/CSS/align-items)
- [CSS-Tricks - A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
