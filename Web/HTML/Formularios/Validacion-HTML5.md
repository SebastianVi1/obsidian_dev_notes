---
title: "Validación HTML5"
categoria: HTML
subcategoria: Formularios
nivel: intermedio
fecha: 2026-06-03
tags: [html, formularios, validacion, required, pattern, html5]
---

# Validación HTML5

## ¿Qué es?

La validación HTML5 es un mecanismo nativo del navegador que permite verificar los datos ingresados por el usuario antes de enviar un formulario, sin necesidad de JavaScript. Se configura mediante atributos específicos en los elementos de formulario, y el navegador muestra mensajes de error automáticos (cuyo texto y estilo varían según el navegador y el idioma del sistema).

Los atributos principales de validación son: `required` (el campo no puede estar vacío), `pattern` (el valor debe coincidir con una expresión regular), `min` y `max` (valores numéricos mínimos y máximos), `minlength` y `maxlength` (longitud de texto mínima y máxima), `step` (incremento válido para números), y los tipos de input especializados (`email`, `url`, `number`, `date`) que incorporan su propia validación semántica.

Es importante entender que la validación del lado del cliente (HTML5 + JavaScript) es una ayuda para la experiencia de usuario, pero nunca sustituye la validación del lado del servidor. Un atacante puede eludir fácilmente la validación del navegador. Además, se debe complementar con mensajes de error personalizados y accesibles, ya que los mensajes por defecto del navegador pueden no ser suficientemente descriptivos o no anunciarse correctamente con lectores de pantalla.

## Sintaxis

```html
<form novalidate>
    <!-- Campo requerido -->
    <label for="nombre">Nombre *</label>
    <input type="text" id="nombre" name="nombre" required>

    <!-- Validación de longitud -->
    <label for="username">Usuario</label>
    <input type="text" id="username" name="username"
           minlength="4" maxlength="20" required>

    <!-- Validación con expresión regular (pattern) -->
    <label for="codigo">Código postal (5 dígitos)</label>
    <input type="text" id="codigo" name="codigo"
           pattern="\d{5}" required
           title="Debe contener exactamente 5 dígitos">

    <!-- Validación numérica con min, max, step -->
    <label for="cantidad">Cantidad (1-100)</label>
    <input type="number" id="cantidad" name="cantidad"
           min="1" max="100" step="1" required>

    <!-- Validación de tipo email -->
    <label for="email">Correo electrónico *</label>
    <input type="email" id="email" name="email"
           required placeholder="usuario@dominio.com">

    <!-- Validación de URL -->
    <label for="web">Sitio web</label>
    <input type="url" id="web" name="web"
           placeholder="https://ejemplo.com">

    <button type="submit">Enviar</button>
</form>
```

## Ejemplo práctico

Un formulario de registro con validación HTML5 y mensajes de error personalizados vía JavaScript (usando la API de validación de restricciones):

```html
<form id="registro" novalidate>
    <label for="pass">Contraseña</label>
    <input type="password" id="pass" name="pass"
           minlength="8" required
           pattern="^(?=.*[A-Z])(?=.*\d).{8,}$"
           title="Mínimo 8 caracteres, al menos una mayúscula y un número">
    <span id="pass-error" role="alert"></span>

    <label for="edad">Edad</label>
    <input type="number" id="edad" name="edad" min="18" max="120" required>

    <button type="submit">Crear cuenta</button>
</form>

<script>
const form = document.getElementById('registro');
const pass = document.getElementById('pass');
const passError = document.getElementById('pass-error');

pass.addEventListener('input', () => {
    if (pass.validity.tooShort) {
        passError.textContent = `Faltan ${8 - pass.value.length} caracteres.`;
    } else if (pass.validity.patternMismatch) {
        passError.textContent = 'Debe incluir al menos una mayúscula y un número.';
    } else {
        passError.textContent = '';
    }
});

form.addEventListener('submit', (e) => {
    if (!form.checkValidity()) {
        e.preventDefault();
        passError.textContent = 'Por favor corrige los errores antes de enviar.';
    }
});
</script>
```

## Buenas prácticas

- Usar el atributo `novalidate` en el formulario si se implementa validación personalizada con JavaScript, para evitar el doble mensaje (nativo + personalizado).
- Proporcionar mensajes de error claros y específicos mediante la API `setCustomValidity()` o `aria-describedby`.
- Validar siempre del lado del servidor; la validación HTML5 es una mejora de UX, no una medida de seguridad.
- El atributo `title` en inputs con `pattern` sirve como tooltip con instrucciones, pero no debe ser el único medio para comunicar el formato esperado.
- Usar `:invalid` y `:valid` en CSS para dar feedback visual inmediato al usuario mientras completa el formulario.

## Recursos
- [MDN - Validación de formularios HTML5](https://developer.mozilla.org/es/docs/Learn/Forms/Form_validation)
- [MDN - API de validación de restricciones](https://developer.mozilla.org/es/docs/Web/HTML/Constraint_validation)
- [MDN - Atributo pattern](https://developer.mozilla.org/es/docs/Web/HTML/Attributes/pattern)
