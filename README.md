<p align="center">
  <a href="https://github.com/newfpv/yajarvis-plugin-telegram/releases/latest"><img src="assets/hero.png" alt="Telegram-бот — официальный плагин YaJarvis. Пишите или присылайте голосовые сообщения своему боту — Джарвис выполнит на колонке или ответит в чате." width="100%"></a>
</p>

<p align="center">
  <a href="#установка"><img src="assets/btn-install.png" height="44" alt="Установить из панели"></a>&nbsp;&nbsp;
  <a href="https://github.com/newfpv/yajarvis-plugin-telegram/releases/latest"><img src="assets/btn-release.png" height="44" alt="Последний релиз"></a>&nbsp;&nbsp;
  <a href="https://docs.neewfpv.com/yajarvis/"><img src="assets/btn-wiki.png" height="44" alt="Открыть Вики"></a>
</p>

<p align="center">
  <a href="https://github.com/newfpv/yajarvis-plugin-telegram/releases/latest"><img src="https://img.shields.io/github/v/release/newfpv/yajarvis-plugin-telegram?style=flat-square&amp;label=release&amp;color=23232e&amp;labelColor=14141b" alt="Последний релиз"></a>
  <a href="https://github.com/newfpv/yajarvis-plugin-telegram/actions/workflows/release.yml"><img src="https://img.shields.io/github/actions/workflow/status/newfpv/yajarvis-plugin-telegram/release.yml?style=flat-square&amp;label=build&amp;color=23232e&amp;labelColor=14141b" alt="Сборка"></a>
  <a href="https://github.com/newfpv/yajarvis-plugin-telegram/stargazers"><img src="https://img.shields.io/github/stars/newfpv/yajarvis-plugin-telegram?style=flat-square&amp;color=23232e&amp;labelColor=14141b" alt="Звёзды"></a>
  <img src="https://img.shields.io/badge/Lua_5.4-23232e?style=flat-square&amp;labelColor=14141b" alt="Lua">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-23232e?style=flat-square&amp;labelColor=14141b" alt="Лицензия MIT"></a>
</p>

<br>

<p align="center">
  <img src="assets/features.png" alt="Возможности плагина «Telegram-бот»" width="100%">
</p>

## Возможности

- Свой бот: токен от @BotFather — и Джарвис на связи в Telegram.
- Текстовые команды и голосовые сообщения (ГС) с выполнением действий на колонке.
- Доступ только для разрешённых Telegram ID.
- Сообщения с колонки в Telegram: «Джарвис, напиши в телеграм…».
- По желанию ответы звучат и из динамика колонки.

## Установка

1. Откройте панель колонки с [YaJarvis](https://github.com/newfpv/YaJarvis) 0.10.26 или новее.
2. «Плагины» → «Каталог» → «Telegram-бот» → «Установить».

Колонка сама скачает архив из [последнего релиза](https://github.com/newfpv/yajarvis-plugin-telegram/releases/latest), сверит контрольную сумму
и будет обновлять плагин, когда выйдет новая версия.

## Настройки

| Настройка | Что делает | По умолчанию |
|---|---|---|
| **Bot Token от @BotFather** | Создайте бота у @BotFather командой /newbot и вставьте токен сюда. Если Telegram не открывается напрямую — включите «Плагины» в Сервисы → VPN | — |
| **Разрешённые Telegram ID** | Числовые ID пользователей через запятую (узнать ID: напишите /start своему боту) | — |
| **Озвучивать ответы вслух на колонке** | Если включено, ответ на сообщение в Telegram также прозвучит из динамика колонки | выкл. |
| **Пауза между опросами (сек)** | Интервал опроса Telegram, от 1 до 60 секунд | 2 |

## Для разработчиков

```sh
luac -p main.lua                  # проверка синтаксиса (Lua 5.4)
```

Выпуск версии: поднимите `version` в `plugin.json`, поставьте тег `v<версия>` и отправьте его —
GitHub Actions соберёт архив, `SHA256SUMS` и опубликует релиз. Каталог плагинов берёт версию из
[`plugins/index.json`](https://github.com/newfpv/YaJarvis/blob/main/plugins/index.json) ядра — обновите её там же.

<p align="center"><sub>Официальный плагин <a href="https://github.com/newfpv/YaJarvis">YaJarvis</a> · MIT</sub></p>
