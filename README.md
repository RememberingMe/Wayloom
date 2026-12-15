![Wayloom Companion](Wayloom-Cover.png)

# Wayloom Studio

**English** · [Русский](#русский)

Read group chat in your language and reply in theirs. Wayloom Studio for Windows x64 works with Wayloom Companion to translate WoW Forever chat in 24 languages.

[![Download for Windows x64](download-en.svg)](https://github.com/RememberingMe/Wayloom/releases/download/v0.2.32/Wayloom-Studio-0.2.32-Setup.exe)

[Studio 0.2.32 installer (.exe)](https://github.com/RememberingMe/Wayloom/releases/download/v0.2.32/Wayloom-Studio-0.2.32-Setup.exe) · [Latest release, portable ZIP and checksums](https://github.com/RememberingMe/Wayloom/releases/latest)

## Installation

1. Run the installer above and confirm your WoW Forever folder.
2. **Wayloom Companion is required and installs separately.** If Setup shows a green indicator for the add-on, skip to step 3. Otherwise, search for **Wayloom Companion** in the CurseForge app for WoW Forever or [download the ZIP from CurseForge](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all) and extract the `WayloomCompanion` folder into `_forever_\Interface\AddOns`.
3. Keep Studio running and restart WoW. Enable **Wayloom Companion** and **Wayloom Runtime** in the add-on list. Type `/wl status` in chat to check the connection.

**Studio updates leave Companion untouched.** Update the add-on through CurseForge. Studio settings show its version and compatibility. If the add-on is missing, settings offer a link to the ZIP files and a button to open the CurseForge app when detected.

Studio starts with Windows by default. You can turn this off in Studio settings. Updates keep your choice.

## Interface language

Choose the Studio language in Setup, when confirming a manual update from Studio 0.2.32 or later, or in Settings. Automatic follows the Windows display language. Companion uses the game language. Both fall back to English. Choose English, German, Spanish, French, Russian, Brazilian Portuguese or Simplified Chinese independently in Studio settings and in the add-on’s **Settings** below the module list. This does not change the translation target.

On first setup, incoming translation uses the game language when supported, otherwise English. Existing choices are kept. Open `/wayloom` to see the setup guide and copy the project URL with Ctrl+C if Studio is not connected.

## Privacy and game compatibility

With Companion 0.2.30 or newer, Studio remembers exact shared chat translations on this PC by default. Whispers, Battle.net conversations, drafts and tests are excluded. In Settings, clear the memory or disable it to erase saved translations. Up to 20,000 entries or 20 MB.

Automatic translation may send incoming whispers and other messages to external services. Requesting a translation also sends the draft before you confirm it in chat. [Read the privacy notice](PRIVACY.md#english).

Wayloom reads a visual signal from the foreground game window and uses local font files for replies. Blizzard has not confirmed that this method is permitted. Review the [game terms](https://www.blizzard.com/en-us/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement) before use.

## Translation

- Type your message and press **Shift+Enter** or click the button next to the chat box. Review the translation and press **Enter** to send.
- **Right-click** to choose the target language or restore a draft. **Shift+right-click** opens the add-on settings.
- Keep the game in the foreground during translation. Text is sent to Google or LibreTranslate. Avoid sharing sensitive information.

## Updates

**Studio 0.2.32 checks GitHub on startup and every 12 hours while running.** It downloads updates in the background. Studio waits for active translations, then installs the verified update and restarts in the tray, even while WoW is running. Translation may pause briefly. You can keep playing. If the new app fails its startup check, the updater attempts to restore the previous version.

Automatic updates are on by default. You can turn them off in **Settings** and still use **Check for updates** from the tray. Update Wayloom Companion separately through CurseForge.

**Upgrading from 0.2.28 or earlier?** Use the tray menu once to install 0.2.32, or download the installer above if your version has no update option.

Studio verifies the update manifest signature and the installer’s SHA-256 hash. The installer has no Windows publisher signature. This repository distributes compiled releases.

---

## Русский

Читайте сообщения группы на своём языке и отвечайте на языке собеседника. Wayloom Studio для Windows x64 и аддон Wayloom Companion поддерживают 24 языка перевода чата WoW Forever.

[![Скачать для Windows x64](download-ru.svg)](https://github.com/RememberingMe/Wayloom/releases/download/v0.2.32/Wayloom-Studio-0.2.32-Setup.exe)

[Установщик Studio 0.2.32 (.exe)](https://github.com/RememberingMe/Wayloom/releases/download/v0.2.32/Wayloom-Studio-0.2.32-Setup.exe) · [Последний выпуск, ZIP и контрольные суммы](https://github.com/RememberingMe/Wayloom/releases/latest)

## Установка

1. Запустите установщик и проверьте путь к папке WoW Forever.
2. **Для перевода нужен аддон Wayloom Companion. Он устанавливается отдельно.** Если индикатор аддона зелёный, переходите к шагу 3. Если красный, найдите **Wayloom Companion** в приложении CurseForge для WoW Forever или [скачайте ZIP с сайта CurseForge](https://www.curseforge.com/wow/addons/wayloom-companion-chat-translator/files/all) и распакуйте папку `WayloomCompanion` в `_forever_\Interface\AddOns`.
3. Оставьте Studio запущенной и перезапустите WoW. В списке аддонов включите **Wayloom Companion** и **Wayloom Runtime**. Чтобы проверить связь, введите в чате `/wl status`.

**Обновление Studio сохраняет файлы Companion в игре.** Обновляйте аддон через CurseForge. В настройках Studio видны версия и совместимость аддона. Если аддон отсутствует, там появится ссылка на ZIP и кнопка запуска приложения CurseForge, если оно обнаружено.

По умолчанию Studio запускается вместе с Windows. Автозапуск можно отключить в настройках Studio. При обновлении Ваш выбор сохранится.

## Язык интерфейса

Выберите язык Studio в установщике, в настройках или при подтверждении ручного обновления из Studio 0.2.32 и новее. В автоматическом режиме Studio использует язык Windows, а Companion — язык игры. Если язык не поддерживается, интерфейс откроется на английском. Английский, немецкий, испанский, французский, русский, бразильский португальский или упрощённый китайский можно выбрать отдельно в настройках Studio и по кнопке «Настройки» под списком модулей аддона. Язык перевода сообщений при этом сохраняется.

При первой настройке входящие сообщения переводятся на язык игры, если он поддерживается, иначе на английский. Сохранённый выбор остаётся в силе. Если связи со Studio нет, откройте `/wayloom` и скопируйте адрес из справки через Ctrl+C.

## Конфиденциальность и правила игры

С Companion 0.2.30 или новее Studio по умолчанию запоминает на компьютере точные переводы сообщений из общих и групповых чатов. Личные сообщения, беседы Battle.net, черновики и тесты исключены. В настройках можно очистить или отключить память с удалением записей. До 20 000 записей или 20 МБ.

Автоматический перевод может передавать внешним сервисам входящие сообщения, включая личные. При запросе перевода черновик тоже передаётся до подтверждения отправки в чат. [Подробнее об обработке сообщений](PRIVACY.md#русский).

Wayloom считывает визуальный сигнал активного окна игры и передаёт ответ через локальные файлы шрифтов. Подтверждения от Blizzard о допустимости этого способа у нас нет. Перед использованием ознакомьтесь с [условиями игры](https://www.blizzard.com/en-us/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement).

## Перевод

- Напишите сообщение и нажмите **Shift+Enter** или кнопку рядом с полем ввода. Проверьте перевод и нажмите **Enter** для отправки.
- **ПКМ** по кнопке открывает выбор языка и восстановление черновика. **Shift+ПКМ** открывает настройки.
- Во время перевода окно игры должно быть активным. Текст для перевода передаётся внешним сервисам Google или LibreTranslate. Не отправляйте конфиденциальные данные.

## Обновления

**Studio 0.2.32 проверяет GitHub при запуске и каждые 12 часов работы.** Обновления загружаются в фоне. Studio дожидается завершения текущих переводов, устанавливает проверенную версию и перезапускается в трее. Можно продолжать играть в WoW. Во время перезапуска возможна короткая пауза в переводе. Если новая версия не проходит проверку запуска, установщик пытается восстановить предыдущую.

Автообновление включено по умолчанию. Его можно отключить в **Настройках**. Пункт **Проверить обновления** в трее останется доступен. Обновляйте Wayloom Companion отдельно через CurseForge.

**У Вас Studio 0.2.28 или более ранняя версия?** Один раз установите 0.2.32 через меню в трее. Если в меню нет проверки обновлений, скачайте установщик по ссылке выше.

Studio проверяет подпись манифеста обновления и SHA-256 установщика. Это не подпись издателя Windows. В репозитории размещаются готовые выпуски приложения.
