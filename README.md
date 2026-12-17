![Wayloom Companion](Wayloom-Cover.png)

# Wayloom Studio

**English** · [Русский](#русский)　|　[Get started](#get-started) · [Chat](#chat-translation) · [Auction](#auction-prices) · [Updates](#updates)

**Read party chat in your language. Reply in theirs. Check the value of your loot before you leave the dungeon.**

Wayloom Studio for Windows x64 works with the Wayloom Companion add-on in **WoW Forever**. Translate chat in 24 languages and see auction prices in item tooltips on supported markets.

[![Download for Windows x64](download-en.svg)](https://github.com/RememberingMe/Wayloom/releases/download/v0.2.49/Wayloom-Studio-0.2.49-Setup.exe)

[Studio 0.2.49 installer](https://github.com/RememberingMe/Wayloom/releases/download/v0.2.49/Wayloom-Studio-0.2.49-Setup.exe) · [Companion on CurseForge](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all) · [Portable ZIP and checksums](https://github.com/RememberingMe/Wayloom/releases/latest)

## Get started

1. **Install Studio.** Run Setup and confirm your WoW Forever folder.
2. **Install Companion separately.** If Setup shows the add-on in green, it’s already installed. Otherwise, find **Wayloom Companion** in the CurseForge app for WoW Forever or extract the `WayloomCompanion` folder from the [add-on ZIP](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all) into `_forever_\Interface\AddOns`.
3. **Connect in game.** Leave Studio running, restart WoW and enable **Wayloom Companion** and **Wayloom Runtime** in the add-on list. Type `/wl status` to check the connection. Open `/wayloom` for the setup guide and modules.

## Chat translation

Companion can translate incoming chat automatically. Its game glossary helps with abbreviations like `LFM` in group searches and `WTB PORT TO ORGRI` in trade chat. Choose which channels to translate under **Translator → Chat channels**.

| Action | In the chat box |
| --- | --- |
| Preview a reply in another language | Type a draft and press **Shift+Enter** or click the translation button |
| Send the reply after reviewing it | Press **Enter** |
| Change the target language or restore a draft | Right-click the button |
| Open add-on settings | Shift+right-click the button |

Keep WoW in the foreground during translation. Online translation can send text to Google or LibreTranslate, including incoming whispers and drafts you choose to translate. [Privacy details](PRIVACY.md#english)

## Auction prices

**Optional pilot** · Requires Studio 0.2.49 and Companion 0.2.39. Check [CurseForge](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all) for the separate add-on release.

Type `/wayloom` and turn on **Auction**. Hover over an item in your bags to see the lowest buyout in the latest available snapshot for your faction. No auction scan is required. The module is off by default.

| Example tooltip · Recipe: Superior Mana Potion | What it means |
| --- | --- |
| **Wayloom**　1g 67s 99c | The snapshot is recent. Its age appears starting at 31 minutes. |
| **Wayloom (wait)**　1g 67s 99c | Waiting for a price. A saved price stays visible if available. |
| **Wayloom (37 minutes)**　1g 67s 99c | The snapshot was taken 37 minutes ago. Live listings may have changed. |

**Pilot markets** · Forever EU PvE — Alliance and Horde · Forever EU PvP — Horde

Studio matches your market and the exact item variant. When a price needs checking, hovering for **0.6 seconds** gives it priority over background updates. You can move the pointer away. Chat translation always comes first.

<details>
<summary>How do prices get to my game?</summary>

Studio downloads public snapshots from GitHub, verifies their signatures and saves them on your PC. Players don’t upload prices. If a snapshot or an item is unavailable, Studio can check the Wayloom server. A missing price won’t be filled in from another faction or a different suffix.

Studio requests individual server access automatically on first launch, even with Auction off. Pilot capacity limits fallback access. Anyone can download the public snapshots.

</details>

## Updates

Studio checks GitHub at startup and every 12 hours. Automatic updates are on by default. Studio waits for active translations to finish, installs the verified update and restarts in the tray. Translation may pause briefly while you keep playing. If startup fails, the updater tries to restore the previous version.

**Update Companion separately through CurseForge.** Studio settings show the installed add-on version and compatibility. You can also disable automatic updates or Windows startup there. **Check for updates** remains available in the tray.

<details>
<summary>Older versions and installer verification</summary>

On Studio 0.2.28 or earlier, update once from the tray menu or use the installer above. Studio verifies the update manifest signature and installer SHA-256. The installer has no Windows publisher signature. This repository distributes compiled releases.

</details>

<details>
<summary>Interface and translation languages</summary>

Choose the Studio interface language in Setup or Settings and the Companion interface language in Settings below the module list. Both offer English, German, Spanish, French, Russian, Brazilian Portuguese and Simplified Chinese. Automatic follows Windows in Studio and WoW in Companion, with English as the fallback.

Incoming translation initially uses the game language when supported, otherwise English. Changing the interface language keeps your translation settings.

</details>

## Privacy and game compatibility

Studio remembers exact translations of eligible shared chat on this PC by default, up to 20,000 entries or 20 MB. Whispers, Battle.net chats, drafts and tests are excluded from this memory. Clear it or turn it off in Settings to delete saved translations. Avoid translating sensitive text. [Read the privacy notice](PRIVACY.md#english).

Wayloom reads a visual signal from the foreground game window and uses local font files for replies. Blizzard has not confirmed that this method is permitted. Review the [game terms](https://www.blizzard.com/en-us/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement) before use.

---

## Русский

[English](#wayloom-studio)　|　[Установка](#установка) · [Перевод](#перевод-чата) · [Аукцион](#цены-аукциона) · [Обновления](#обновления)

**Читайте чат группы на своём языке, отвечайте на языке собеседника и узнавайте цену добычи прямо в подземелье.**

Wayloom Studio для Windows x64 работает вместе с аддоном Wayloom Companion в **WoW Forever**. Перевод чата доступен на 24 языках. На поддерживаемых рынках в подсказках предметов можно увидеть цены аукциона.

[![Скачать для Windows x64](download-ru.svg)](https://github.com/RememberingMe/Wayloom/releases/download/v0.2.49/Wayloom-Studio-0.2.49-Setup.exe)

[Установщик Studio 0.2.49](https://github.com/RememberingMe/Wayloom/releases/download/v0.2.49/Wayloom-Studio-0.2.49-Setup.exe) · [Аддон на CurseForge](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all) · [ZIP и контрольные суммы](https://github.com/RememberingMe/Wayloom/releases/latest)

### Установка

1. **Установите Studio.** Запустите установщик и проверьте путь к папке WoW Forever.
2. **Установите аддон отдельно.** Зелёный индикатор в установщике означает, что аддон уже есть. Если его нет, найдите **Wayloom Companion** в приложении CurseForge для WoW Forever или распакуйте папку `WayloomCompanion` из [ZIP с CurseForge](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all) в `_forever_\Interface\AddOns`.
3. **Проверьте связь в игре.** Оставьте Studio запущенной, перезапустите WoW и включите **Wayloom Companion** и **Wayloom Runtime** в списке аддонов. Введите `/wl status` для проверки связи. Команда `/wayloom` открывает справку и настройки модулей.

### Перевод чата

Аддон может автоматически переводить входящие сообщения. Игровой словарь помогает понять сокращения в объявлениях о наборе группы и торговле. Например, `WTB PORT TO ORGRI` означает «Куплю портал в Оргриммар». В настройках переводчика можно выбрать каналы чата.

| Что хотите сделать | Действие в поле чата |
| --- | --- |
| Посмотреть перевод перед отправкой | Напишите сообщение и нажмите **Shift+Enter** или кнопку перевода |
| Отправить проверенный текст | Нажмите **Enter** |
| Выбрать язык или вернуть черновик | Щёлкните по кнопке перевода правой кнопкой мыши |
| Открыть настройки аддона | **Shift+ПКМ** по кнопке перевода |

Во время перевода окно WoW должно быть активным. Studio может передавать текст в Google или LibreTranslate. Это касается и входящих личных сообщений, и черновиков, для которых вы запросили перевод. [Подробнее о конфиденциальности](PRIVACY.md#русский)

### Цены аукциона

**Пилотный модуль** · Нужны Studio 0.2.49 и Companion 0.2.39. Аддон выходит отдельно на [CurseForge](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all).

Введите `/wayloom` и включите **«Аукцион»**. Наведите курсор на предмет в сумке, чтобы увидеть минимальную цену выкупа по последнему доступному снимку аукциона вашей фракции. Самостоятельно сканировать аукцион не нужно. По умолчанию модуль выключен.

| Пример подсказки · Рецепт: высшее зелье маны | Что означает строка |
| --- | --- |
| **Wayloom**　1 зол. 67 сер. 99 мед. | Снимку меньше 31 минуты. Возраст пока скрыт. |
| **Wayloom (wait)**　1 зол. 67 сер. 99 мед. | Аддон ждёт цену. Если цена уже была известна, она остаётся на экране. |
| **Wayloom (37 мин.)**　1 зол. 67 сер. 99 мед. | Снимок сделан 37 минут назад. За это время цены на аукционе могли измениться. |

**Доступные рынки** · Forever EU PvE — Альянс и Орда · Forever EU PvP — Орда

Studio учитывает игровой мир, фракцию и точный вариант предмета. Если цену пора проверить, задержите курсор на **0,6 секунды**. Предмет получит приоритет перед фоновыми обновлениями. Курсор можно увести, проверка продолжится. Перевод чата всегда в приоритете.

<details>
<summary>Откуда берутся цены и нужен ли доступ к серверу?</summary>

Studio скачивает общедоступные снимки с GitHub, проверяет подпись и сохраняет цены на компьютере. Игроки не отправляют цены. Если снимок недоступен или в нём нет предмета, Studio может обратиться к серверу Wayloom. Цену другой фракции или вещи с другим суффиксом аддон не подставит.

При первом запуске Studio автоматически запрашивает индивидуальный доступ к серверу, даже если модуль аукциона выключен. Число мест для резервного доступа в пилоте ограничено. Скачивать снимки с GitHub могут все.

</details>

### Обновления

Studio проверяет GitHub при запуске и каждые 12 часов работы. Автообновление включено по умолчанию. Studio дожидается завершения текущих переводов, устанавливает проверенную версию и перезапускается в трее. Во время перезапуска можно продолжать играть. Перевод может ненадолго прерваться. Если запуск не удастся, установщик попробует восстановить предыдущую версию.

**Аддон обновляется отдельно через CurseForge.** В настройках Studio видны версия и совместимость аддона. Там же можно отключить автообновление приложения или его запуск вместе с Windows. Пункт **«Проверить обновления»** в трее останется доступен.

<details>
<summary>Старые версии и проверка установщика</summary>

Если у вас Studio 0.2.28 или более ранняя версия, один раз обновите приложение через меню в трее или скачайте установщик выше. Studio проверяет подпись манифеста обновления и SHA-256 установщика. У установщика нет подписи издателя Windows. В репозитории размещаются готовые выпуски приложения.

</details>

<details>
<summary>Язык интерфейса и язык перевода</summary>

Язык Studio можно выбрать в установщике или настройках приложения. Язык аддона меняется в разделе «Настройки» под списком модулей. Доступны английский, немецкий, испанский, французский, русский, бразильский португальский и упрощённый китайский. В автоматическом режиме Studio использует язык Windows, а аддон — язык WoW. Если язык не поддерживается, интерфейс откроется на английском.

При первой настройке входящие сообщения переводятся на язык игры, если он поддерживается, иначе на английский. Смена языка интерфейса сохраняет выбранный язык перевода.

</details>

### Конфиденциальность и правила игры

По умолчанию Studio запоминает на компьютере точные переводы сообщений из поддерживаемых общих и групповых чатов. Лимит — 20 000 записей или 20 МБ. Личные сообщения, беседы Battle.net, черновики и тесты в память переводов не попадают. В настройках можно очистить память или отключить её с удалением записей. Не переводите конфиденциальные данные. [Подробнее об обработке сообщений](PRIVACY.md#русский).

Wayloom считывает визуальный сигнал активного окна игры и передаёт ответ через локальные файлы шрифтов. Подтверждения от Blizzard о допустимости этого способа у нас нет. Перед использованием ознакомьтесь с [условиями игры](https://www.blizzard.com/en-us/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement).

