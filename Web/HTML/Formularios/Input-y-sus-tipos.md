---
title: "Input y sus Tipos"
categoria: HTML
subcategoria: Formularios
nivel: basico
fecha: 2026-06-03
tags: [html, formularios, input, tipos, html5]
---

# Input y sus Tipos

## ¿Qué es?

El elemento `<input>` es la pieza central de los formularios HTML. Es un elemento autoenclausurante (vacío) cuyo comportamiento y apariencia cambian drásticamente según el valor del atributo `type`. HTML5 introdujo más de 20 tipos distintos de input, cada uno diseñado para un tipo específico de dato, ofreciendo validación nativa, teclados adaptados en dispositivos móviles y una mejor experiencia de usuario sin necesidad de JavaScript.

Los tipos de input se dividen en varias categorías: texto (`text`, `password`, `email`, `url`, `tel`, `search`), numéricos (`number`, `range`), fechas y horas (`date`, `time`, `datetime-local`, `month`, `week`), selección (`checkbox`, `radio`), archivos (`file`), botones (`submit`, `reset`, `button`, `image`), y controles especializados (`color`, `hidden`).

El tipo por defecto es `text`, un campo de texto simple de una sola línea. A partir de ahí, cada tipo aporta restricciones y comportamientos específicos que el navegador implementa de forma nativa, incluyendo validación automática (cuando se usa junto con los atributos `required`, `pattern`, `min`, `max`, etc.).

## Sintaxis

```html
<form>
    <!-- Tipos de texto -->
    <input type="text" name="nombre" placeholder="Tu nombre">
    <input type="email" name="correo" placeholder="correo@ejemplo.com">
    <input type="password" name="clave" placeholder="Contraseña">
    <input type="url" name="web" placeholder="https://tusitio.com">
    <input type="tel" name="telefono" placeholder="+34 600 000 000">
    <input type="search" name="busqueda" placeholder="Buscar...">

    <!-- Tipos numéricos -->
    <input type="number" name="cantidad" min="1" max="100" step="1" value="1">
    <input type="range" name="volumen" min="0" max="100" value="50">

    <!-- Fechas y horas -->
    <input type="date" name="nacimiento">
    <input type="time" name="hora">
    <input type="datetime-local" name="cita">
    <input type="month" name="mes">
    <input type="week" name="semana">

    <!-- Selección y archivos -->
    <input type="checkbox" name="acepto" id="acepto">
    <input type="radio" name="plan" value="basico" id="basico">
    <input type="file" name="cv" accept=".pdf,.docx">

    <!-- Controles especializados -->
    <input type="color" name="color_favorito" value="#3b82f6">
    <input type="hidden" name="token" value="abc123">

    <input type="submit" value="Enviar">
    <input type="reset" value="Limpiar">
</form>
```

## Ejemplo práctico

Un formulario de registro que aprovecha los tipos de input de HTML5:

```html
<form>
    <label for="nombre">Nombre completo</label>
    <input type="text" id="nombre" name="nombre" required>

    <label for="email">Correo electrónico</label>
    <input type="email" id="email" name="email" required placeholder="tu@correo.com">

    <label for="password">Contraseña</label>
    <input type="password" id="password" name="password" minlength="8" required>

    <label for="fnac">Fecha de nacimiento</label>
    <input type="date" id="fnac" name="fnac">

    <label for="cv">Currículum (PDF)</label>
    <input type="file" id="cv" name="cv" accept=".pdf">

    <label for="color">Color favorito</label>
    <input type="color" id="color" name="color" value="#3b82f6">

    <input type="submit" value="Registrarse">
</form>
```

## Buenas prácticas

- Elegir el tipo de input más específico posible para cada dato; no usar `type="text"` para todo.
- Acompañar cada `<input>` con un `<label>` asociado mediante el atributo `for` para mejorar accesibilidad.
- Usar `placeholder` como pista o ejemplo, nunca como sustituto del `<label>`.
- Aprovechar los atributos de validación nativos (`required`, `minlength`, `pattern`, etc.) antes de recurrir a JavaScript.

## Recursos
- [MDN - Elemento input](https://developer.mozilla.org/es/docs/Web/HTML/Element/input)
- [MDN - Tipos de input](https://developer.mozilla.org/es/docs/Web/HTML/Element/input#tipos_de_input)
- [MDN - Atributo type](https://developer.mozilla.org/es/docs/Web/HTML/Element/input#attr-type)
