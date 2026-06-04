---
title: "Especificidad y cascada"
categoria: CSS
subcategoria: Selectores-y-especificidad
nivel: intermedio
fecha: 2026-06-03
tags: [css, especificidad, cascada, herencia]
---

# Especificidad y cascada

## ¿Qué es?

La cascada (la «C» de CSS) es el algoritmo que determina qué reglas se aplican cuando múltiples declaraciones compiten por el mismo elemento. La especificidad es el mecanismo de desempate principal dentro de ese algoritmo: el navegador asigna un «peso» numérico a cada selector y gana el de mayor peso.

La especificidad se calcula como una tupla de tres componentes `(A, B, C)`, donde:
- **A**: número de selectores de ID (`#id`)
- **B**: número de selectores de clase (`.class`), pseudo-clases (`:hover`) y atributos (`[type]`)
- **C**: número de selectores de tipo o etiqueta (`div`, `p`) y pseudo-elementos (`::before`)

Los selectores universales (`*`), combinadores (`>`, `+`, `~`) y la pseudo-clase `:where()` no suman especificidad. La regla `!important` rompe la cascada y debe evitarse casi siempre; solo los estilos inline y `!important` la sobreescriben.

## Sintaxis

```css
/* Especificidad (0,0,1) — gana por defecto (menor peso) */
p { color: black; }

/* Especificidad (0,1,0) — gana sobre la anterior */
.texto { color: blue; }

/* Especificidad (1,0,0) — gana sobre las dos anteriores */
#unico { color: red; }

/* Especificidad (0,2,1) — dos clases + una etiqueta */
div.card.destacado { color: green; }

/* !important — rompe todo, uso limitado a utilidades críticas */
.emergencia { color: purple !important; }
```

## Ejemplo práctico

```html
<div id="hero" class="banner destacado">
  <p class="mensaje" style="color: orange;">Texto de prueba</p>
</div>
```

```css
p                    { color: black; }    /* (0,0,1) */
.mensaje             { color: blue; }     /* (0,1,0) — gana */
#hero .mensaje       { color: red; }      /* (1,1,0) — gana */
div p                { color: green; }    /* (0,0,2) */

/* Resultado final: naranja — el estilo inline vence a todos */
```

La cascada sigue este orden de prioridad (de menor a mayor): estilos del navegador → estilos de usuario → hojas de autor → `!important` del autor → `!important` del usuario → estilos inline. Además, si dos reglas tienen la misma especificidad, gana la que aparece más abajo en el código (orden de aparición).

## Buenas practicas

- Mantén la especificidad lo más baja y plana posible. Usa clases en lugar de IDs y anidación profunda. Esto facilita sobrescribir estilos sin recurrir a `!important`.
- Adopta una metodología como BEM para nombrar clases: evitas colisiones y haces la especificidad predecible — cada regla tiene peso `(0,1,0)`.
- El Inspector de DevTools muestra la especificidad y las reglas anuladas (tachadas). Úsalo siempre para depurar conflictos en lugar de adivinar.

## Recursos
- [MDN - Especificidad](https://developer.mozilla.org/es/docs/Web/CSS/Specificity)
- [MDN - Cascada y herencia](https://developer.mozilla.org/es/docs/Learn_web_development/Core/Styling_basics/Handling_conflicts)
- [CSS-Tricks - The CSS Cascade](https://css-tricks.com/the-css-cascade-or-how-browsers-resolve-competing-css-rules/)
