# Wayloom privacy notice

**2 January 2027 · Studio 0.2.58 and Companion 0.2.45–0.2.50**

## English

**Translation can use online services.** Local glossary matches and translation memory hits are handled without a provider request. Companion 0.2.45–0.2.50 asks for consent before sending chat or drafts for online translation. This choice is saved in the WoW account settings for the add-on. Older add-on versions may send requests without this prompt. After consent, while Studio is connected and the Translator module is enabled, eligible incoming messages can be translated automatically, including whispers and guild chat. An outgoing draft is processed when you request translation, even if you never send it in game. Test phrases are processed too. Do not translate passwords, personal details or confidential conversations.

Studio automatically considers all four endpoints for chat, drafts and published suggestions, including developer replies. Earlier per-service choices no longer apply. Studio periodically sends a fixed test phrase to those services while the game is running, including when minimized. The optional loot module reads available party equipment, talents and skills and keeps recent results in local add-on saves. The support report is created locally on request. Review it before sharing. Studio does not send it automatically.

**After updating to [Companion 0.2.49](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/10753250), fully restart WoW** to load the new raid roll files. Upgrading from 0.2.48 preserves your module choices. Raid rolls are off by default.

**On first use of Companion 0.2.48**, Translator, Game Glossary, Quick Replies, Auction and Loot Rolls switch on once, even if you previously turned them off. Review them in `/wayloom`. Your choices from then on are saved. Online translation still requires your consent. Your previous consent choice carries over.

### What leaves the computer

- Studio sends the text, the target language and a source language or auto-detection setting over HTTPS. The add-on substitutes placeholders for supported game links. Sender and recipient fields are not required by the translation request, but names and other information in the message itself can be sent.
- Translation requests go directly to Google Translate (`translate.googleapis.com`, with text in the request URL), Yandex Translate (`translate.yandex.net`, with text in the request body) or LibreTranslate instances (`translate.cutie.dating`, `translate.fedilab.app`, with text in the request body). Retries can send the same text to more than one service. These operators can see your IP address and may retain requests under their own policies. Wayloom does not control their retention.
- At startup, during scheduled checks and when you check for updates, Studio contacts GitHub for release metadata. The request identifies the Studio version. GitHub can see network information such as the IP address. Update checks do not require chat content.
- While connected to the add-on, Studio 0.2.58 automatically requests access to Wayloom’s in-game activity counter using the installation ID. Access is rolling out in stages. Once the server grants access, Studio sends a signal about every five minutes while the connection is active. Wayloom counts distinct installations that sent a signal in the past 6 minutes and 30 seconds. The signal contains no character names or chat messages.

Studio requests automatic fallback access over HTTPS when it needs a market file. The Suggestions module uses its own session and may contact Wayloom to sync your board and points even if you have not submitted an idea. To authenticate, Studio sends a random installation secret and protocol version, then reuses that secret and the server-assigned installation ID to renew access. The server can use this ID to trace verified requests and revoke access. Registration does not send character names, hardware identifiers or chat. Windows protects the local credentials for your account. Diagnostic logs can contain the installation ID. Do not share your data directory.

Studio retrieves a public signed index and compressed price snapshots from GitHub over HTTPS. It can also refresh up to eight previously visited markets while WoW is closed. GitHub can see the requested file, network address and Studio version. Public downloads use no Wayloom credential. Verified price files are cached locally. For fallback, Studio sends market identifiers, a random operation ID and, if available, the cached file digest to the Wayloom server using its installation credential. The server can see the requesting IP address.

With Companion 0.2.48–0.2.50, Studio periodically downloads a signed list of public channels and their live status from GitHub. This request does not include your chat or quick replies.

Studio reports the outcome of a fallback price download as part of the existing completion request. For price downloads and suggestions, Wayloom records service diagnostics such as the Studio version, market, response status and repeat requests. This diagnostic dataset uses temporary identifiers and excludes message text, suggestion text, raw installation IDs, IP addresses and tokens. Detailed diagnostic events are kept for 48 hours and aggregate counts for seven days.

### Optional translation reports in Companion 0.2.48–0.2.50

Click **[?]** beside an incoming translation to review the original and the translation. Closing the window cancels the report. Only **Send** adds the pair to a local queue for improving translations. Check both texts for personal information, including names. Hiding **[?]** in Translator settings leaves confirmed reports in the queue.

