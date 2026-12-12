# Wayloom privacy notice

**12 December 2026 · Studio 0.2.26 and Companion 0.2.24**

## English

**Translation is online.** While Studio is connected and the Translator module is enabled, eligible incoming messages can be translated automatically, including whispers and guild chat. An outgoing draft is processed when you request translation, even if you never send it in game. Test phrases are processed too. Do not translate passwords, personal details or confidential conversations.

### What leaves the computer

- Studio sends the text, the target language and a source language or auto-detection setting over HTTPS. The add-on substitutes placeholders for supported game links. Sender and recipient fields are not required by the translation request, but names and other information in the message itself can be sent.
- Translation requests go directly to Google Translate (`translate.googleapis.com`, with text in the request URL) or LibreTranslate instances (`translate.cutie.dating`, `translate.fedilab.app`, with text in the request body). Retries can send the same text to more than one service. These operators can see your IP address and may retain requests under their own policies. Wayloom does not control their retention.
- At startup and on manual update checks, Studio contacts GitHub for release metadata. The request identifies the Studio version. GitHub can see network information such as the IP address. Update checks do not require chat content.

### What happens locally

Studio reads a strip up to 640 pixels wide and one pixel high at the top of the active game window to decode signals from Companion. It returns translation data through locally generated font files in the add-on directory. Translation providers receive text, not screen images. The game and Studio must be running for this exchange.

Wayloom has no translation history feature. Text can exist in memory, chat, drafts and temporary font data. The game's own logs are separate. Studio stores preferences and a local diagnostic log of up to 1,000 lines. It can include folder paths, versions, timing, languages, message sizes and error codes. Companion retains up to 80 diagnostic entries in WoW SavedVariables and filters entries older than seven days at initialization. Diagnostic logs are not automatically sent to the developer.

### Your controls

Use `/wayloom` to disable the Translator module, or pause or exit Studio to stop new translations. This cannot recall text already sent. To disable startup, open Studio settings from the tray. Review and redact logs before sharing them. Use [GitHub Issues](https://github.com/RememberingMe/Wayloom/issues) for general questions. Never post private chat or unredacted logs publicly.

---

## Русский

**Перевод выполняется через интернет.** Когда Studio подключена и модуль переводчика включён, подходящие входящие сообщения могут переводиться автоматически, в том числе личные и гильдейские. Исходящий черновик обрабатывается по запросу перевода, даже если вы потом не отправите его в игру. Это относится и к тестовым фразам. Не переводите пароли, личные данные и конфиденциальные разговоры.

### Что передаётся с компьютера

- Studio отправляет по HTTPS текст, язык перевода и исходный язык или параметр автоопределения. Поддерживаемые игровые ссылки аддон заменяет метками. Для запроса перевода не нужны отдельные поля с именами отправителя и получателя, но имена и другие сведения внутри текста могут быть переданы.
- Запросы идут напрямую в Google Translate (`translate.googleapis.com`, текст в адресе запроса) или на серверы LibreTranslate (`translate.cutie.dating`, `translate.fedilab.app`, текст в теле запроса). При повторных попытках один текст может попасть к нескольким провайдерам. Они видят IP-адрес и могут сохранять запросы по собственным правилам. Wayloom не контролирует сроки их хранения.
- При запуске и ручной проверке обновлений Studio запрашивает сведения о выпуске на GitHub. Запрос содержит версию Studio. GitHub видит сетевые данные, включая IP-адрес. Для проверки обновлений текст чата не требуется.

### Что происходит на компьютере

Studio считывает полосу высотой в один пиксель и шириной до 640 пикселей вверху активного окна игры, чтобы распознать сигналы Companion. Обратно данные перевода передаются через локально создаваемые файлы шрифтов в папке аддона. Провайдеры перевода получают текст без снимков экрана. Для обмена должны работать игра и Studio.

Wayloom не ведёт историю переводов. Текст может оставаться в памяти, чате, черновиках и временных данных шрифтов. Игра может вести собственные журналы. Studio хранит настройки и до 1 000 строк диагностики. Журнал может содержать пути к папкам, версии, время, языки, размеры сообщений и коды ошибок. Companion сохраняет до 80 записей диагностики в SavedVariables игры и при инициализации отсеивает записи старше семи дней. Автоматической отправки журналов разработчику нет.

### Как управлять обработкой

Отключите переводчик через `/wayloom`, поставьте Studio на паузу или закройте её, чтобы остановить новые переводы. Отозвать уже переданный текст нельзя. Автозапуск отключается в настройках Studio через трей. Перед передачей журналов проверьте их и скройте личные данные. Общие вопросы можно задать в [GitHub Issues](https://github.com/RememberingMe/Wayloom/issues). Не публикуйте личную переписку и непроверенные журналы.
