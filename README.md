# Молния-детектор

Приложение, которое по паузе между вспышкой и громом показывает на карте расстояние до грозы и сектор, где била молния.

Сайт: https://mixa008.github.io/Lightning-Detector/
Веб-версия для iPhone и любых телефонов: https://mixa008.github.io/Lightning-Detector/app/

## Что в репозитории

- `index.html` — одностраничный сайт (HTML, CSS и JavaScript в одном файле, сборка не нужна).
- `app/` — веб-версия приложения (PWA): `index.html`, `manifest.webmanifest`, `sw.js` (офлайн-кэш), иконки.
- `.nojekyll` — отключает обработку Jekyll на GitHub Pages.

## Как изменить

- Ссылка на скачивание APK задана переменной `APK_URL` в скрипте в конце `index.html`.
- Карта веб-версии: MapLibre GL JS (с jsDelivr) и бесплатные карты OpenStreetMap (OpenFreeMap).
- После правок в `app/index.html` увеличьте номер версии кэша `V` в `app/sw.js`, чтобы телефоны подтянули обновление.

Приложение не заменяет официальные штормовые предупреждения.
