---
title: "Select, Checkboxes y Radio Buttons"
categoria: HTML
subcategoria: Formularios
nivel: basico
fecha: 2026-06-03
tags: [html, formularios, select, checkbox, radio, option]
---

# Select, Checkboxes y Radio Buttons

## ¿Qué es?

En formularios HTML, cuando el usuario debe elegir entre opciones predefinidas, existen tres controles principales: `<select>` para listas desplegables, `<input type="checkbox">` para selección múltiple independiente, y `<input type="radio">` para selección única excluyente. Cada uno responde a un patrón de interacción distinto y tiene implicaciones diferentes para la accesibilidad y usabilidad.

`<select>` presenta una lista de opciones (`<option>`) en un menú desplegable. Puede configurarse para selección única (por defecto) o múltiple (con el atributo `multiple`). Las opciones se pueden agrupar semánticamente con `<optgroup>`. Es ideal para listas largas de opciones (países, idiomas, categorías) donde el espacio en pantalla es limitado.

Los `<input type="radio">` comparten el mismo valor de `name` y solo permiten seleccionar una opción del grupo. Al ser visibles todas las opciones simultáneamente, son mejores cuando hay pocas alternativas (2-5) y conviene que el usuario las vea todas de un vistazo.

Los `<input type="checkbox">` permiten selección múltiple independiente: cada checkbox funciona por separado y marcar uno no desmarca los demás. Son ideales para condiciones de aceptación, filtros, preferencias opcionales o listas de tareas.

## Sintaxis

```html
<form>
    <!-- Select con agrupación de opciones -->
    <label for="pais">País de residencia</label>
    <select id="pais" name="pais" required>
        <option value="">Selecciona un país...</option>
        <optgroup label="América">
            <option value="mx">México</option>
            <option value="ar">Argentina</option>
            <option value="co">Colombia</option>
        </optgroup>
        <optgroup label="Europa">
            <option value="es">España</option>
            <option value="fr">Francia</option>
            <option value="de">Alemania</option>
        </optgroup>
    </select>

    <!-- Radio buttons (selección única) -->
    <fieldset>
        <legend>Nivel de experiencia</legend>
        <input type="radio" id="junior" name="nivel" value="junior">
        <label for="junior">Junior</label>
        <input type="radio" id="mid" name="nivel" value="mid" checked>
        <label for="mid">Mid-level</label>
        <input type="radio" id="senior" name="nivel" value="senior">
        <label for="senior">Senior</label>
    </fieldset>

    <!-- Checkboxes (selección múltiple) -->
    <fieldset>
        <legend>Tecnologías que dominas</legend>
        <input type="checkbox" id="html" name="tech" value="html">
        <label for="html">HTML</label>
        <input type="checkbox" id="css" name="tech" value="css">
        <label for="css">CSS</label>
        <input type="checkbox" id="js" name="tech" value="js">
        <label for="js">JavaScript</label>
        <input type="checkbox" id="react" name="tech" value="react">
        <label for="react">React</label>
    </fieldset>

    <button type="submit">Enviar</button>
</form>
```

## Ejemplo práctico

Un formulario de encuesta que combina los tres controles:

```html
<form>
    <label for="satisfaccion">¿Qué tan satisfecho estás con el servicio?</label>
    <select id="satisfaccion" name="satisfaccion" required>
        <option value="">Elige una opción</option>
        <option value="5">Muy satisfecho</option>
        <option value="4">Satisfecho</option>
        <option value="3">Neutral</option>
        <option value="2">Insatisfecho</option>
        <option value="1">Muy insatisfecho</option>
    </select>

    <fieldset>
        <legend>¿Cómo nos conociste?</legend>
        <input type="radio" id="buscador" name="fuente" value="buscador">
        <label for="buscador">Buscador web</label>
        <input type="radio" id="redes" name="fuente" value="redes">
        <label for="redes">Redes sociales</label>
        <input type="radio" id="recomendacion" name="fuente" value="recomendacion">
        <label for="recomendacion">Recomendación</label>
    </fieldset>

    <fieldset>
        <legend>Servicios que te interesan</legend>
        <input type="checkbox" id="diseno" name="servicios" value="diseno">
        <label for="diseno">Diseño web</label>
        <input type="checkbox" id="desarrollo" name="servicios" value="desarrollo">
        <label for="desarrollo">Desarrollo</label>
        <input type="checkbox" id="seo" name="servicios" value="seo">
        <label for="seo">SEO</label>
    </fieldset>

    <button type="submit">Enviar encuesta</button>
</form>
```

## Buenas prácticas

- Usar `<select>` para listas de más de 5-7 opciones; usar radios si son 5 o menos y conviene mostrarlas todas a la vez.
- Siempre agrupar radios y checkboxes relacionados dentro de un `<fieldset>` con `<legend>` para contexto semántico y accesibilidad.
- Proporcionar una opción por defecto seleccionada (`checked`) cuando tenga sentido, para reducir fricción y evitar envíos nulos.
- En `<select>`, incluir una primera opción vacía o con texto de placeholder (`<option value="">Selecciona...</option>`) para evitar que se preseleccione la primera opción sin intención del usuario.
- Los checkboxes deben ser visualmente distinguibles de los radios (cuadrados vs círculos) y no intercambiarse semánticamente.

## Recursos
- [MDN - Elemento select](https://developer.mozilla.org/es/docs/Web/HTML/Element/select)
- [MDN - Elemento option](https://developer.mozilla.org/es/docs/Web/HTML/Element/option)
- [MDN - Elemento optgroup](https://developer.mozilla.org/es/docs/Web/HTML/Element/optgroup)
- [MDN - Input type radio](https://developer.mozilla.org/es/docs/Web/HTML/Element/input/radio)
- [MDN - Input type checkbox](https://developer.mozilla.org/es/docs/Web/HTML/Element/input/checkbox)
