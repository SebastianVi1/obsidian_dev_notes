---
title: "Textarea y sus Atributos"
categoria: HTML
subcategoria: Formularios
nivel: basico
fecha: 2026-06-03
tags: [html, formularios, textarea, placeholder, rows, cols]
---

# Textarea y sus Atributos

## ¿Qué es?

`<textarea>` es el elemento HTML para la entrada de texto multilínea. A diferencia de `<input type="text">` (limitado a una sola línea), `<textarea>` permite escribir párrafos completos, comentarios, descripciones, biografías o cualquier contenido donde se necesite más de una línea de texto.

A diferencia de `<input>`, `<textarea>` es un elemento con etiqueta de cierre y su contenido textual se coloca entre las etiquetas de apertura y cierre, no en un atributo `value`. Esto permite pre-rellenarlo con texto que incluye saltos de línea reales.

Los atributos principales de `<textarea>` son `rows` y `cols` (controlan el tamaño visible del área de texto), `maxlength` y `minlength` (límite de caracteres), `placeholder` (texto de ejemplo que desaparece al escribir), `required` (campo obligatorio), `readonly` (solo lectura), `disabled` (deshabilitado), `wrap` (control de ajuste de línea al enviar), y `spellcheck` (corrección ortográfica del navegador).

El tamaño del `<textarea>` se puede (y se debe) controlar con CSS usando `width` y `height` o las propiedades `resize`, que permiten limitar o deshabilitar el redimensionamiento manual por parte del usuario.

## Sintaxis

```html
<form>
    <!-- Textarea básico -->
    <label for="comentario">Comentario</label>
    <textarea id="comentario" name="comentario" rows="5" cols="40">
Texto pre-rellenado que el usuario puede modificar.
</textarea>

    <!-- Textarea con atributos de control -->
    <label for="bio">Biografía</label>
    <textarea id="bio" name="bio"
              rows="6"
              maxlength="500"
              placeholder="Cuéntanos sobre ti en máximo 500 caracteres..."
              required
    ></textarea>

    <!-- Textarea de solo lectura -->
    <label for="terminos">Términos y condiciones</label>
    <textarea id="terminos" name="terminos"
              rows="10"
              readonly
              spellcheck="false">
Al utilizar este servicio, aceptas los siguientes términos...

1. Privacidad de datos...
2. Uso aceptable...
3. Propiedad intelectual...
    </textarea>

    <!-- Textarea con contador de caracteres -->
    <label for="mensaje">Mensaje</label>
    <textarea id="mensaje" name="mensaje"
              rows="4"
              maxlength="280"
              aria-describedby="contador-mensaje"
              placeholder="Escribe tu mensaje..."></textarea>
    <small id="contador-mensaje">280 caracteres restantes</small>

    <button type="submit">Enviar</button>
</form>
```

## Ejemplo práctico

Un formulario de feedback con un textarea controlado visualmente con CSS:

```html
<form>
    <label for="opinion">¿Cómo podemos mejorar?</label>
    <textarea id="opinion" name="opinion"
              rows="5"
              maxlength="1000"
              required
              aria-describedby="ayuda-opinion contador-opinion"
              placeholder="Tu opinión nos ayuda a mejorar. Sé específico..."></textarea>

    <small id="ayuda-opinion">Describe tu experiencia en detalle.</small>
    <small id="contador-opinion">1000 caracteres restantes</small>

    <button type="submit">Enviar opinión</button>
</form>

<style>
    textarea {
        width: 100%;
        max-width: 600px;
        padding: 12px;
        border: 1px solid #ccc;
        border-radius: 6px;
        font-family: inherit;
        font-size: 1rem;
        resize: vertical;
    }

    textarea:focus {
        border-color: #3b82f6;
        outline: none;
        box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
    }
</style>

<script>
const textarea = document.getElementById('opinion');
const contador = document.getElementById('contador-opinion');

textarea.addEventListener('input', () => {
    const restantes = textarea.maxLength - textarea.value.length;
    contador.textContent = `${restantes} caracteres restantes`;
});
</script>
```

## Buenas prácticas

- Siempre asociar un `<label>` al `<textarea>` mediante el atributo `for`.
- Especificar `rows` y `cols` como punto de partida del tamaño visible, pero controlar el tamaño definitivo con CSS.
- Usar `maxlength` para limitar la entrada cuando los datos van a una base de datos con restricciones de tamaño.
- Proporcionar un contador de caracteres visual vinculado con `aria-describedby` para mejorar la experiencia de usuario.
- No abusar de `readonly` para contenido que el usuario podría necesitar copiar; en su lugar, permitir selección y copia sin edición.
- Configurar `resize: vertical` en CSS para permitir redimensionar solo en altura (evitar deformar layouts horizontales).

## Recursos
- [MDN - Elemento textarea](https://developer.mozilla.org/es/docs/Web/HTML/Element/textarea)
- [MDN - Formularios HTML: textarea](https://developer.mozilla.org/es/docs/Learn/Forms/Other_form_controls#textareas)
- [MDN - Propiedad CSS resize](https://developer.mozilla.org/es/docs/Web/CSS/resize)