Companion holds up to 128 recent pairs in memory for up to 10 minutes. WoW saves up to eight confirmed reports in its add-on settings on logout, character change or `/reload`. Studio 0.2.58 can then send each report over HTTPS to Wayloom in a separate authenticated session. The request includes the two texts, target language, report and installation IDs, and confirmation of consent. With Companion 0.2.50, reports can also include Studio and add-on versions, the source language, the channel category, game link types, whether the glossary was enabled and expanded the text, the prepared text, the translation method and the provider when known. Reports exclude surrounding messages and separate sender and recipient fields. Studio stores the delivery format and a checksum of the pending request locally to keep retries consistent. The server can see the connection IP address.

Studio allows up to three delivery attempts. Pending reports expire after 48 hours when next checked. Studio’s delivery log and receipts contain no message text. Companion removes completed reports when it next loads the receipt. WoW updates its files on the next save. Local saves and their backups may still contain unencrypted text.

The project owner and development agents acting on the owner’s instructions may review reports. The retention period is 30 days with daily cleanup. Reports are excluded from GitHub backups.

### Suggestions in Companion 0.2.45–0.2.50

Studio retrieves approved and completed ideas from GitHub. With online translation enabled, published titles, descriptions and public developer replies may be sent to the translation services listed above in order to display them in your add-on language. This excludes private suggestion drafts and personal moderation replies.

Studio reads Companion’s saved actions from the configured WoW folder. After logout or an interface reload, it sends submitted titles, categories and descriptions or the topic number for a vote, an action ID and installation credentials to Wayloom over HTTPS. The server tracks points, moderation status and votes. Approved submissions become publicly accessible on GitHub. Do not include private information in your suggestion.

Studio caches the public board, translations, private statuses and receipts in local add-on files. These files can be accessible to others using the same computer. Avoid sharing your WoW data folders. Where several accounts have Companion saves in one WoW folder, Studio only retrieves the public board.

Studio stores the next sync time and retry counters locally. This file contains no suggestion text, account identifiers or tokens.

### Quick replies in Companion 0.2.48–0.2.50

Companion saves your phrases, labels, icons, key binding and translations in your WoW account settings. With online translation consent and automatic translation enabled, a saved phrase can be sent for translation before you use it. To keep a phrase in its original language, mark it for use without translation. By default, releasing the shortcut over an available reply sends it to party chat. You can switch to inserting a draft that you send with Enter.

### What happens locally

Studio writes verified prices to Wayloom Runtime for use at login and UI reload. Companion saves auction interests separately for each character, including item variants, markets, view counts and times. Older views lose weight. Entries unused for 30 days are removed on load. Remove individual entries in **Auction → My interests**. The list stays on your PC. Since version 0.2.53, Studio looks up individual items locally. Earlier versions may send individual item keys.

### WIM and Whisper Messenger history

With Companion 0.2.48–0.2.50, a translation can also appear in the corresponding local Whisper Messenger history entry. Check the history settings in that add-on before sharing conversations.

If you use WIM and it saves an incoming whisper, Wayloom Companion may add the translation below the original message in the same local WIM history entry. Anyone who can view or export that history may also see the translation. WIM controls retention and deletion. Hiding the preview leaves saved entries in place.

Companion keeps no separate conversation archive and adds no unsent drafts to WIM history. Saving a translation in WIM makes no additional network request. Online translation itself may still send the message to a translation provider.

To read the signal from Companion, Studio normally reads one row of up to 640 pixels at the top of the active game window. During automatic calibration, it may read up to 1540 × 4 pixels in the upper-left corner. After calibration, it reads one row of up to 1540 pixels. Studio processes these pixels in memory without saving or sending the image. It returns translation data through locally generated font files in the add-on directory. Studio sends text to translation providers without sending screen images. The game and Studio must be running for this exchange.

**Local translation memory is on by default.** Studio 0.2.58 with Companion 0.2.45–0.2.50 saves eligible successful translations of incoming shared chat (including group, guild, officer and community channels). Saved data includes the translated text, source language and a hash of the full request and target language. The translation itself can contain personal information. Whispers, Battle.net conversations, outgoing drafts, tests and unclassified requests do not use this memory. This does not exclude these messages from online translation.

Memory is shared across characters using this Studio profile. Windows protects the file for the current user. If protection is unavailable, new translations stay in RAM only. The least recently used entries are removed at 20,000 entries or 20 MB. Entries have no fixed expiry. Clear memory or disable it in Studio Settings to remove saved records. Use Translator → Chat channels in Companion to stop future translation of selected channels. This does not erase existing entries.

