# Fluid Font Calculator

<img src="image/android-chrome-192x192.png" alt="Fluid Font Calculator icon" width="96">

[English](README.md) · [Русский](README.ru.md) · [Español](README.es.md)

![JavaScript vanilla](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![UI HTML & CSS](https://img.shields.io/badge/UI-HTML%20%26%20CSS-E34F26?logo=html5&logoColor=white)
![Chart Canvas API](https://img.shields.io/badge/Chart-Canvas%20API-4472C4)
[![Check](https://github.com/d9911/Calculator-adaptation/actions/workflows/check.yml/badge.svg)](https://github.com/d9911/Calculator-adaptation/actions/workflows/check.yml)

A browser calculator for generating a CSS `calc()` expression for fluid font sizes and visualising the relationship between screen width and font size.

**Live:** [calculator-adaptation.d9911.org](https://calculator-adaptation.d9911.org/)

![Fluid Font Calculator interface](docs/screenshot.png)

## Features

- Creates a `font-size: calc(...)` expression from minimum and maximum viewport widths and font sizes.
- Validates the entered ranges and draws the resulting line on a responsive canvas chart.
- Saves the four input values in `localStorage`; **Reset** restores defaults and saves those default values.
- Provides light and dark themes and a Russian/English interface.

## Run locally

This is a static site. From the repository root, serve the files with any static HTTP server, for example:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Structure

```text
index.html       application markup
styles.css       interface styles
script.js        calculator, chart, theme, and language logic
image/           icons and web app manifest
```

## Technologies

HTML, CSS, JavaScript, Canvas API, and Web Storage API.

## Author

Denis Gutsuliak ([d9911.org](https://d9911.org/)).

## License

Read the complete terms in [LICENSE](LICENSE).

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
