# vesti-lab10 — динамічні медіакомпоненти та JS-бібліотеки через CDN

Лабораторна робота №10 (НУ «Львівська політехніка», ПП-24). Проєкт Vesti — персональний цифровий гардероб.

## Що зроблено
- **Swiper 11** — слайдер відгуків (5 слайдів, loop, autoplay 3500 мс з паузою при наведенні, клікабельна пагінація, стрілки, breakpoints 1 / 2 / 3 слайди на 320 / 768 / 1024 px, кнопка «Пауза»).
- **Fancybox 5.0** — галерея з 3 зображень (`data-fancybox="vesti-gallery"`, `data-caption`, fade-перехід, Panzoom maxScale 3).
- **Typed.js 2.0.12** — ефект друку в hero (3 слогани, typeSpeed 50, backSpeed 30, loop).
- Стилі плагінів — у `<head>`, скрипти — перед `</body>`, ініціалізація у `js/main.js` всередині `DOMContentLoaded`.
- Форма зворотного зв'язку з ЛР9 збережена.

## Структура
- `index.html` — лендинг (секції `#gallery`, `#reviews`, hero)
- `js/main.js` — ініціалізація Swiper / Fancybox / Typed.js
- `js/app.js`, `assets/js/validation.js` — меню, відкладене завантаження медіа, валідація форми
- `css/tailwind.css` — зібраний Tailwind (`tools/input.css`, `tailwind.config.cjs`)

## CDN
- https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.(css|js)
- https://cdn.jsdelivr.net/npm/@fancyapps/ui@5.0/dist/fancybox/fancybox.(css|umd.js)
- https://cdn.jsdelivr.net/npm/typed.js@2.0.12

## Збирання CSS
`npx tailwindcss -c tailwind.config.cjs -i tools/input.css -o css/tailwind.css --minify`

## Важливо
Бекенду немає: форма — імітація. Аватари відгуків — ілюстрації з ініціалами; відгуки навчальні.
