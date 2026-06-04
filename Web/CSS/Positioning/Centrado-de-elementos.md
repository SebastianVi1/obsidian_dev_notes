---
title: "Centrado de elementos"
categoria: CSS
subcategoria: Positioning
nivel: intermedio
fecha: 2026-06-03
tags: [css, centrado, layout, flexbox, grid]
---

# Centrado de elementos

## ¿Qué es?

Centrar elementos ha sido históricamente una de las tareas más frustrantes en CSS. Hoy existen múltiples técnicas, cada una con sus ventajas según el contexto. La clave está en elegir el método correcto según si quieres centrar horizontalmente, verticalmente, ambos, y si el elemento tiene dimensiones conocidas o desconocidas.

**Centrado horizontal:**
- **Texto/elementos inline**: `text-align: center` en el contenedor padre.
- **Bloque con ancho definido**: `margin-left: auto; margin-right: auto` (o `margin: 0 auto`).
- **Flexbox**: `display: flex; justify-content: center` en el contenedor.
- **Grid**: `display: grid; justify-items: center` o `place-items: center`.

**Centrado vertical:**
- **Texto en una línea**: igualar `line-height` al `height` del contenedor.
- **Flexbox**: `display: flex; align-items: center` (eje transversal).
- **Grid**: `display: grid; align-items: center`.
- **Elemento absoluto con altura conocida**: `top: 50%; margin-top: - (mitad de la altura)`.
- **Elemento absoluto con altura desconocida**: `top: 50%; transform: translateY(-50%)`.

**Centrado perfecto (ambos ejes):**
- **Flexbox**: `display: flex; justify-content: center; align-items: center`.
- **Grid**: `display: grid; place-items: center`.
- **Absolute + transform**: `position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%)`.

## Sintaxis

```css
/* Método moderno con Grid (el más conciso) */
.centrado-grid {
  display: grid;
  place-items: center;
  height: 100vh;
}

/* Método con Flexbox */
.centrado-flex {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

/* Absolute + transform (sin necesidad de dimensiones conocidas) */
.centrado-absolute {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

/* Bloque horizontal clásico */
.centrado-bloque {
  max-width: 600px;
  margin: 0 auto;
}
```

## Ejemplo práctico

```html
<div class="hero">
  <div class="hero-content">
    <h1>Título centrado</h1>
    <p>Subtítulo perfectamente alineado en el centro de la pantalla</p>
    <button>Acción</button>
  </div>
</div>

<div class="modal-overlay">
  <div class="modal">
    <h2>Modal centrado</h2>
    <p>Este modal usa absolute + transform para centrarse sin importar su tamaño.</p>
  </div>
</div>
```

```css
.hero {
  display: grid;
  place-items: center;
  height: 100vh;
  background: linear-gradient(135deg, #1e293b, #312e81);
  color: white;
}

.hero-content { text-align: center; }

.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.6);
}

.modal {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: white;
  padding: 2rem;
  border-radius: 12px;
  max-width: 400px;
  width: 90%;
}
```

## Buenas practicas

- Prefiere `display: grid; place-items: center` para centrar contenido en un contenedor. Es el método más conciso (una línea para ambos ejes) y está soportado en todos los navegadores modernos.
- La técnica de `absolute + translate(-50%, -50%)` centra basándose en el tamaño real del elemento, no en dimensiones hardcodeadas. Es ideal para modales y tooltips de contenido variable.
- Evita el antiguo `top: 50%; margin-top: -Npx` que requiere conocer la altura exacta y se rompe si el contenido cambia. Prefiere `transform: translateY(-50%)`.

## Recursos
- [MDN - Centering in CSS](https://developer.mozilla.org/es/docs/Web/CSS/Layout_cookbook/Center_an_element)
- [CSS-Tricks - Centering in CSS](https://css-tricks.com/centering-css-complete-guide/)
