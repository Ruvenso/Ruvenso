<div align="center">

<a href="https://github.com/Ruvenso/Ruvenso/releases/latest">
  <img src="assets/ruvenso-hero.png" alt="Ruvenso — локальный AI-воркбенч для работы с проектами" width="100%">
</a>

<br>

<a href="https://github.com/Ruvenso/Ruvenso/releases/latest">
  <img src="https://img.shields.io/github/v/release/Ruvenso/Ruvenso?style=flat-square&label=release&color=6f63c7&labelColor=1b1a22" alt="Последний релиз">
</a>
<img src="https://img.shields.io/badge/platform-Windows-6f63c7?style=flat-square&labelColor=1b1a22" alt="Windows">
<img src="https://img.shields.io/badge/models-BYOK-6f63c7?style=flat-square&labelColor=1b1a22" alt="BYOK">
<img src="https://img.shields.io/badge/interface-RU%20%2F%20EN-6f63c7?style=flat-square&labelColor=1b1a22" alt="RU / EN">
<a href="https://t.me/Ruvenso">
  <img src="https://img.shields.io/badge/Telegram-@Ruvenso-6f63c7?style=flat-square&logo=telegram&logoColor=white&labelColor=1b1a22" alt="Telegram">
</a>

<h3>Локальный AI-воркбенч для работы над проектами и файлами</h3>

<p>
Чат, файлы, терминал, Git и правки агента с подтверждением — в одном окне.<br>
Проект, история и ключи остаются на твоём компьютере.
</p>

<p>
  <a href="https://github.com/Ruvenso/Ruvenso/releases/latest"><b>Скачать для Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Ruvenso/Ruvenso/releases/tag/v0.1.2"><b>Что нового в 0.1.2</b></a>
  &nbsp;·&nbsp;
  <a href="https://t.me/Ruvenso"><b>Telegram</b></a>
</p>

</div>

---

> [!NOTE]
> **0.1.2 — ответ больше не обрывается на долгих размышлениях.**
> Таймаут ожидания увеличен с **90 секунд до 10 минут**. Пока провайдер присылает данные или keep-alive, ожидание продлевается автоматически — модель может думать столько, сколько нужно.

## Что внутри

| Возможность | Что это даёт |
| :--- | :--- |
| **Агент с подтверждением** | Режимы «Спросить / План / Агент», план задач TODO, diff перед применением и откат правок. Файлы и команды меняются только после твоего «Применить». |
| **Проект под рукой** | Дерево файлов, просмотр кода с подсветкой, быстрый поиск по файлам `Ctrl+P` и по содержимому `Ctrl+Shift+F`. |
| **Терминал и Git** | Интерактивный PTY-терминал с фоновыми процессами, ветки, коммиты, push, diff по файлу и описание PR. |
| **Свои модели** | OpenAI-совместимые API, нативный Anthropic, Ollama, LM Studio, OpenRouter, Groq, Gemini. Есть резервный профиль на случай сетевого сбоя. |
| **Безопасность** | Песочница команд, блок-лист опасных операций, таймаут, аудит действий агента, PIN-блокировка и шифрование ключей средствами Windows. |
| **Интеграции** | MCP-серверы (stdio и Streamable HTTP), веб-поиск DuckDuckGo / Tavily, голосовой ввод и озвучка, генерация изображений, live-подключение к Godot. |

## Почему локально

| Данные — у тебя | Действия — под контролем | Выбор — за тобой |
| :--- | :--- | :--- |
| История чатов, настройки, факты проекта и API-ключи хранятся в локальной базе на компьютере. Без облачного аккаунта и телеметрии. | Агент не меняет файлы и не запускает команды без подтверждения: каждая правка показывается как diff, а команда — с кнопкой выполнения. | Работай со своим API-ключом или локальной моделью через Ollama и LM Studio — без обязательной подписки на чужое облако. |

## Быстрый старт

1. **Скачай** установщик или portable-версию со страницы [релизов](https://github.com/Ruvenso/Ruvenso/releases/latest).
2. **Подключи** свой API-ключ или локальную модель — OpenAI-совместимый провайдер, Anthropic, Ollama или LM Studio.
3. **Открой** папку проекта и опиши задачу в чате: агент изучит файлы, покажет план и diff, а применит изменения только после твоего согласия.

> [!WARNING]
> Установщик пока не подписан сертификатом издателя, поэтому Windows может показать предупреждение SmartScreen. Нажми **«Подробнее» → «Выполнить в любом случае»** — это штатное поведение для неподписанной сборки. Проверить целостность файла можно по `SHA256SUMS.txt` из релиза.

## Под капотом

<sub>Electron · React · TypeScript · SQLite · MCP · electron-updater</sub>

---

<div align="center">

[**Релизы**](https://github.com/Ruvenso/Ruvenso/releases) · [**Telegram**](https://t.me/Ruvenso) · [**Поддержка**](mailto:ruvenso.support@proton.me)

<sub>Ruvenso — независимый продукт для Windows. Версия 0.1.2.</sub>

<br>

_Strip the noise. Build the tools._

</div>
