![Wayloom Companion](Wayloom-Cover.png)

# Wayloom Studio

**English** · [Русский](#русский)　|　[Setup](#get-started) · [Chat](#chat-translation) · [Loot](#party-loot-rolls) · [Auction](#auction-prices) · [Suggestions](#player-suggestions) · [What’s new](https://github.com/RememberingMe/Wayloom/releases/latest)

## Join the group, whatever language they speak

Read a party message in your own language, reply in theirs and check what your loot is worth before you leave the dungeon. **Wayloom Studio** runs on Windows. **Wayloom Companion** brings both features into WoW Forever.

[![Download the latest Wayloom Studio for Windows x64](download-en.svg)](https://github.com/RememberingMe/Wayloom/releases/latest/download/Wayloom-Studio-Setup.exe)

[Studio 0.2.58 for Windows (.exe)](https://github.com/RememberingMe/Wayloom/releases/latest/download/Wayloom-Studio-Setup.exe) · [Get the add-on on CurseForge](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all) · [Portable ZIP](https://github.com/RememberingMe/Wayloom/releases/download/v0.2.58/Wayloom-Studio-0.2.58-Portable.zip) · [Checksums](https://github.com/RememberingMe/Wayloom/releases/latest/download/SHA256SUMS.txt)

**[New in Studio 0.2.58](https://github.com/RememberingMe/Wayloom/releases/tag/v0.2.58)** · Spot a mistranslation? Click **[?]** to report it. If the connection drops, Studio retries automatically. With Companion 0.2.50 we can also see how that line was translated. Companion 0.2.49 still works.

**[Companion 0.2.49 on CurseForge](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/10753250)** · Try loot rolls in raids of up to 40 players. Raid rolls are off by default. **Fully restart WoW after updating the add-on** to load the new files. A UI reload alone won’t load them.

> **In party chat**  
> Mira　¿Necesitas ayuda con esa misión?  
> **Wayloom**　Do you need help with that quest?
>
> **Your reply**　Yes, meet me at the bridge.  
> **Preview**　Sí, nos vemos en el puente.

Press **Shift+Enter** to preview your reply. Press **Enter** when you’re ready to send it.

## Get started

1. **Install Studio** and confirm your WoW Forever folder. Leave Studio running in the Windows tray.
2. **Install [Wayloom Companion](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all)** separately through CurseForge. For a manual install, extract the `WayloomCompanion` folder into `_forever_\Interface\AddOns`.
3. **Fully restart WoW after installing or updating the add-on.** Enable **Wayloom Companion** and **Wayloom Runtime** in AddOns. In Companion, review the welcome screen and confirm online translation if you want to use it. Open `/wayloom` to choose your languages.

**The first time you run Companion 0.2.48**, the add-on turns on Translator, Game Glossary, Quick Replies, Auction and Loot Rolls, even if you previously disabled them. It also hides the default Blizzard roll windows. Open `/wayloom` to review these settings. The add-on remembers your changes and keeps your previous online translation consent choice.

Use `/wl status` to check the connection. Keep WoW in the foreground for translation.

## Chat translation

**24 translation languages.** See translations under the original messages, keep game links handy and choose which channels to translate. You can read in one language and write to your group in another.

The game glossary helps with trade chat and group searches. For example, `WTB PORT TO ORGRI` means “I want to buy a portal to Orgrimmar.” If an enchanter offers a service `for tips`, you choose how much to pay.

| In the chat box | What happens |
| --- | --- |
| **Shift+Enter** or click the book | Preview the translation of your draft |
| **Enter** after review | Send the message |
| Right-click the book | Choose a language or restore your draft |
| Shift+right-click the book | Open add-on settings |

Online translation can send incoming messages, including whispers, and requested drafts to Google, Yandex or either of two LibreTranslate servers before you send a reply. [How your text is handled](PRIVACY.md#english)

## Party loot rolls

Follow your group’s choices and review the result in **Companion**. You can also check roll history and statistics.

## Auction prices

**Sell it now or save it for the auction house?** Hover over an item to see the lowest known buyout per item for your faction. No manual scan required.

| Example from Forever EU PvE | Horde | Alliance |
| --- | ---: | ---: |
| Linen Cloth · one piece | 22 copper | 21 copper |

*Observed in two separate faction snapshots. Current listings can differ.* Both factions are supported on Forever EU PvE and PvP.

### From login to your next auction search

- **Before you log in.** Leave Studio running with WoW closed. It can prepare prices for up to eight previously visited markets. If a matching price is ready, you can see it on your first hover.
- **While you play.** Hover over an item to look up its price in the local market file. Updates run in the background.
- **For each character.** Open `/wayloom` → **Auction** → **My interests** to see frequently and recently viewed items. Remove anything you no longer follow.
- **After a search.** A search at your faction’s auction house can refresh the saved buyout. The price stays available after you close the window or use `/reload`.

<details>
<summary>Reading the tooltip and checking for updates</summary>

| Label | Meaning |
| --- | --- |
| **Wayloom** | The price is less than 31 minutes old. |
| **Wayloom (wait)** | A check is pending. The saved amount stays visible when available. |
| **Wayloom (37 minutes)** | The snapshot or in-game observation is 37 minutes old. |

Studio verifies price files from GitHub. If GitHub is unavailable, Studio can download the active market from Wayloom. A slot lasts up to two minutes and is released after download. Some items or variants may have no recorded buyout.

</details>

## Player suggestions

**“Could I search suggestions by title?”** Share ideas like this directly in game. Open `/wayloom` → **Suggestions** in Companion with Studio 0.2.58 running. Browse open ideas, support one you like or see the **Archive**.

| In the pilot | Cost |
| --- | ---: |
| Browse ideas and read updates | Free |
| Vote for another player’s idea | 1 point |
| Submit a suggestion for review | 2 points |

Start with 2 points and save up to 5. The board shows when your next point is due. Submitted ideas and votes sync through Studio after logout or `/reload`. Once synced, changes appear at the next login or interface reload. Approved ideas are public. With online translation enabled, Studio can show published titles, descriptions and public developer replies in your add-on language.

The pilot is read-only if several WoW accounts have Companion saves in the same game folder. [Read the release notes](https://github.com/RememberingMe/Wayloom/releases/tag/v0.2.58).

## Updates

Studio checks for updates at startup and every hour when automatic updates are enabled. It waits for active translations to finish before installing. Translation may pause briefly while Studio restarts. **Update [Companion on CurseForge](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all) separately.**

<details>
<summary>Settings, older versions and installer verification</summary>

Studio starts with Windows by default. Change startup, automatic updates or the interface language in Settings. You can also check for updates from the tray. To update an older installation manually, [download the latest installer](https://github.com/RememberingMe/Wayloom/releases/latest/download/Wayloom-Studio-Setup.exe).

Studio verifies the update manifest signature and the installer’s SHA-256. The installer has no Windows publisher signature. The versioned Setup and `Wayloom-Studio-Setup.exe` in this release are identical.

Studio and Companion have seven interface languages. Automatic follows Windows in Studio and the game language in Companion. You can select the interface language independently of translation.

</details>

## Privacy and game compatibility

Studio automatically selects from all four translation services, even if you previously selected just one. A retry can send the same message to a different provider. [Translation and diagnostics](PRIVACY.md#english)

Studio remembers eligible shared chat translations locally by default, up to 20,000 entries or 20 MB. Whispers, Battle.net chats, drafts and tests are excluded from this memory. Clear it or turn it off in Settings to delete saved translations. Avoid translating sensitive text. [Privacy notice](PRIVACY.md#english)

Wayloom reads a visual signal from the foreground game window and uses local font files for replies. Blizzard has not confirmed that this method is permitted. Review the [game terms](https://www.blizzard.com/en-us/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement) before use.

---

## Русский

[English](#wayloom-studio)　|　[Установка](#установка) · [Чат](#перевод-чата) · [Добыча](#розыгрыши-добычи-в-группе) · [Аукцион](#цены-аукциона) · [Предложения](#предложения-игроков) · [Что нового](https://github.com/RememberingMe/Wayloom/releases/latest)

### Играйте вместе, даже если говорите на разных языках

Читайте чат группы на своём языке, отвечайте на языке собеседника и узнавайте цену добычи прямо в подземелье. **Wayloom Studio** работает на компьютере, а **аддон Wayloom Companion** показывает переводы и цены в WoW Forever.

[![Скачать последнюю версию Wayloom Studio для Windows x64](download-ru.svg)](https://github.com/RememberingMe/Wayloom/releases/latest/download/Wayloom-Studio-Setup.exe)

[Установщик Studio 0.2.58 (.exe)](https://github.com/RememberingMe/Wayloom/releases/latest/download/Wayloom-Studio-Setup.exe) · [Аддон на CurseForge](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all) · [Версия без установки (ZIP)](https://github.com/RememberingMe/Wayloom/releases/download/v0.2.58/Wayloom-Studio-0.2.58-Portable.zip) · [Контрольные суммы](https://github.com/RememberingMe/Wayloom/releases/latest/download/SHA256SUMS.txt)

**[Новое в Studio 0.2.58](https://github.com/RememberingMe/Wayloom/releases/tag/v0.2.58)** · Заметили ошибку перевода? Нажмите **[?]** рядом со строкой. При обрыве связи Studio сама повторит отправку обращения. С Companion 0.2.50 мы также увидим, как получен перевод. Совместимость с Companion 0.2.49 сохранена.

**[Companion 0.2.49 на CurseForge](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/10753250)** · Попробуйте розыгрыши добычи в рейде до 40 игроков. Рейдовый режим по умолчанию выключен. **После обновления аддона полностью перезапустите WoW**, чтобы игра загрузила новые файлы. Одной команды `/reload` недостаточно.

> **В чате группы**  
> Mira　Need a hand with that quest?  
> **Wayloom**　Помочь тебе с этим заданием?
>
> **Ваш ответ**　Да, встретимся у моста.  
> **Предпросмотр**　Yes, meet me at the bridge.

Нажмите **Shift+Enter**, чтобы увидеть перевод своего ответа. Прочитайте и отправьте его клавишей **Enter**.

### Установка

1. **Установите Studio** и проверьте путь к папке WoW Forever. Оставьте приложение запущенным в трее Windows.
2. **Установите [аддон Wayloom Companion](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all)** отдельно через CurseForge. При ручной установке распакуйте папку `WayloomCompanion` в `_forever_\Interface\AddOns`.
3. **Полностью перезапустите WoW после установки или обновления аддона.** Включите **Wayloom Companion** и **Wayloom Runtime** в списке аддонов. В аддоне прочитайте приветствие и подтвердите онлайн-перевод, если хотите им пользоваться. Для выбора языков введите `/wayloom`.

**При первом запуске Companion 0.2.48** аддон включит переводчик, игровой словарь, быстрые ответы, аукцион и розыгрыш добычи, даже если вы их отключали. Он также скроет стандартное окно розыгрыша Blizzard. Откройте `/wayloom`, чтобы выбрать нужные функции. Аддон запомнит изменения. Ваше решение о согласии на онлайн-перевод сохранится.

Проверить связь со Studio можно командой `/wl status`. Во время перевода окно WoW должно быть активным.

### Перевод чата

**24 языка перевода.** Перевод появляется под исходной строкой. Игровые ссылки остаются под рукой. Можно выбрать каналы чата и задать разные языки для чтения и ответа.

Игровой словарь помогает понять сокращения в торговом чате и объявлениях о наборе группы. Например, `WTB PORT TO ORGRI` означает «Куплю портал в Оргриммар». Если зачарователь пишет `Enchanting for tips`, размер платы за чары выбираете вы.

| Действие в чате | Результат |
| --- | --- |
| **Shift+Enter** или щелчок по книге | Посмотреть перевод черновика |
| **Enter** после проверки | Отправить сообщение |
| ПКМ по книге | Выбрать язык или вернуть черновик |
| Shift+ПКМ по книге | Открыть настройки аддона |

Для онлайн-перевода Studio может передавать в Google, Яндекс или на один из двух серверов LibreTranslate входящие сообщения, включая личные. Черновик передаётся при запросе перевода, ещё до отправки в чат. [Как обрабатывается текст](PRIVACY.md#русский)

### Розыгрыши добычи в группе

**Аддон** показывает выбор участников группы и итог розыгрыша. Позже можно открыть историю и посмотреть статистику.

### Цены аукциона

**Продать торговцу или оставить для аукциона?** Наведите курсор на добычу. В подсказке появится последняя известная минимальная цена выкупа за штуку для вашей фракции. Для этого не нужно сканировать аукцион вручную.

| Пример из игры на Forever EU PvE | Орда | Альянс |
| --- | ---: | ---: |
| Льняной материал · 1 шт. | 22 медные | 21 медная |

*Пример из двух снимков разных фракций. Текущие цены могут отличаться.* Доступны обе фракции Forever EU PvE и PvP.

#### От входа в игру до похода на аукцион

- **До входа в игру.** Пока игра закрыта, Studio может заранее обновить цены на рынках, где вы уже играли. Она запоминает до восьми рынков. Если цена уже есть в снимке, вы увидите её при первом наведении.
- **Во время игры.** Наведите курсор на предмет, чтобы увидеть цену из локальной базы. Studio обновляет базу в фоне.
- **Для каждого персонажа.** Откройте `/wayloom` → **Аукцион** → **Мои интересы**. Здесь собраны вещи, которые вы смотрели часто или недавно. Ненужные позиции можно убрать.
- **После поиска.** Поиск на аукционе вашей фракции может обновить сохранённый выкуп. Цена останется в подсказке после закрытия окна и после `/reload`.

<details>
<summary>Что означают надписи рядом с ценой и откуда берутся данные?</summary>

| Строка | Значение |
| --- | --- |
| **Wayloom** | Цене меньше 31 минуты. |
| **Wayloom (wait)** | Ожидаем результат проверки. Если есть сохранённая цена, она остаётся видна. |
| **Wayloom (37 мин.)** | С момента снимка или проверки на аукционе прошло 37 минут. |

Studio проверяет подпись базы цен с GitHub. Если GitHub недоступен, Studio может скачать базу активного рынка с сервера Wayloom. Место выдаётся на срок до двух минут и освобождается после загрузки. Для некоторых предметов или вариантов цена выкупа может отсутствовать.

</details>

### Предложения игроков

**«Можно добавить поиск по названию предложения?»** Такими идеями теперь можно делиться прямо в игре. Откройте `/wayloom` → **Предложения** в аддоне с запущенной Studio 0.2.58. Посмотрите открытые темы, поддержите идею другого игрока или загляните во вкладку «Архив».

| Действие в пилоте | Стоимость |
| --- | ---: |
| Читать идеи и следить за их статусом | Бесплатно |
| Поддержать чужую идею | 1 балл |
| Отправить свою идею на модерацию | 2 балла |

На старте у вас 2 балла, накопить можно до 5. В разделе видно, когда начислят следующий балл. После выхода из игры или `/reload` Studio передаст отправленные предложения и голоса. После обмена изменения появятся при следующем входе или перезагрузке интерфейса. Одобренные идеи видны всем. Если онлайн-перевод включён, Studio может перевести заголовки, описания опубликованных тем и публичные ответы разработчика на язык аддона.

Если в одной папке WoW есть сохранения аддона нескольких аккаунтов, в пилоте можно только читать общую ленту. [Подробнее об обновлении](https://github.com/RememberingMe/Wayloom/releases/tag/v0.2.58).

### Обновления

Если автообновление включено, Studio проверяет новые версии при запуске и затем каждый час. Перед установкой приложение дожидается завершения текущих переводов. При перезапуске возможна короткая пауза в переводе. **[Аддон на CurseForge](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all) обновляется отдельно.**

<details>
<summary>Настройки, старые версии и проверка установщика</summary>

По умолчанию Studio запускается вместе с Windows. Автозапуск, автоматическое обновление и язык интерфейса можно изменить в настройках. Проверка обновлений доступна и в меню трея. Чтобы вручную обновить старую версию, [скачайте последнюю версию установщика](https://github.com/RememberingMe/Wayloom/releases/latest/download/Wayloom-Studio-Setup.exe).

Studio проверяет подпись манифеста обновления и SHA-256 установщика. У установщика нет подписи издателя Windows. В этом выпуске файлы Setup с номером версии и `Wayloom-Studio-Setup.exe` идентичны.

У Studio и аддона семь языков интерфейса. В автоматическом режиме Studio использует язык Windows, а аддон — язык игры. Язык интерфейса и язык перевода выбираются независимо.

</details>

### Конфиденциальность и правила игры

Studio автоматически выбирает из четырёх сервисов, даже если раньше вы выбрали только один. При повторной попытке сообщение может получить другой сервис. [Переводы и диагностика](PRIVACY.md#русский)

По умолчанию Studio запоминает на компьютере подходящие переводы общих и групповых чатов. Лимит — 20 000 записей или 20 МБ. Личные сообщения, беседы Battle.net, черновики и тесты в память переводов не попадают. Очистить или отключить память с удалением записей можно в настройках. Не переводите конфиденциальные данные. [Как обрабатываются данные](PRIVACY.md#русский)

Wayloom считывает визуальный сигнал активного окна игры и передаёт ответ через локальные файлы шрифтов. Подтверждения от Blizzard о допустимости этого способа у нас нет. Перед использованием ознакомьтесь с [условиями игры](https://www.blizzard.com/en-us/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement).
