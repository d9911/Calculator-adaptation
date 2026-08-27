[English](README.md) | Español | [Русский](README.ru.md)

# Fluid Font Calculator

Una calculadora de navegador para generar una expresión CSS `calc()` para tamaños de fuente fluidos y visualizar la relación entre el ancho de pantalla y el tamaño de fuente.

## Dirección web

[calculator.d9911.org](https://calculator.d9911.org/)

## Funciones

- Crea una expresión `font-size: calc(...)` a partir de los anchos mínimo y máximo de la ventana y de los tamaños de fuente.
- Valida los rangos introducidos y dibuja la línea resultante en un gráfico Canvas adaptable.
- Guarda los cuatro valores de entrada en `localStorage`; **Restablecer** recupera los valores predeterminados y los guarda.
- Ofrece temas claro y oscuro y una interfaz en ruso e inglés.

## Uso

1. Introduce los anchos mínimo y máximo de pantalla y después los tamaños de fuente mínimo y máximo.
2. Usa la expresión generada en tu CSS.
3. Ajusta los valores en cualquier momento o selecciona **Restablecer** para recuperar los valores predeterminados.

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

## Licencia

Los términos de distribución se indican en [LICENSE](LICENSE).

## Autor

Denis Gutsuliak ([d9911.org](https://d9911.org/)).
