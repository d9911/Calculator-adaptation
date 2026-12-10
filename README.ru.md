# Fluid Font Calculator

<img src="image/android-chrome-192x192.png" alt="Fluid Font Calculator icon" width="96">

[English](README.md) · [Русский](README.ru.md) · [Español](README.es.md)

![JavaScript vanilla](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![UI HTML & CSS](https://img.shields.io/badge/UI-HTML%20%26%20CSS-E34F26?logo=html5&logoColor=white)
![Chart Canvas API](https://img.shields.io/badge/Chart-Canvas%20API-4472C4)
[![Check](https://github.com/d9911/Calculator-adaptation/actions/workflows/check.yml/badge.svg)](https://github.com/d9911/Calculator-adaptation/actions/workflows/check.yml)

Браузерный калькулятор для генерации CSS-выражения `calc()` для адаптивного размера шрифта и визуализации связи между шириной экрана и размером шрифта.

**Онлайн:** [calculator-adaptation.d9911.org](https://calculator-adaptation.d9911.org/)

![Интерфейс Fluid Font Calculator](docs/screenshot.png)

## Возможности

- Создаёт выражение `font-size: calc(...)` по минимальной и максимальной ширине окна и размерам шрифта.
- Проверяет введённые диапазоны и рисует получившуюся линию на адаптивном графике Canvas.
- Сохраняет четыре входных значения в `localStorage`; **Сбросить** восстанавливает значения по умолчанию и сохраняет их.
- Поддерживает светлую и тёмную темы, а также русский и английский интерфейс.

## Локальный запуск

Это статический сайт. В корне репозитория запустите любой статический HTTP-сервер, например:

```bash
python3 -m http.server 8000
```

Затем откройте [http://localhost:8000](http://localhost:8000).

## Структура

```text
index.html       разметка приложения
styles.css       стили интерфейса
script.js        логика калькулятора, графика, темы и языка
image/           иконки и манифест веб-приложения
```

## Технологии

HTML, CSS, JavaScript, Canvas API и Web Storage API.

## Автор

Denis Gutsuliak ([d9911.org](https://d9911.org/)).

## Лицензия

Полные условия — в файле [LICENSE](LICENSE).

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
