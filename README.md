# Sofia Snow Map 2026/2027 — Beta 6 (OpenStreetMap)

Тестова версия върху копие на Beta 5. Оригиналът и публикуваният сайт не са променени.

- Основен фон: класическият OpenStreetMap през Leaflet, без промяна на записите, търсачката, филтрите или геометрията на избраната улица.
- „Приглушен фон“ намалява наситеността само на фоновата карта. Маркерите и линиите остават непроменени.
- При отказ на основния сървър се пробват досегашните фонове от Beta 5: OpenStreetMap France HOT и OpenStreetMap Deutschland.
- Архивът съдържа вградените 7 910 записа, отделните JSON файлове и 24-те оригинални Excel плана.

## Локален преглед

Разархивирай целия ZIP. За да видиш класическия фон, отвори сайта през HTTP, например като пуснеш в папката `sofia-snow-map` командата `python -m http.server 8000` и отвориш `http://localhost:8000`. При директно отваряне на `index.html` от файловата система се предпочита резервният фон, тъй като браузърът не изпраща същия уеб реферер. И в двата случая е нужна интернет връзка за фоновата карта.

## Publish with GitHub Pages
1. Create a GitHub repository, e.g. `sofia-snow-map`.
2. Upload `index.html` to the repository root. You may also upload `data.json`, `contractors.json`, and `source_plans/` for transparency and future development; the current HTML does not require these sibling files to load.
3. In Settings → Pages choose Deploy from a branch → `main` → `/ (root)`.
4. Wait for GitHub Pages to publish the site.

## Използване на OpenStreetMap

[Правила за картографските плочки](https://operations.osmfoundation.org/policies/tiles/): остави видимо авторското обозначение и нормалното кеширане на браузъра, не изтегляй плочки предварително или масово. Услугата е без гаранция за наличност; за натоварено публично приложение използвай подходящ OSM доставчик. [Докладвай грешка в основната карта](https://www.openstreetmap.org/fixthemap).

## Notes
- Internet is required for Leaflet CDN, map tiles, Nominatim geocoding and Overpass street geometry.
- The source plans are retained in `source_plans/` for traceability.
- A record's planned attributes are shown even if geocoding cannot find a reliable map location.
- Contractor mapping is a separate dataset and should be treated according to each record's status and source note.
