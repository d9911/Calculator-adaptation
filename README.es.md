# Fluid Font Calculator

<img src="image/android-chrome-192x192.png" alt="Fluid Font Calculator icon" width="96">

[English](README.md) · [Русский](README.ru.md) · [Español](README.es.md)

![JavaScript vanilla](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![UI HTML & CSS](https://img.shields.io/badge/UI-HTML%20%26%20CSS-E34F26?logo=html5&logoColor=white)
![Chart Canvas API](https://img.shields.io/badge/Chart-Canvas%20API-4472C4)
[![Check](https://github.com/d9911/Calculator-adaptation/actions/workflows/check.yml/badge.svg)](https://github.com/d9911/Calculator-adaptation/actions/workflows/check.yml)

Una calculadora de navegador para generar una expresión CSS `calc()` para tamaños de fuente fluidos y visualizar la relación entre el ancho de pantalla y el tamaño de fuente.

**En línea:** [calculator-adaptation.d9911.org](https://calculator-adaptation.d9911.org/)

![Interfaz de Fluid Font Calculator](docs/screenshot.png)

## Funciones

- Crea una expresión `font-size: calc(...)` a partir de los anchos mínimo y máximo de la ventana y de los tamaños de fuente.
- Valida los rangos introducidos y dibuja la línea resultante en un gráfico Canvas adaptable.
- Guarda los cuatro valores de entrada en `localStorage`; **Restablecer** recupera los valores predeterminados y los guarda.
- Ofrece temas claro y oscuro y una interfaz en ruso e inglés.

## Ejecución local

Es un sitio estático. Desde la raíz del repositorio, sirve los archivos con cualquier servidor HTTP estático; por ejemplo:

```bash
python3 -m http.server 8000
```

Después abre [http://localhost:8000](http://localhost:8000).

## Estructura

```text
index.html       marcado de la aplicación
styles.css       estilos de la interfaz
script.js        lógica de calculadora, gráfico, tema e idioma
image/           iconos y manifiesto de aplicación web
```

## Tecnologías

HTML, CSS, JavaScript, Canvas API y Web Storage API.

## Autor

Denis Gutsuliak ([d9911.org](https://d9911.org/)).

## Licencia

Lee los términos completos en [LICENSE](LICENSE).

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
