![Wayloom Companion](Wayloom-Cover.png)

# Wayloom Studio

Read group chat in your language and reply in theirs. Wayloom Studio for Windows x64 works with Wayloom Companion to translate WoW Forever chat in 24 languages.

**[Download the latest Windows release](https://github.com/RememberingMe/Wayloom/releases/latest)**

## Installation

1. Under Assets, select `Wayloom-Studio-…-Setup.exe`.
2. Check the game folder. Setup installs Companion if missing. To update an existing copy, select **Update installed add-on**.
3. Start Studio and restart the game. Enable Wayloom Companion and Wayloom Runtime. Type `/wl status` to check the connection.

Setup enables Windows startup on first install. Change it in Studio settings. Upgrades keep your choice. To repair an existing Companion installation, open **Settings → Reinstall / repair add-on**. A newer or unrecognized copy is left in place.

## Interface language

Studio uses the Windows display language. Companion uses the game language. Both fall back to English. Choose English, German, Spanish, French, Russian, Brazilian Portuguese or Simplified Chinese independently in Studio settings and in the add-on’s **Settings** below the module list. This does not change the translation target.

On first setup, incoming translation uses the game language when supported, otherwise English. Existing choices are kept. Open `/wayloom` to see the setup guide and copy the project URL with Ctrl+C if Studio is not connected.

## Privacy and game compatibility

Automatic translation may send incoming whispers and other messages to external services. Requesting a translation also sends the draft before you confirm it in chat. [Read the privacy notice](PRIVACY.md#english).

Wayloom reads a visual signal from the foreground game window and uses local font files for replies. Blizzard has not confirmed that this method is permitted. Review the [game terms](https://www.blizzard.com/en-us/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement) before use.

## Translation

- Type your message and press **Shift+Enter** or click the button next to the chat box. Review the translation and press **Enter** to send.
- **Right-click** to choose the target language or restore a draft. **Shift+right-click** opens the add-on settings.
- Keep the game in the foreground during translation. Text is sent to Google or LibreTranslate. Avoid sharing sensitive information.

## Updates

Starting with 0.2.23, Studio checks for releases at startup. Choose **Check for updates** in the tray menu and confirm the download. Earlier versions require one manual upgrade.

Studio verifies the update manifest signature and the installer’s SHA-256 hash. The installer has no Windows publisher signature. This repository distributes compiled releases.

---

## Русский

Читайте сообщения группы на своём языке и отвечайте на языке собеседника. Wayloom Studio для Windows x64 и аддон Wayloom Companion поддерживают 24 языка перевода чата WoW Forever.

**[Скачать последнюю версию для Windows](https://github.com/RememberingMe/Wayloom/releases/latest)**

## Установка

1. В разделе Assets выберите файл `Wayloom-Studio-…-Setup.exe`.
2. Проверьте путь к игре. Если Companion отсутствует, установщик добавит его. Чтобы обновить уже установленный аддон из комплекта, отметьте «Обновить установленный аддон».
3. Запустите Studio и перезапустите игру. Оставьте включёнными Wayloom Companion и Wayloom Runtime. Команда `/wl status` показывает состояние связи.

При первой установке Studio включается автозапуск Windows. Его можно отключить в настройках Studio. Обновление сохраняет Ваш выбор. Для восстановления установленного Companion откройте **Настройки → Переустановить / восстановить аддон**. Более новая или неизвестная версия сохраняется.

## Язык интерфейса

Studio использует язык Windows, а Companion — язык игры. Если язык не поддерживается, интерфейс откроется на английском. Английский, немецкий, испанский, французский, русский, бразильский португальский или упрощённый китайский можно выбрать отдельно в настройках Studio и по кнопке «Настройки» под списком модулей аддона. Язык перевода сообщений при этом сохраняется.

При первой настройке входящие сообщения переводятся на язык игры, если он поддерживается, иначе на английский. Сохранённый выбор остаётся в силе. Если связи со Studio нет, откройте `/wayloom` и скопируйте адрес из справки через Ctrl+C.

## Конфиденциальность и правила игры

Автоматический перевод может передавать внешним сервисам входящие сообщения, включая личные. При запросе перевода черновик тоже передаётся до подтверждения отправки в чат. [Подробнее об обработке сообщений](PRIVACY.md#русский).

Wayloom считывает визуальный сигнал активного окна игры и передаёт ответ через локальные файлы шрифтов. Подтверждения от Blizzard о допустимости этого способа у нас нет. Перед использованием ознакомьтесь с [условиями игры](https://www.blizzard.com/en-us/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement).

## Перевод

- Напишите сообщение и нажмите **Shift+Enter** или кнопку рядом с полем ввода. Проверьте перевод и нажмите **Enter** для отправки.
- **ПКМ** по кнопке открывает выбор языка и восстановление черновика. **Shift+ПКМ** открывает настройки.
- Во время перевода окно игры должно быть активным. Текст для перевода передаётся внешним сервисам Google или LibreTranslate. Не отправляйте конфиденциальные данные.

## Обновления

С версии 0.2.23 Studio проверяет новые выпуски при запуске. Для установки выберите **Проверить обновления** в меню значка в трее и подтвердите загрузку. Пользователям более старых версий нужно один раз запустить новый установщик вручную.

Studio проверяет подпись манифеста обновления и SHA-256 установщика. Это не подпись издателя Windows. В репозитории размещаются готовые выпуски приложения.

