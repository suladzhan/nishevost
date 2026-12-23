# Чужие ассеты: что, чьё, где

Правило: в `public/` лежат только используемые файлы, у каждого источника здесь есть строка. Атласы собирает
`scripts/build-atlas.py` из исходников, которых в репозитории нет (`assets for ui/` — в `.gitignore`).

## Картинки: `public/art/*.png`

| Что в атласе | Исходный файл | Автор | Лицензия | Где используется |
|---|---|---|---|---|
| Шахтёр `m_*` (тело, штаны, ботинки, рубаха, волосы; каска и борода дорисованы), взмах `slash` | GandalfHardcore Character Asset Pack: Male Skin1, Blue Pants, Boots, orange Shirt v2, Male Hair3, Male Sword | GandalfHardcore | Лицензия набора: можно использовать и менять в игре; нельзя распространять файлы, печатать, использовать в NFT, обучении ИИ и инструментах для разработки игр | `src/scene.ts` |
| Факелы, костёр (перекрашен), руда, доски, ящики, бочки, брёвна, палатка, пень, новогодняя ёлка, облака, солнце, кромка пола `rimB` (перекрашивается под слой) | GandalfHardcore FREE Platformer Assets: Torch, Campfire sheet, Ores, Decor, Other Tiles1, Floor Tiles1, cloud2–4, sun, Christmas tree | GandalfHardcore | та же | `src/scene.ts`, `src/art.ts` |
| Небо, дальний и ближний лес, трава, ели, цветущее дерево и берёза весной (листва перекрашена), кусты, камни, тыквы осенью — четыре сезона | GandalfHardcore FREE Platformer Assets: Background layers (Normal, Autumn, Winter), Pine Trees, Flowering Tree, Birch1, Decor, Floor Tiles1 | GandalfHardcore | та же | `src/scene.ts` |
| Сапфир, слиток, алмаз, уголь, сундук, ключ, динамит, вагонетка | [Minery Icons!](https://opengameart.org/content/minery-icons), копия — `assets-src/minery/` | thekingphoenix | CC0 | находки и предметы пещер |

Логотип `public/logo.webp` и иконки (`favicon.png`, `icon-*.png`, `apple-touch-icon.png`) — своя 3D-сцена, собранная кодом
в Blender (`scripts/make-logo.py`, рендеры в `assets-src/logo/`, файлы для сайта — `scripts/make-icons.py`). Буквы
логотипа — шрифт [Russo One](https://fonts.google.com/specimen/Russo+One), SIL Open Font License 1.1.

`public/og.png` (картинка для ссылок) — свой рисунок: логотип и разрез недр из `src/cut.ts`, собирает `scripts/make-og.mjs`. Картинка
результата, которую сохраняет игрок, — тоже только свой рисунок (`src/card.ts`): файлов набора в ней нет.

Порода, пещеры, крепь, кирка, фонарь, осколки, самоцветы россыпи, значки руд и находки „червяк, кость, амфора, аммонит, тарелка,
искра ядра“ — свои, рисуются кодом: `src/terrain.ts`, `src/art.ts`.

## Звуки: `public/sfx/*.mp3`

Все — [Kenney](https://kenney.nl), CC0; переведены в моно mp3. Проигрывает `src/sound.ts`.

| Файлы | Набор |
|---|---|
| `hit*` (impactMining), `wood*` (impactPlank_medium), `gem*` (impactGlass_light), `land*` (impactSoft_heavy), `bell` (impactBell_heavy), `snow*`, `grass*` (footstep) | [Impact Sounds](https://kenney.nl/assets/impact-sounds) |
| `find`, `done` (confirmation), `click`, `miss` (error), `tick`, `timeout` (minimize) | [Interface Sounds](https://kenney.nl/assets/interface-sounds) |
| `coins` (handleCoins), `sit` (cloth1) | [RPG Audio](https://kenney.nl/assets/rpg-audio) |

## Шрифты

Rubik (текст) и Russo One (заголовки, кнопки, цифры) — SIL Open Font License 1.1, через пакеты `@fontsource/*`.

## Данные

Ответы — [Wikidata](https://www.wikidata.org/) (CC0; большие таблицы — через [QLever](https://qlever.dev/wikidata)) и свои списки; известность — [статистика просмотров русской Википедии](https://dumps.wikimedia.org/) (CC0), перенаправления — таблицы оттуда же.
