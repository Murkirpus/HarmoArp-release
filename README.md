# HarmoArp

**Русский** | [English](#english)

Гармонизатор, арпеджиатор и гитара для правой и левой руки в виде VST3-плагина. Вырос из [RustHost](https://github.com/Murkirpus/RustHost-release). Для Windows 10/11 x64, сделан для Cubase 15. Окно на русском и английском.

![Окно HarmoArp](HarmoArp.png)

## Скачать

**[Последняя версия](https://github.com/Murkirpus/HarmoArp-release/releases/latest)**: файл `HarmoArp-<версия>-win64.zip`. Внутри плагин и инструкции на двух языках.

1. Закройте Cubase.
2. Скопируйте папку `HarmoArp.vst3` целиком в `C:\Program Files\Common Files\VST3`.
3. Запустите Cubase. Плагин лежит в инструментах, производитель Murkir.

## Подключение

HarmoArp сам не звучит: он отдаёт ноты на дорожку с синтезатором.

1. Инструментальная дорожка с HarmoArp, вход: ваша MIDI-клавиатура.
2. Вторая дорожка со звуком: HALion, S-YXG50 или другой синтезатор. MIDI-вход «HarmoArp - MIDI Out», канал «Любой».
3. Включите мониторинг на обеих.

## Что умеет

- **Гармония:** 17 типов, среди них Duet, Trio, Block, Strum, Echo, Trill, терции по ладу, «Оркестр» и свои голоса.
- **Арпеджио:** 13 рисунков, 35 готовых ритмов, редактор до 32 шагов.
- **Гитара:** 112 рисунков боя и перебора, 20 стилей, настоящие аппликатуры и динамика к первой доле.
- **Случайный ритм** для арпеджио и гитары одной кнопкой, без интернета.
- **Сцены A–D** вступают с первой доли. Переключаются мышью, клавишами, педалью или автоматизацией.
- **Педаль sustain**, семь режимов: обычный, голоса по педали, тянуть гармонию, держать ритм, заморозить аккорд, сбивка и следующая сцена, удар гитары.
- **Сила нажатия:** пять кривых или постоянная сила, удобная для баяна и клавиш без динамики.
- **Аккорд** берётся левой рукой, с аккордовой дорожки Cubase, с отдельного MIDI-канала или по тональности.
- **Свой MIDI-канал** у мелодии, гармонии, арпеджио и гитары.
- **MIDI Learn** для сцен, кнопок и крутилок, работает и при закрытом окне.
- **Нейросеть** пишет сцены и ритмы по описанию. Нужен свой ключ [OpenRouter](https://openrouter.ai/keys), Windows хранит его зашифрованным. Цены моделей видны в настройках.
- **Мои ритмы:** удачный ритм гитары или арпеджио остаётся на полке для всех проектов.
- **Обмен:** сцены целиком или один ритм, файлом `.harmoarp` или кодом для чата.

![Полка «Мои ритмы»](HarmoArp-my-rhythms.png)

![Настройки: сила нажатия и педаль](HarmoArp-settings.png)

Подробнее в [статье на murkir.com](https://murkir.com/harmoarp-garmonizator-arpedzhiator-vst3-cubase).

## Автор

Виталий Литвинов, murkir@gmail.com, Telegram [@Murkir_Security](https://t.me/Murkir_Security). Сделано в Claude.

---

## English

A harmonizer, arpeggiator and guitar for live playing, as a VST3 plugin. It grew out of [RustHost](https://github.com/Murkirpus/RustHost-release). For Windows 10/11 x64, made for Cubase 15. The window is in Russian and English: use the RU | EN switch next to the name.

### Download

**[Latest version](https://github.com/Murkirpus/HarmoArp-release/releases/latest)**: the file `HarmoArp-<version>-win64.zip`. It holds the plugin and instructions in both languages.

1. Close Cubase.
2. Copy the whole `HarmoArp.vst3` folder to `C:\Program Files\Common Files\VST3`.
3. Start Cubase. The plugin is among the instruments, vendor Murkir.

### Routing

HarmoArp makes no sound itself: it sends notes to a track with a synth.

1. An instrument track with HarmoArp; its input is your MIDI keyboard.
2. A second track with a sound: HALion, S-YXG50 or any other synth. Its MIDI input is "HarmoArp - MIDI Out", its channel is "Any".
3. Turn on monitoring on both.

### Features

- **Harmony:** 17 types, including Duet, Trio, Block, Strum, Echo, Trill, thirds in the scale, Orchestra and custom voices.
- **Arpeggio:** 13 directions, 35 ready rhythms, an editor of up to 32 steps.
- **Guitar:** 112 strumming and picking patterns, 20 styles, real chord shapes and dynamics that lead to beat one.
- **Random rhythm** for arpeggio and guitar with one button, offline.
- **Scenes A–D** enter on beat one. Switch them with the mouse, keys, a pedal or automation.
- **Sustain pedal**, seven modes: normal, voices by pedal, sustain harmony, hold rhythm, freeze chord, fill and next scene, guitar strum.
- **Velocity:** five curves or a fixed velocity, handy for accordions and keys without dynamics.
- **The chord** comes from the left hand, the Cubase chord track, a separate MIDI channel or the key.
- **Separate MIDI channels** for melody, harmony, arpeggio and guitar.
- **MIDI Learn** for scenes, buttons and knobs, also with the window closed.
- **AI** writes scenes and rhythms from a description. You need your own [OpenRouter](https://openrouter.ai/keys) key; Windows keeps it encrypted. Model prices are shown in the settings.
- **My rhythms:** keep a good guitar or arpeggio rhythm on a shelf shared by all projects.
- **Sharing:** whole scenes or a single rhythm, as a `.harmoarp` file or a chat code.

### Author

Vitaliy Litvinov, murkir@gmail.com, Telegram [@Murkir_Security](https://t.me/Murkir_Security). Made with Claude.

---

© 2026 Murkir. Лицензии сторонних библиотек лежат в архиве, в папке `licenses`. Licenses of third-party libraries are in the `licenses` folder of the archive. VST is a trademark of Steinberg Media Technologies GmbH.
