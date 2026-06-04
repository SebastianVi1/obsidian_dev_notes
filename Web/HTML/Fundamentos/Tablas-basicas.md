---
title: "Tablas Básicas"
categoria: HTML
subcategoria: Fundamentos
nivel: basico
fecha: 2026-06-03
tags: [html, tablas, table, thead, tbody, tr, td, th]
---

# Tablas Básicas

## ¿Qué es?

Una tabla HTML (`<table>`) organiza datos en filas y columnas, ideal para mostrar información tabular como horarios, precios, resultados o comparativas. No debe usarse para maquetar el diseño de una página (práctica obsoleta y problemática para la accesibilidad). Su propósito es exclusivamente semántico: representar datos que naturalmente pertenecen a una cuadrícula.

La estructura moderna de una tabla incluye `<thead>` para el encabezado de columnas, `<tbody>` para el cuerpo de datos, y opcionalmente `<tfoot>` para totales o resúmenes. Cada fila se define con `<tr>` (table row). Las celdas de encabezado usan `<th>` (table header) y las celdas de datos usan `<td>` (table data). El atributo `scope` en `<th>` indica si el encabezado aplica a una columna (`col`) o fila (`row`), lo cual es crucial para lectores de pantalla.

## Sintaxis

```html
<table>
    <caption>Ventas trimestrales 2026</caption>
    <thead>
        <tr>
            <th scope="col">Producto</th>
            <th scope="col">Q1</th>
            <th scope="col">Q2</th>
            <th scope="col">Q3</th>
            <th scope="col">Q4</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Zapatillas</th>
            <td>120</td>
            <td>145</td>
            <td>160</td>
            <td>200</td>
        </tr>
        <tr>
            <th scope="row">Camisetas</th>
            <td>80</td>
            <td>95</td>
            <td>110</td>
            <td>130</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <th scope="row">Total</th>
            <td>200</td>
            <td>240</td>
            <td>270</td>
            <td>330</td>
        </tr>
    </tfoot>
</table>
```

## Ejemplo práctico

Un horario de clases representado con una tabla accesible:

```html
<table>
    <caption>Horario de Clases — Semestre 2026-A</caption>
    <thead>
        <tr>
            <th scope="col">Hora</th>
            <th scope="col">Lunes</th>
            <th scope="col">Martes</th>
            <th scope="col">Miércoles</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">08:00 - 10:00</th>
            <td>Matemáticas</td>
            <td>Física</td>
            <td>Matemáticas</td>
        </tr>
        <tr>
            <th scope="row">10:00 - 12:00</th>
            <td>Programación</td>
            <td>Programación</td>
            <td>Laboratorio</td>
        </tr>
    </tbody>
</table>
```

## Buenas prácticas

- Usar `<caption>` para describir el contenido de la tabla, facilitando la comprensión a todos los usuarios.
- Definir correctamente los atributos `scope="col"` o `scope="row"` en cada `<th>` para que los lectores de pantalla asocien celdas con sus encabezados.
- No usar tablas vacías o con celdas fusionadas complejas que dificulten la navegación asistiva.
- Evitar anidar tablas dentro de otras tablas; si la estructura es muy compleja, considerar dividir los datos en múltiples tablas independientes.

## Recursos
- [MDN - Elemento table](https://developer.mozilla.org/es/docs/Web/HTML/Element/table)
- [MDN - Conceptos básicos de tablas HTML](https://developer.mozilla.org/es/docs/Learn/HTML/Tables/Basics)
- [MDN - Elemento caption](https://developer.mozilla.org/es/docs/Web/HTML/Element/caption)
