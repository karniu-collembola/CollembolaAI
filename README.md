# CollembolaAI — интерактивная карта

Сайт проекта «CollembolaAI: цифровой мониторинг биоразнообразия университетского кампуса на основе концепции Nature-Based Solutions» (внутренний грант КарНИУ им. академика Е.А. Букетова № 35-ВГ-26).

## Как опубликовать на GitHub Pages
1. Создайте репозиторий `CollembolaAI` (Public).
2. Add file → Upload files → перетащите ВСЁ содержимое этой папки (index.html, soils.html, data.js, папки img, vouchers, leaflet) → Commit changes.
3. Settings → Pages → Source: Deploy from a branch → Branch: `main`, папка `/ (root)` → Save.
4. Через 1–2 минуты сайт откроется по адресу `https://karniu-collembola.github.io/CollembolaAI/`.

## Страницы
- `index.html` — точки сбора, пробы, фото площадок, коллекция (RU/EN).
- `soils.html` — карта состояния почв: интегральный класс, QBS-c, жизненные формы, осень, ловушки (RU/EN).
Язык переключается кнопками RU/EN и запоминается; ссылка с `?lang=en` сразу открывает английскую версию.

## Как обновлять
- Данные точек и проб — файл `data.js` (сформирован из набора данных GBIF, DOI 10.15468/rse9zq).
- Фото площадок — папка `img`, микрофото ваучеров — папка `vouchers`.
- Тексты — в `index.html`.

## Лицензии
Данные и изображения — CC BY 4.0, © В.С. Абукенова, Ж.Ж. Блялова, Е.О. Шишкина, 2026.
Библиотека карты Leaflet 1.9.4 — BSD-2-Clause (см. leaflet/LICENSE).
Подложка: Esri World Imagery (Esri, Maxar, Earthstar Geographics); © участники OpenStreetMap.


## Страницы сайта

- `index.html` — точки сбора;
- `soils.html` — карта состояния почв;
- `summary.html` (+ `summary_data.js`) — сводка мониторинга: QBS-c по группам биотопов, классы I–IV, весна/осень, жизненные формы, доминанты, кривая накопления таксонов, сборы по месяцам. Данные для неё рассчитаны из набора GBIF версии 17.

## Как цитировать

Абукенова В.С., Блялова Ж.Ж., Шишкина Е.О. CollembolaAI: interactive map of Collembola sampling sites and biological soil condition on the campus of Buketov University (Karaganda, Kazakhstan), 2026. Version 1.0. Zenodo. https://doi.org/10.5281/zenodo.24933797
