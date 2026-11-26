# swcasimiro Plugins for DaVinci Resolve

![swcasimiro Plugins](assets/swcasimiro%20Plugins.png)

Универсальный all-in-one плагин (Fusion Macro) для **DaVinci Resolve**, объединяющий популярные визуальные эффекты, анимации и тряски в стиле Adobe Premiere Pro (Mister Horse, Sapphire, Twitch, BCC, Film Impact).

## Возможности (7 модулей в одном плагине)

Каждый модуль включается отдельной галочкой и настраивается прямо в **Inspector**:

1. **✦ GLOW** — двухслойный оптический блум (плотное ядро + широкий воздушный ореол).
2. **☀ LIGHT RAYS** — радиальные лучи света с настройкой длины, центра и яркости.
3. **◧ COLOR GRADIENT** — плавный двухцветный градиент с выбором двух цветов и вращением угла (`Angle`).
4. **▢ ROUNDED CORNERS** — скругление углов для видео, фото и вставок (радиус, ширина/высота, позиция, мягкость).
5. **▶ ANIMATION (In / Out)** — независимые анимации появления и ухода (отдельные чекбоксы, длительность в кадрах, сила и Motion Blur):
   - Pop Bounce, Slide Up/Down/Left/Right, Zoom Slam, Elastic Tilt, Spin, Cinematic Blur Fade, Loop Shake & Float.
6. **⚡ CAMERA SHAKE (Adobe Pack)** — 10 встроенных стилей тряски (Sapphire S_Shake, Handheld, Impact Hit, Earthquake, Twitch/Glitch, Horizontal Whip, Vertical Bass, Zoom Pump, Wiggle, Micro Tension) с Auto-Zoom от чёрных краёв.
7. **★ ADOBE FX EXTRAS** — RGB Split (Twitch), Impact Flash (Sapphire), Radial Zoom Blur (BCC), Cinema Vignette (Lumetri).

## Установка

1. Скачай готовый файл **`swcasimiro Plugins.drfx`** из раздела **[Releases](https://github.com/swcasimiro/swcasimiro_davinci_plugins/releases)**.
2. Дважды кликни по `swcasimiro Plugins.drfx` → **Install**.
3. Перезапусти DaVinci Resolve.
4. Открой **Effects → Effects → swcasimiro Plugins → swcasimiro Plugins** и перетащи на клип, текст или Adjustment Clip.

## Структура репозитория

- `src/swcasimiro Plugins.setting` — исходный код Fusion-макроса.
- `assets/swcasimiro Plugins.png` — обложка / иконка плагина.

---
*Created by [swcasimiro](https://github.com/swcasimiro)*
