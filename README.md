# HarmoArp — готовые сборки

Гармонизатор и арпеджиатор правой руки из [RustHost](https://github.com/Murkirpus/RustHost-release) в виде VST3-плагина. Для Windows 10/11 x64, основной хост — Cubase 15.

![Окно HarmoArp](HarmoArp.png)

## Скачать

**[Releases](https://github.com/Murkirpus/HarmoArp-release/releases)** — файл `HarmoArp-<версия>-win64.zip`.

1. Закройте Cubase.
2. Скопируйте папку `HarmoArp.vst3` целиком в `C:\Program Files\Common Files\VST3`.
3. Запустите Cubase: плагин лежит в инструментах, производитель Murkir.

## Подключение

HarmoArp сам не звучит: он отдаёт ноты на дорожку с синтезатором.

1. Инструментальная дорожка с HarmoArp, вход — ваша MIDI-клавиатура.
2. Вторая дорожка со звуком: HALion, S-YXG50 или другой синтезатор. MIDI-вход — «HarmoArp – MIDI Out», канал — «Любой».
3. Включите мониторинг на обеих.

## Что умеет

- 17 типов гармонии: Duet, Trio, Block, Strum, Echo, Trill, терции по ладу, «Оркестр», свои голоса.
- Арпеджио: 13 рисунков, 35 готовых ритмов, редактор до 32 шагов.
- Гармония и арпеджио вместе, каждое на своём MIDI-канале.
- Аккорд левой рукой, с аккордовой дорожки Cubase или по тональности.
- Сцены A–D, которые переключаются автоматизацией.
- ИИ пишет сцены по описанию словами. Нужен свой ключ [OpenRouter](https://openrouter.ai/keys); Windows хранит его зашифрованным.
- Обмен сценами: файл `.harmoarp` или код для чата.

© 2026 Murkir. Лицензии сторонних библиотек лежат в архиве, в папке `licenses`. VST — торговая марка Steinberg Media Technologies GmbH.
