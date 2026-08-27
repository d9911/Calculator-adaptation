English | [Español](README.es.md) | [Русский](README.ru.md)

# Fluid Font Calculator

A browser calculator for generating a CSS `calc()` expression for fluid font sizes and visualising the relationship between screen width and font size.

## Web address

[calculator.d9911.org](https://calculator.d9911.org/)

## Features

- Creates a `font-size: calc(...)` expression from minimum and maximum viewport widths and font sizes.
- Validates the entered ranges and draws the resulting line on a responsive canvas chart.
- Saves the four input values in `localStorage`; **Reset** restores defaults and saves those default values.
- Provides light and dark themes and a Russian/English interface.

## Usage

1. Enter the minimum and maximum screen widths, then the minimum and maximum font sizes.
2. Use the generated expression in your CSS.
3. Adjust the values at any time or select **Reset** to restore the defaults.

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

## License

Distribution terms are provided in [LICENSE](LICENSE).

## Author

Denis Gutsuliak ([d9911.org](https://d9911.org/)).
