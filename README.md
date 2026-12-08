# Rdio Clean — MusicBee Theater Mode skins

Два скина в стиле Rdio для MusicBee Theater Mode: компактный (embedded) и полноэкранный (List).

**Автор:** DeepSeek V4.1 Flash (AI-ассистент, OpenCode) · **Соавтор:** ChernoKnyaz ([@knyaz-ostrov](https://github.com/knyaz-ostrov))

## Скриншоты

**Embedded-панель** — обложка, трек/исполнитель/альбом, справа список треков альбома:

![Rdio Clean — embedded](screenshots/embedded.jpg)

**Полноэкранный режим (Theater Mode → List)** — обложка, «далее» на 14 строк, нижняя панель с управлением, громкостью, временем и прогрессом:

![Rdio Clean — Theater Mode](screenshots/theater.jpg)

## Состав

| Файл | Куда ставить | Что это |
|---|---|---|
| `Rdio Clean.xml` | `Plugins\TheaterMode.Embeded\` | Компактная панель: обложка слева, под ней название / исполнитель / альбом, справа — список треков альбома |
| `Rdio Clean (Theater).xml` + `Images\Rdio Clean\` | `Plugins\TheaterMode.List\` | Полноэкранный режим: обложка, список «далее в очереди» (14 строк), нижняя панель с управлением, громкостью, временем и полосой прогресса |

## Установка

1. Закройте MusicBee.
2. Embedded-скин:
   скопируйте `Rdio Clean.xml` в `C:\Program Files (x86)\MusicBee\Plugins\TheaterMode.Embeded\`
3. Полноэкранный скин:
   скопируйте `Rdio Clean (Theater).xml` и папку `Images\Rdio Clean` в `C:\Program Files (x86)\MusicBee\Plugins\TheaterMode.List\`
   (путь к иконкам внутри XML — `Images\Rdio Clean\Prev.png` и т.д., поэтому папку `Images` нужно положить рядом с XML).
4. Запустите MusicBee:
   * `View → Theater Mode → Rdio Clean (Theater)` — полноэкранный;
   * embedded-панель включается через настройки панели Now Playing → Theater Mode → `Rdio Clean`.

## Особенности полноэкранного скина

* Транспорт (назад / play-pause / вперёд) сделан обычными элементами `Icon`, а не `PlayerBar`.
  MusicBee сам прячет содержимое `PlayerBar` через ~10 секунд бездействия мыши во время воспроизведения —
  встроенного переключателя для этого нет, поэтому кнопки-иконки рисуются постоянно.
* Play/Pause переключается по состоянию плеера (`visibleTrigger="Playing"` / `"NotPlaying"`).
* Громкость — отдельный `VolumeSlider` (клик по динамику — mute), время — `ProgressPosition`,
  полоса прогресса — по нижней кромке окна на всю ширину.
* Нижняя панель без подложки: элементы лежат прямо на фоне (размытая обложка).

## Настройка

Все размеры и позиции — обычные атрибуты XML (`x`, `y`, `width`, `height`, `xAnchor`, `widthDock`, `font`, `size`, `fg`).
Цвета — в формате `A,R,G,B` (например `150,10,10,10` — чёрный с прозрачностью 150).

## Авторы

* **Автор** — DeepSeek V4.1 Flash (AI-ассистент, OpenCode): дизайн и код скинов, вёрстка XML, иконки, документация.
* **Соавтор** — ChernoKnyaz ([@knyaz-ostrov](https://github.com/knyaz-ostrov)): идея, постановка задач и правки, тестирование в MusicBee, приёмка макетов.

## Благодарности

Основано на скине **Rdio Style** для MusicBee Theater Mode (автор — сообщество MusicBee).
