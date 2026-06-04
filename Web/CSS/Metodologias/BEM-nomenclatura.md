---
title: "BEM: Block Element Modifier"
categoria: CSS
subcategoria: Metodologias
nivel: intermedio
fecha: 2026-06-03
tags: [css, metodologias, bem, naming, arquitectura]
---

# BEM: Block Element Modifier

## ¿Qué es?

BEM (Block, Element, Modifier) es una metodología de nomenclatura de clases CSS creada por Yandex que busca hacer el código predecible, reutilizable y fácil de mantener a largo plazo. Resuelve los problemas clásicos de CSS a gran escala: colisiones de nombres, especificidad descontrolada y dependencias implícitas entre componentes.

BEM divide la interfaz en tres conceptos:

- **Block (Bloque)**: componente independiente y significativo por sí mismo. Ej: `.header`, `.button`, `.card`, `.search-form`. El bloque puede anidar otros bloques.
- **Element (Elemento)**: parte de un bloque que no tiene significado independiente. Se denota con doble guion bajo `__`: `.card__title`, `.header__logo`, `.button__icon`. Un elemento siempre pertenece a su bloque.
- **Modifier (Modificador)**: variante de un bloque o elemento. Se denota con doble guion `--`: `.button--primary`, `.card--featured`, `.header__logo--small`, `.button--disabled`. Un modificador describe un estado o apariencia alternativa.

Reglas clave de BEM:
- Los bloques son planos: no hay selectores anidados complejos. Un bloque puede contener otro bloque, pero en CSS se estilizan de forma independiente.
- Los elementos no pueden estar fuera de su bloque ni ser elementos de otros elementos: `.block__element__subelement` está MAL. Debe ser `.block__subelement`.
- Las clases BEM son planas en especificidad: todas tienen peso `(0,1,0)`. Esto evita la escalada de especificidad.
- No se usan selectores de tipo (etiqueta) ni IDs.

## Sintaxis

```css
/* Bloque */
.card {
  background: white;
  border-radius: 8px;
  overflow: hidden;
}

/* Elementos del bloque */
.card__image {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.card__title {
  font-size: 1.25rem;
  margin: 0.5rem 0;
}

.card__body {
  padding: 1rem;
}

.card__button {
  display: inline-block;
  padding: 0.5rem 1rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 4px;
}

/* Modificadores del bloque */
.card--featured {
  border: 2px solid #f59e0b;
  box-shadow: 0 4px 16px rgba(245, 158, 11, 0.3);
}

.card--compact {
  max-width: 250px;
}

.card--compact .card__image {
  height: 120px;
}

/* Modificadores de elementos */
.card__button--secondary {
  background: #64748b;
}

.card__button--disabled {
  opacity: 0.5;
  pointer-events: none;
  cursor: not-allowed;
}

.card__title--large {
  font-size: 1.75rem;
}
```

## Ejemplo práctico

```html
<!-- Card estándar -->
<article class="card">
  <img class="card__image" src="photo.jpg" alt="Paisaje">
  <div class="card__body">
    <h2 class="card__title">Título de tarjeta</h2>
    <p class="card__text">Descripción breve del contenido.</p>
    <button class="card__button">Leer más</button>
  </div>
</article>

<!-- Card featured (modificador de bloque) -->
<article class="card card--featured">
  <img class="card__image" src="featured.jpg" alt="Destacado">
  <div class="card__body">
    <h2 class="card__title card__title--large">Artículo destacado</h2>
    <p class="card__text">Este artículo usa el modificador featured.</p>
    <button class="card__button">Leer más</button>
    <button class="card__button card__button--secondary">Guardar</button>
  </div>
</article>
```

## Buenas practicas

- BEM no prohíbe anidar bloques dentro de bloques en HTML, pero en CSS cada bloque debe ser independiente. Usa la cascada para posicionar bloques dentro de otros bloques con márgenes en el padre o en un layout compartido, nunca con selectores anidados del tipo `.header .card`.
- Mantén los selectores planos: la especificidad de cada regla debe ser `(0,1,0)` — una sola clase. Esto hace que la cascada sea trivial de entender y que sobrescribir estilos sea predecible.
- En proyectos grandes, complementa BEM con variables CSS para theming y con utility classes (márgenes, texto) solo para espaciado y tipografía puntual, no como sistema principal.

## Recursos
- [BEM - Methodology](https://en.bem.info/methodology/)
- [BEM - Naming Convention](https://en.bem.info/methodology/naming-convention/)
- [CSS-Tricks - BEM 101](https://css-tricks.com/bem-101/)
