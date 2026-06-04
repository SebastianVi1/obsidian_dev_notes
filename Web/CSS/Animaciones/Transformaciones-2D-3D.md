---
title: "Transformaciones 2D y 3D"
categoria: CSS
subcategoria: Animaciones
nivel: intermedio
fecha: 2026-06-03
tags: [css, transform, rotate, scale, translate, skew, 3d]
---

# Transformaciones 2D y 3D

## ¿Qué es?

La propiedad `transform` permite modificar la posición, rotación, escala y distorsión de un elemento sin afectar el flujo del documento. Las transformaciones ocurren en la etapa de composición del pipeline de renderizado, lo que las hace extremadamente eficientes para animaciones.

Las funciones de transformación 2D principales:

- **`translate(x, y)`** / `translateX()` / `translateY()`: desplaza el elemento. Acepta valores en cualquier unidad CSS, incluyendo porcentajes que son relativos al tamaño del propio elemento (no del padre). Ideal para centrado con `translate(-50%, -50%)`.
- **`scale(x, y)`** / `scaleX()` / `scaleY()`: escala el elemento. `scale(1.2)` lo hace 20% más grande; `scale(-1)` lo invierte como espejo.
- **`rotate(deg)`**: rota el elemento en grados, radianes (`rad`), gradianes (`grad`) o vueltas (`turn`). Valores positivos = sentido horario. `rotate(0.5turn)` = 180 grados.
- **`skew(x, y)`** / `skewX()` / `skewY()`: inclina el elemento.

Funciones 3D:
- `rotateX(deg)`, `rotateY(deg)`, `rotateZ(deg)`: rotan en cada eje.
- `translateZ(z)`, `translate3d(x, y, z)`: desplazan en profundidad.
- `scaleZ(z)`, `scale3d(x, y, z)`.
- `perspective()`: define la distancia de la cámara para el efecto de profundidad.

Múltiples transformaciones se pueden combinar en una sola propiedad separándolas con espacios. El orden importa: `translate(100px) rotate(45deg)` da un resultado distinto a `rotate(45deg) translate(100px)`.

## Sintaxis

```css
/* 2D básicas */
.caja {
  transform: translate(50px, 20px);
}

.caja-escalada {
  transform: scale(1.1);
  transition: transform 0.2s ease;
}

.caja-rotada {
  transform: rotate(45deg);
}

/* Combinadas */
.tarjeta:hover {
  transform: translateY(-4px) scale(1.02);
}

/* 3D */
.perspectiva {
  perspective: 800px;
}

.tarjeta-3d {
  transform: rotateY(180deg);
  transform-style: preserve-3d;
  backface-visibility: hidden;
}
```

## Ejemplo práctico

```html
<div class="gallery">
  <div class="photo-wrapper">
    <img src="image.jpg" alt="Foto" class="photo">
    <div class="photo-caption">Hover para ver efecto</div>
  </div>

  <div class="card-3d">
    <div class="card-front">FRENTE</div>
    <div class="card-back">REVERSO</div>
  </div>
</div>
```

```css
/* Efecto de elevación en hover */
.photo-wrapper {
  transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.photo-wrapper:hover {
  transform: translateY(-8px) scale(1.02);
  box-shadow: 0 12px 24px rgba(0,0,0,0.2);
}

/* Flip card 3D */
.card-3d {
  width: 200px;
  height: 250px;
  perspective: 1000px;
  cursor: pointer;
}

.card-3d-inner {
  position: relative;
  width: 100%;
  height: 100%;
  transition: transform 0.6s ease;
  transform-style: preserve-3d;
}

.card-3d:hover .card-3d-inner {
  transform: rotateY(180deg);
}

.card-front, .card-back {
  position: absolute;
  inset: 0;
  backface-visibility: hidden;
  border-radius: 12px;
  display: grid;
  place-items: center;
  font-weight: bold;
}

.card-front { background: #2563eb; color: white; }
.card-back  { background: #7c3aed; color: white; transform: rotateY(180deg); }
```

## Buenas practicas

- Usa `transform` en lugar de `top`/`left` para desplazar elementos animados. Las transformaciones no disparan layout ni paint, solo composite, lo que resulta en animaciones fluidas a 60fps.
- El orden de las transformaciones importa: `translate(100px) rotate(45deg)` mueve el elemento 100px a la derecha y luego rota alrededor de su nueva posición. `rotate(45deg) translate(100px)` rota primero (cambiando la dirección del eje X) y luego se mueve en diagonal.
- Para efectos 3D, recuerda tres propiedades en el padre: `perspective` (profundidad de la cámara), `transform-style: preserve-3d` (hijos en espacio 3D), y en los hijos `backface-visibility: hidden` (para ocultar la cara trasera al rotar).

## Recursos
- [MDN - transform](https://developer.mozilla.org/es/docs/Web/CSS/transform)
- [MDN - Using CSS transforms](https://developer.mozilla.org/es/docs/Web/CSS/CSS_transforms/Using_CSS_transforms)
- [CSS-Tricks - transform](https://css-tricks.com/almanac/properties/t/transform/)