Text can exist in memory, chat, drafts and temporary font data. The game's own logs are separate. Studio stores preferences and a local diagnostic log of up to 1,000 lines. It can include folder paths, versions, timing, languages, message sizes and error codes. Companion retains up to 80 diagnostic entries in WoW SavedVariables and filters entries older than seven days at initialization. Quick Replies keeps a separate local log of up to 160 activity entries and 40 errors. Diagnostic logs are not automatically sent to the developer.

### Your controls

Use `/wayloom` to disable the Translator module, or pause or exit Studio to stop new translations. This cannot recall text already sent. To disable startup, open Studio settings from the tray. Review and redact logs before sharing them. Use [GitHub Issues](https://github.com/RememberingMe/Wayloom/issues) for general questions. Never post private chat or unredacted logs publicly.

---

## Русский

**Для перевода могут использоваться внешние сервисы.** При локальном совпадении со словарём или памятью переводов запрос к провайдеру не нужен. Аддон 0.2.45–0.2.50 запрашивает согласие перед передачей чата или черновиков на онлайн-перевод и сохраняет его в настройках аддона для аккаунта WoW. Более ранние версии аддона могут отправлять запросы без этого окна. После подтверждения, если Studio подключена и модуль переводчика включён, подходящие входящие сообщения могут переводиться автоматически, в том числе личные и гильдейские. Исходящий черновик обрабатывается по запросу перевода, даже если вы потом не отправите его в игру. Это относится и к тестовым фразам. Не переводите пароли, личные данные и конфиденциальные разговоры.

Для чата, черновиков и опубликованных предложений с ответами разработчика Studio автоматически выбирает один из четырёх источников. Старые ограничения выбора сервисов больше не применяются. Studio периодически отправляет им вымышленную тестовую фразу, пока игра запущена, в том числе при свёрнутом окне. Модуль розыгрышей по желанию игрока получает доступные данные об экипировке, талантах и профессиях группы и хранит последние результаты в локальных сохранениях аддона. Studio формирует файл диагностики на компьютере по запросу. Перед отправкой его можно просмотреть. Автоматической отправки файла нет.

**После обновления до [Companion 0.2.49](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/10753250) полностью перезапустите WoW**, чтобы игра загрузила новые файлы рейдовых розыгрышей. При переходе с 0.2.48 сохраняется ваш выбор модулей. Рейдовый режим по умолчанию выключен.

**При первом запуске аддона 0.2.48** один раз включаются переводчик, игровой словарь, быстрые ответы, аукцион и розыгрыш добычи, даже если вы отключали их раньше. Откройте `/wayloom` и оставьте нужные функции. Аддон запомнит ваш выбор. Для онлайн-перевода по-прежнему требуется согласие. Прежнее решение о согласии сохраняется.

### Что передаётся с компьютера

- Studio отправляет по HTTPS текст, язык перевода и исходный язык или параметр автоопределения. Поддерживаемые игровые ссылки аддон заменяет метками. Для запроса перевода не нужны отдельные поля с именами отправителя и получателя, но имена и другие сведения внутри текста могут быть переданы.
- Запросы идут напрямую в Google Translate (`translate.googleapis.com`, текст в адресе запроса), Яндекс Переводчик (`translate.yandex.net`, текст в теле запроса) или на серверы LibreTranslate (`translate.cutie.dating`, `translate.fedilab.app`, текст в теле запроса). При повторных попытках один текст может попасть к нескольким провайдерам. Они видят IP-адрес и могут сохранять запросы по собственным правилам. Wayloom не контролирует сроки их хранения.
- При запуске, плановой и ручной проверке обновлений Studio запрашивает сведения о выпуске на GitHub. Запрос содержит версию Studio. GitHub видит сетевые данные, включая IP-адрес. Для проверки обновлений текст чата не требуется.
- При активной связи с аддоном Studio 0.2.58 автоматически запрашивает доступ к счётчику «В игре», передавая Wayloom ID установки. Доступ открывается поэтапно. После разрешения сервера Studio отправляет сигнал примерно раз в пять минут, пока связь активна. Wayloom считает, сколько разных установок прислали сигнал за последние 6 минут 30 секунд. В сигнале нет имён персонажей и сообщений чата.

Studio запрашивает резервный доступ к аукциону по HTTPS, когда он нужен для получения базы рынка. Раздел «Предложения» использует отдельное подключение к серверу Wayloom. Для обновления баланса и личных статусов он может обращаться к серверу, даже если вы не отправляли идей. Для авторизации Studio передаёт случайный секрет установки и версию протокола. При продлении доступа Studio использует тот же секрет и выданный сервером ID установки. По этому ID сервер может находить проверенные запросы и отзывать доступ. Регистрация не передаёт имена персонажей, идентификаторы оборудования или чат. Windows защищает локальные ключи в профиле пользователя. ID установки может содержаться в диагностическом журнале. Не передавайте другим людям папку данных.

Studio скачивает с GitHub по HTTPS публичный подписанный индекс и сжатые снимки цен. Пока игра закрыта, приложение может обновлять снимки ранее посещённых рынков (до восьми). GitHub видит запрошенный файл, сетевой адрес и версию Studio. Публичные файлы скачиваются без учётных данных Wayloom. Проверенные цены сохраняются на компьютере. Для резервного чтения Studio передаёт серверу Wayloom сведения о рынке, случайный номер операции и, если доступна, контрольную сумму сохранённой базы с индивидуальными учётными данными установки. Сервер видит IP-адрес подключения.

С аддоном 0.2.48–0.2.50 Studio периодически загружает с GitHub подписанный список публичных каналов и статусы эфиров. В этот запрос не входят сообщения чата и быстрые ответы.

Studio сообщает результат резервной загрузки цен в запросе завершения операции. Для загрузок цен и предложений Wayloom ведёт техническую статистику, включая версию Studio, рынок, статус ответа и повторные запросы. В этой статистике используются временные метки установок. Тексты сообщений и предложений, исходные ID установок, IP-адреса и токены в неё не попадают. Подробные события хранятся 48 часов, сводные показатели — семь суток.

### Сообщения об ошибках перевода в аддоне 0.2.48–0.2.50

Нажмите **[?]** у входящего перевода, чтобы проверить оригинал и перевод. Крестик закрывает окно без отправки. Только кнопка **«Отправить»** добавляет оба текста в очередь для улучшения переводов. Проверьте, нет ли в них имён и других личных данных. Если скрыть **[?]** в настройках переводчика, уже подтверждённые обращения останутся в очереди.

Аддон держит в оперативной памяти до 128 последних пар до 10 минут. При выходе, смене персонажа или `/reload` WoW записывает до восьми подтверждённых обращений в настройки аддона. После этого Studio 0.2.58 может передать их на сервер Wayloom по HTTPS в отдельной сессии с авторизацией. Запрос содержит оба текста, язык перевода, идентификаторы обращения и установки, отметку согласия. С Companion 0.2.50 обращение также может содержать версии Studio и аддона, исходный язык, категорию канала, типы игровых ссылок, состояние словаря и признак замены слов, подготовленный текст, способ перевода и название сервиса, если оно известно. Соседние сообщения и отдельные поля с именами отправителя и получателя не передаются. До завершения доставки Studio хранит локально формат и контрольную сумму запроса, чтобы повторить его без изменений. Сервер видит IP-адрес подключения.

Studio делает до трёх попыток доставки. Через 48 часов при очередной проверке срок ожидания истекает. Журнал доставки Studio и квитанции не содержат текстов сообщений. При следующей загрузке квитанции аддон убирает обработанные обращения. WoW обновляет файлы при следующем сохранении. В локальных сохранениях и их резервных копиях могут оставаться незашифрованные тексты.

Читать обращения могут владелец проекта и по его поручению агенты разработки. Срок хранения на сервере составляет 30 дней, очистка выполняется ежедневно. В резервные копии на GitHub обращения не входят.

### Предложения в аддоне 0.2.45–0.2.50

Studio получает одобренные и выполненные темы с GitHub. Если разрешён онлайн-перевод, заголовки, описания опубликованных тем и публичные ответы разработчика могут передаваться указанным выше сервисам для перевода на язык интерфейса аддона. Черновики предложений и личные ответы модераторов на перевод не передаются.

Studio читает сохранённые действия аддона из выбранной папки WoW. После выхода или перезагрузки интерфейса приложение передаёт серверу Wayloom по HTTPS заголовок, категорию и описание отправленной темы либо номер темы при голосовании, идентификатор действия и данные авторизации установки. Сервер учитывает баллы, голоса и решения модераторов. Одобренные темы публикуются на GitHub. Не указывайте личные данные в предложении.

Studio сохраняет общую ленту, переводы, личные статусы и подтверждения в локальных файлах аддона. Они могут быть доступны другим пользователям компьютера. Не передавайте папки данных WoW другим людям. Если в одной папке WoW есть сохранения аддона нескольких аккаунтов, Studio получает только общую ленту.

Studio хранит время следующей попытки синхронизации и счётчики повторов на компьютере. В этом файле нет текста предложений, идентификаторов аккаунтов и токенов.

### Быстрые ответы в аддоне 0.2.48–0.2.50

Аддон сохраняет фразы, подписи, значки, комбинацию клавиш и переводы в настройках учётной записи WoW. Если вы разрешили онлайн-перевод и включили автоперевод, сохранённая фраза может уйти на перевод ещё до её использования. Для отдельной фразы можно выбрать использование без перевода. По умолчанию при отпускании клавиш над доступным ответом аддон отправляет его в чат группы. В настройках можно выбрать подстановку черновика с отправкой по Enter.

### Что происходит на компьютере

Studio сохраняет проверенные цены в Wayloom Runtime для загрузки при входе и перезагрузке интерфейса. Аддон хранит историю интересов отдельно для каждого персонажа. В неё входят варианты предметов, рынки, число и время просмотров. Влияние давних просмотров уменьшается. При загрузке удаляются записи, которыми не пользовались 30 дней. Отдельные позиции можно удалить в разделе «Аукцион → Мои интересы». Список остаётся на компьютере. Начиная с версии 0.2.53 Studio ищет цены отдельных предметов локально. Более ранние версии могли передавать ключи предметов.

### История переписки в WIM и Whisper Messenger

В версиях 0.2.48–0.2.50 перевод также может появиться в соответствующей записи локальной истории Whisper Messenger. Перед передачей переписки проверьте настройки истории этого аддона.

Если WIM сохраняет входящее личное сообщение, Wayloom Companion может добавить перевод под оригиналом в ту же локальную запись. Перевод будет виден при просмотре и экспорте истории WIM. Срок хранения и удаление записей настраиваются в WIM. Отключение предварительного просмотра сохраняет уже записанную историю.

Companion не создаёт отдельный архив переписки и не добавляет в историю WIM неотправленные черновики. Запись готового перевода в WIM не требует дополнительных сетевых запросов. При самом онлайн-переводе текст сообщения может передаваться сервису перевода.

Чтобы распознать сигнал Companion, Studio обычно считывает одну строку шириной до 640 пикселей вверху активного окна игры. При автоматической калибровке приложение может прочитать область до 1540 × 4 пикселей в левом верхнем углу, а после калибровки — одну строку шириной до 1540 пикселей. Studio обрабатывает пиксели в памяти. Изображение не сохраняется и никуда не передаётся. Обратно данные перевода передаются через локально создаваемые файлы шрифтов в папке аддона. Провайдеры перевода получают текст без снимков экрана. Для обмена должны работать игра и Studio.

**Локальная память переводов включена по умолчанию.** Studio 0.2.58 с Companion 0.2.45–0.2.50 запоминает подходящие успешные переводы входящих сообщений из общих и групповых чатов, включая гильдию, офицерский чат и сообщества. Сохраняются перевод, исходный язык и хеш полного запроса с языком перевода. Сам перевод может содержать личные данные. Личные сообщения, беседы Battle.net, исходящие черновики, тесты и запросы неизвестного типа не используют эту память. При этом они могут передаваться внешним сервисам для перевода.

Память общая для персонажей одного профиля Studio. Windows шифрует файл для текущего пользователя. Если шифрование недоступно, новые записи остаются только в оперативной памяти. При достижении 20 000 записей или 20 МБ удаляются те, которыми дольше всего не пользовались. Фиксированного срока хранения нет. Очистить память или отключить её с удалением записей можно в настройках Studio. В аддоне «Переводчик → Каналы чата» можно отключить перевод выбранных каналов. Это не удаляет ранее сохранённые записи.

Текст может оставаться в памяти, чате, черновиках и временных данных шрифтов. Игра может вести собственные журналы. Studio хранит настройки и до 1 000 строк диагностики. Журнал может содержать пути к папкам, версии, время, языки, размеры сообщений и коды ошибок. Companion сохраняет до 80 записей диагностики в SavedVariables игры и при инициализации отсеивает записи старше семи дней. Для быстрых ответов действует отдельный локальный журнал до 160 событий и 40 ошибок. Автоматической отправки журналов разработчику нет.

### Как управлять обработкой

Отключите переводчик через `/wayloom`, поставьте Studio на паузу или закройте её, чтобы остановить новые переводы. Отозвать уже переданный текст нельзя. Автозапуск отключается в настройках Studio через трей. Перед передачей журналов проверьте их и скройте личные данные. Общие вопросы можно задать в [GitHub Issues](https://github.com/RememberingMe/Wayloom/issues). Не публикуйте личную переписку и непроверенные журналы.
