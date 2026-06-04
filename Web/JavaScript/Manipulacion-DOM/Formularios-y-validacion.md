---
title: "Formularios y Validacion"
categoria: JavaScript
subcategoria: Manipulacion-DOM
nivel: intermedio
fecha: 2026-06-03
tags: [formularios, validacion, FormData, constraint-validation, HTML5]
---

# Formularios y Validacion

## ¿Qué es?

Los formularios HTML pueden manipularse via JavaScript para leer valores, validar datos y controlar el envio. El DOM expone los formularios via `document.forms`, y cada campo tiene propiedades como `value`, `checked`, `selectedIndex` y eventos como `input`, `change`, `submit` y `invalid`.

`FormData` es una interfaz que construye automaticamente un conjunto de pares clave/valor con los campos del formulario, incluyendo archivos. Es ideal para enviar datos via `fetch` (especialmente con `multipart/form-data`). Puede construirse desde un `<form>` (`new FormData(form)`) o incrementalmente con `.append()`.

La Constraint Validation API (API de validacion de restricciones) permite validar formularios nativamente usando atributos HTML5 (`required`, `pattern`, `minlength`, `maxlength`, `min`, `max`, `type`) y metodos JavaScript como `checkValidity()`, `reportValidity()`, `setCustomValidity()`. La pseudo-clase `:invalid` y la propiedad `validationMessage` permiten personalizar mensajes y estilos de error.

## Sintaxis

```javascript
const form = document.querySelector("#miFormulario");

// Leer campos
const nombre = form.elements["nombre"].value;
const email = form.elements["email"].value;
const acepta = form.elements["terminos"].checked;
const pais = form.elements["pais"].value; // select

// FormData: construccion automatica
form.addEventListener("submit", (event) => {
    event.preventDefault(); // evita recarga de pagina
    const formData = new FormData(form);

    // Enviar con fetch
    fetch("/api/contacto", {
        method: "POST",
        body: formData // headers Content-Type se auto-configura
    })
        .then(res => res.json())
        .then(data => console.log("Enviado:", data))
        .catch(err => console.error("Error:", err));
});

// FormData manual
const datos = new FormData();
datos.append("nombre", "Juan");
datos.append("archivo", fileInput.files[0]);

// Constraint Validation API
const inputEmail = document.querySelector('input[type="email"]');

inputEmail.addEventListener("input", () => {
    const valido = inputEmail.checkValidity();
    if (!valido) {
        inputEmail.setCustomValidity("Ingresa un correo valido");
    } else {
        inputEmail.setCustomValidity(""); // limpiar mensaje personalizado
    }
});

// Validacion en submit
form.addEventListener("submit", (event) => {
    if (!form.checkValidity()) {
        event.preventDefault();
        form.reportValidity(); // muestra mensajes nativos del navegador
        return;
    }
    // Proceder con envio
});

// Validacion personalizada de todo el form
function validarFormulario(form) {
    const errores = [];
    if (form.nombre.value.trim().length < 3) errores.push("Nombre muy corto");
    if (!/^\S+@\S+\.\S+$/.test(form.email.value)) errores.push("Email invalido");
    if (!form.terminos.checked) errores.push("Debe aceptar los terminos");
    return errores;
}
```

## Ejemplo práctico

Formulario de registro en 3 pasos (wizard): validar cada paso con `checkValidity()`, mostrar resumen al final, y enviar todo via `fetch` con `FormData`. Mostrar errores inline usando `setCustomValidity` y estilos con `:invalid`.

## Errores comunes

- Olvidar `event.preventDefault()` en el submit y que la pagina se recargue.
- Usar `innerText` en lugar de `value` para leer campos de formulario.
- No limpiar `setCustomValidity("")` despues de que el error se corrige, dejando el campo en estado invalido permanente.

## Recursos
- [MDN - FormData](https://developer.mozilla.org/es/docs/Web/API/FormData)
- [MDN - Validacion de formularios](https://developer.mozilla.org/es/docs/Learn/Forms/Form_validation)
- [MDN - Constraint validation API](https://developer.mozilla.org/es/docs/Web/API/Constraint_validation)
- [JavaScript.info - Formularios](https://javascript.info/form-elements)
