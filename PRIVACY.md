# Wayloom privacy notice

**15 December 2026 · Studio 0.2.32 and Companion 0.2.30**

## English

**Translation can use online services.** Local glossary matches and translation memory hits are handled without a provider request. While Studio is connected and the Translator module is enabled, eligible incoming messages can be translated automatically, including whispers and guild chat. An outgoing draft is processed when you request translation, even if you never send it in game. Test phrases are processed too. Do not translate passwords, personal details or confidential conversations.

### What leaves the computer

- Studio sends the text, the target language and a source language or auto-detection setting over HTTPS. The add-on substitutes placeholders for supported game links. Sender and recipient fields are not required by the translation request, but names and other information in the message itself can be sent.
- Translation requests go directly to Google Translate (`translate.googleapis.com`, with text in the request URL) or LibreTranslate instances (`translate.cutie.dating`, `translate.fedilab.app`, with text in the request body). Retries can send the same text to more than one service. These operators can see your IP address and may retain requests under their own policies. Wayloom does not control their retention.
- At startup and on manual update checks, Studio contacts GitHub for release metadata. The request identifies the Studio version. GitHub can see network information such as the IP address. Update checks do not require chat content.

### What happens locally

Studio reads a strip up to 640 pixels wide and one pixel high at the top of the active game window to decode signals from Companion. It returns translation data through locally generated font files in the add-on directory. Translation providers receive text, not screen images. The game and Studio must be running for this exchange.

**Local translation memory is on by default.** Studio 0.2.32 with Companion 0.2.30 saves eligible successful translations of incoming shared chat (including group, guild, officer and community channels). Saved data includes the translated text, source language and a hash of the full request and target language. The translation itself can contain personal information. Whispers, Battle.net conversations, outgoing drafts, tests and unclassified requests do not use this memory. This does not exclude these messages from online translation.

Memory is shared across characters using this Studio profile. Windows protects the file for the current user. If protection is unavailable, new translations stay in RAM only. The least recently used entries are removed at 20,000 entries or 20 MB. Entries have no fixed expiry. Clear memory or disable it in Studio Settings to remove saved records. Use Translator → Chat channels in Companion to stop future translation of selected channels. This does not erase existing entries.

Text can exist in memory, chat, drafts and temporary font data. The game's own logs are separate. Studio stores preferences and a local diagnostic log of up to 1,000 lines. It can include folder paths, versions, timing, languages, message sizes and error codes. Companion retains up to 80 diagnostic entries in WoW SavedVariables and filters entries older than seven days at initialization. Diagnostic logs are not automatically sent to the developer.

### Your controls

Use `/wayloom` to disable the Translator module, or pause or exit Studio to stop new translations. This cannot recall text already sent. To disable startup, open Studio settings from the tray. Review and redact logs before sharing them. Use [GitHub Issues](https://github.com/RememberingMe/Wayloom/issues) for general questions. Never post private chat or unredacted logs publicly.

---

## Русский

**Для перевода могут использоваться внешние сервисы.** При локальном совпадении со словарём или памятью переводов запрос к провайдеру не нужен. Когда Studio подключена и модуль переводчика включён, подходящие входящие сообщения могут переводиться автоматически, в том числе личные и гильдейские. Исходящий черновик обрабатывается по запросу перевода, даже если вы потом не отправите его в игру. Это относится и к тестовым фразам. Не переводите пароли, личные данные и конфиденциальные разговоры.

### Что передаётся с компьютера

- Studio отправляет по HTTPS текст, язык перевода и исходный язык или параметр автоопределения. Поддерживаемые игровые ссылки аддон заменяет метками. Для запроса перевода не нужны отдельные поля с именами отправителя и получателя, но имена и другие сведения внутри текста могут быть переданы.
- Запросы идут напрямую в Google Translate (`translate.googleapis.com`, текст в адресе запроса) или на серверы LibreTranslate (`translate.cutie.dating`, `translate.fedilab.app`, текст в теле запроса). При повторных попытках один текст может попасть к нескольким провайдерам. Они видят IP-адрес и могут сохранять запросы по собственным правилам. Wayloom не контролирует сроки их хранения.
- При запуске и ручной проверке обновлений Studio запрашивает сведения о выпуске на GitHub. Запрос содержит версию Studio. GitHub видит сетевые данные, включая IP-адрес. Для проверки обновлений текст чата не требуется.

### Что происходит на компьютере

Studio считывает полосу высотой в один пиксель и шириной до 640 пикселей вверху активного окна игры, чтобы распознать сигналы Companion. Обратно данные перевода передаются через локально создаваемые файлы шрифтов в папке аддона. Провайдеры перевода получают текст без снимков экрана. Для обмена должны работать игра и Studio.

**Локальная память переводов включена по умолчанию.** Studio 0.2.32 с Companion 0.2.30 запоминает подходящие успешные переводы входящих сообщений из общих и групповых чатов, включая гильдию, офицерский чат и сообщества. Сохраняются перевод, исходный язык и хеш полного запроса с языком перевода. Сам перевод может содержать личные данные. Личные сообщения, беседы Battle.net, исходящие черновики, тесты и запросы неизвестного типа не используют эту память. При этом они могут передаваться внешним сервисам для перевода.

Память общая для персонажей одного профиля Studio. Windows шифрует файл для текущего пользователя. Если шифрование недоступно, новые записи остаются только в оперативной памяти. При достижении 20 000 записей или 20 МБ удаляются те, которыми дольше всего не пользовались. Фиксированного срока хранения нет. Очистить память или отключить её с удалением записей можно в настройках Studio. В аддоне «Переводчик → Каналы чата» можно отключить перевод выбранных каналов. Это не удаляет ранее сохранённые записи.

Текст может оставаться в памяти, чате, черновиках и временных данных шрифтов. Игра может вести собственные журналы. Studio хранит настройки и до 1 000 строк диагностики. Журнал может содержать пути к папкам, версии, время, языки, размеры сообщений и коды ошибок. Companion сохраняет до 80 записей диагностики в SavedVariables игры и при инициализации отсеивает записи старше семи дней. Автоматической отправки журналов разработчику нет.

### Как управлять обработкой

Отключите переводчик через `/wayloom`, поставьте Studio на паузу или закройте её, чтобы остановить новые переводы. Отозвать уже переданный текст нельзя. Автозапуск отключается в настройках Studio через трей. Перед передачей журналов проверьте их и скройте личные данные. Общие вопросы можно задать в [GitHub Issues](https://github.com/RememberingMe/Wayloom/issues). Не публикуйте личную переписку и непроверенные журналы.
