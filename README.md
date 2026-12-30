<p align="center"><img src="screens/vybe.png" width="100" alt="Логотип VYBE"></p>
<h1 align="center">VYBE · Яндекс Музыка</h1>
<p align="center">Плеер для Windows и браузера с темами, статистикой и статусом в Discord<br><a href="#desktop">Desktop 0.5.2 Beta</a> · <a href="#browser">Расширение 0.9.5 Beta</a> · <a href="https://github.com/veinlegenda">veinlegenda</a></p>

<a id="download"></a>
## Скачать

| Вариант | Скачать |
|---|---|
| **Windows x64** · с ярлыками | [Установить VYBE Desktop](https://github.com/veinlegenda/VYBE-YANDEX-MUSIC-COMPANION/releases/download/desktop-v0.5.2-beta/VYBE-Setup.exe) |
| **Windows x64** · запуск из папки | [Скачать переносную версию](https://github.com/veinlegenda/VYBE-YANDEX-MUSIC-COMPANION/releases/download/desktop-v0.5.2-beta/VYBE-Portable.zip) |
| **Расширение** · Firefox, Chrome, Edge и другие | [Выбрать браузер](#browser) |

<a id="desktop"></a>
## VYBE Desktop · 0.5.2 Beta

> [!IMPORTANT]
> **Приложение находится в открытом бета-тестировании.** Мы продолжаем дорабатывать VYBE Desktop. Возможны ошибки, задержки и повышенный расход памяти. [Расскажи о проблеме](https://github.com/veinlegenda/VYBE-YANDEX-MUSIC-COMPANION/issues) — укажи версию Windows и шаги, на которых она возникает.

1. Выбери один из двух файлов для Windows в таблице выше. Запусти **VYBE-Setup.exe** или распакуй **VYBE-Portable.zip** целиком и открой **VYBE.exe**. Нужен [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
2. Нажми **Яндекс Музыка**, проверь адрес сайта Яндекса, войди в аккаунт и нажми **К плееру**. Отдельное расширение для Desktop не требуется.
3. Для отображения трека в Discord открой настольный Discord и включи **Настройки → Discord → Rich Presence**. Мост уже входит в Desktop.
4. Для проверки новых версий открой **Настройки → Основные**. Установка обновлений выполняется вручную. Перед обновлением полностью закрой VYBE, включая значок в трее.

Файлы без цифровой подписи. [Описание выпуска](https://github.com/veinlegenda/VYBE-YANDEX-MUSIC-COMPANION/releases/tag/desktop-v0.5.2-beta) · [Контрольные суммы SHA-256](https://github.com/veinlegenda/VYBE-YANDEX-MUSIC-COMPANION/releases/download/desktop-v0.5.2-beta/SHA256SUMS.txt)

Профиль Яндекса хранится в <code>%LOCALAPPDATA%\VYBE\Desktop\Profile</code> на этом ПК. На общем компьютере используй **Выйти из Яндекса** в окне сайта. Установленная и переносная версии используют один профиль.

<a id="browser"></a>
## Расширение для браузера · 0.9.5 Beta

Выбери **один ZIP** под свой браузер. Для работы плеера достаточно этого архива и открытой вкладки [Яндекс Музыки](https://music.yandex.ru/). Установщик для Windows нужен только для дополнительных функций.

| Платформа | Файл | Статус |
|---|---|---|
| Mozilla Firefox | [Скачать VYBE-Firefox.zip](https://github.com/veinlegenda/VYBE-YANDEX-MUSIC-COMPANION/raw/refs/heads/main/downloads/VYBE-Firefox.zip) | Проверена временная установка |
| Microsoft Edge | [Скачать VYBE-Chromium.zip](https://github.com/veinlegenda/VYBE-YANDEX-MUSIC-COMPANION/raw/refs/heads/main/downloads/VYBE-Chromium.zip) | Проверены запуск, окно расширения и фоновая служба |
| Google Chrome, Opera, Opera GX, Яндекс Браузер, Brave, Vivaldi | [Скачать VYBE-Chromium.zip](https://github.com/veinlegenda/VYBE-YANDEX-MUSIC-COMPANION/raw/refs/heads/main/downloads/VYBE-Chromium.zip) | Экспериментальная поддержка, нужна проверка в каждом браузере |
| Discord, мини-плеер поверх окон и глобальные клавиши в Windows | [Скачать VYBE-Discord-Setup.exe](https://github.com/veinlegenda/VYBE-YANDEX-MUSIC-COMPANION/raw/refs/heads/main/downloads/VYBE-Discord-Setup.exe) | Отдельный необязательный компонент |

[Контрольные суммы SHA-256](downloads/SHA256SUMS.txt) · [Сообщить об ошибке](https://github.com/veinlegenda/VYBE-YANDEX-MUSIC-COMPANION/issues)

**Не нажимай Code → Download ZIP.** Это архив всего репозитория. Ссылки в таблице ведут сразу к нужным файлам.

![Главная страница VYBE с плеером и визуализатором](screens/home.png)

## Установка расширения

Распакуй скачанный ZIP. В Windows щёлкни по архиву правой кнопкой мыши → **Извлечь всё**. Сохрани файлы в постоянной папке, например `Документы\VYBE`. В ней должны лежать `manifest.json`, `index.html` и папка `images`. Браузеру нужна именно эта папка. Не открывай `index.html` двойным кликом.

### Firefox

1. Скопируй `about:debugging#/runtime/this-firefox` в адресную строку и нажми Enter.
2. Нажми **Загрузить временное дополнение…**.
3. Открой распакованную папку Firefox и выбери **файл** `manifest.json`.
4. Найди VYBE в меню расширений. При желании закрепи значок на панели.

Сборка пока без подписи Mozilla. После полного перезапуска Firefox повтори шаги 1–3. Не отключай проверку подписей. [Инструкция Mozilla](https://extensionworkshop.com/documentation/develop/temporary-installation-in-firefox/).

### Google Chrome

1. Открой `chrome://extensions/`.
2. В правом верхнем углу включи **Режим разработчика**.
3. Нажми **Загрузить распакованное расширение** и выбери **папку** с `manifest.json` из Chromium ZIP.
4. Нажми значок пазла на панели и закрепи VYBE. [Справка Chrome](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world).

### Microsoft Edge

1. Открой `edge://extensions/`.
2. Включи **Режим разработчика** в боковом меню. Если меню скрыто, открой ☰.
3. Нажми **Загрузить распакованное расширение** и выбери папку Chromium с `manifest.json`.
4. В меню расширений включи отображение VYBE на панели. [Справка Microsoft](https://learn.microsoft.com/microsoft-edge/extensions/getting-started/extension-sideloading).

### Opera и Opera GX

1. Открой `opera://extensions/` или нажми Ctrl + Shift + E в Windows.
2. Включи **Режим разработчика** и нажми **Загрузить распакованное расширение**.
3. Выбери папку из Chromium ZIP. Проверь, что VYBE включён и имеет доступ к сайту музыки. [Справка Opera](https://help.opera.com/en/extensions/testing/).

### Яндекс Браузер

1. Открой `browser://extensions/` и проверь, есть ли режим разработчика.
2. Если доступна загрузка распакованного расширения, включи режим разработчика и укажи папку из Chromium ZIP.
3. Если кнопки нет или браузер деактивирует дополнение, установка этой бета-версии в таком режиме недоступна. Не отключай защиту. Попробуй Edge или Firefox. [Ограничения Яндекс Браузера](https://www.yandex.ru/support/browser/ru/personalization/extension).

### Brave, Vivaldi и другие браузеры

Для Brave открой `brave://extensions/`, для Vivaldi — `vivaldi://extensions/`. Если браузер поддерживает Manifest V3 и загрузку распакованных расширений, повтори шаги для Chrome. В рабочих и учебных профилях установку может ограничивать администратор.

Для [Safari](https://developer.apple.com/safari/extensions/) нужна отдельная сборка. Версий для iPhone, iPad и Android в этом выпуске нет. Установщик Discord предназначен для Windows.

## Первый запуск расширения

1. Открой [Яндекс Музыку](https://music.yandex.ru/) **в том же браузере и профиле**, где установлен VYBE. Войди на сайте. Если вкладка уже была открыта, перезагрузи её.
2. Включи трек. Оставь вкладку открытой. Если браузер запрещает воспроизведение, сначала нажми Play на сайте.
3. Нажми значок **VYBE → Открыть VYBE**. Проверь, что название и время совпадают с плеером на сайте.
4. В **Оформлении** выбери макет, фон и палитру. Клавиша F открывает полноэкранный режим. Клавиши можно переназначить в настройках.

<details><summary><b>Оформление, профиль и звук · скриншоты</b></summary>

![Выбор макета и фона](screens/themes.png)

![Рамки аватара, титулы и витрина](screens/rating.png)

![Эквалайзер и параметры Discord](screens/settings.png)

Скриншоты сделаны на тестовых данных. Прогресс зависит от истории прослушивания, которую VYBE записал в этом профиле браузера.

</details>

## Discord и мини-плеер для расширения в Windows

В этой сборке проверены встроенные файлы установщика. Установка в Windows и передача активности в запущенный Discord требуют проверки на реальном компьютере.

1. Установи расширение. Для статуса запусти настольный Discord и войди в аккаунт.
2. Скачай **VYBE-Discord-Setup.exe** из таблицы. Файл без цифровой подписи. Проверь источник и контрольную сумму перед запуском. Если Windows блокирует установку, не отключай защиту.
3. Запусти файл и нажми **Установить / обновить**. Программа регистрирует локальный компонент для текущего пользователя Windows. Свой Discord Application ID, токен или пароль вводить не нужно.
4. Перезагрузи расширение, затем вкладки Яндекс Музыки и VYBE. В настройках VYBE включи **Discord Rich Presence**. В Discord проверь разрешение на показ активности.
5. Во время воспроизведения проверь профиль с другого аккаунта. На паузе статус скрывается. В настройках можно скрыть трек или исполнителя, отключить обложку, прогресс и кнопку прослушивания.

Для удаления закрой браузеры, снова запусти установщик и нажми **Удалить**. Расширение удаляется отдельно на странице расширений браузера. Компонент связывается с браузером через Native Messaging ([Chrome](https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging), [Edge](https://learn.microsoft.com/en-us/microsoft-edge/extensions/developer-guide/native-messaging)). Работа моста в Opera и Яндекс Браузере ещё не подтверждена.

## Обновления расширения

Внизу **Настроек** нажми **Проверить обновления**. По желанию включи ежедневную проверку при открытии VYBE. Расширение запрашивает на GitHub только номер версии. Обновление устанавливается вручную.

Скачай свежий ZIP для своего браузера и распакуй его поверх файлов в прежней папке. Не удаляй расширение. Нажми **Обновить / Перезагрузить** на его карточке, затем обнови вкладки музыки и VYBE. Для Firefox используй страницу временных дополнений.

## Данные и ограничения

- VYBE использует текущую сессию Яндекса для управления плеером и работы с коллекцией. Доступность текста, очереди, обложек и эквалайзера зависит от трека, аккаунта и версии сайта.
- Настройки, статистика, история поиска и достижения хранятся локально. Переустановка или очистка данных профиля может сбросить их.
- Когда активность включена и локальный компонент установлен, сведения о воспроизведении передаются в Discord. Отключи Rich Presence, если хочешь слушать приватно.
- Проверка обновлений обращается к GitHub. Данные аккаунта и названия треков в запрос не включаются.
- Это независимый проект. Он не связан с Яндексом или Discord и не предоставляет доступ к музыке в обход условий сервиса.

Если что-то не работает, укажи в [Issues](https://github.com/veinlegenda/VYBE-YANDEX-MUSIC-COMPANION/issues) версию браузера, ОС, версию VYBE, действие и результат. Удали со скриншотов личные данные. Не отправляй cookies, токены и пароли.

**Автор** · [@veinlegenda](https://github.com/veinlegenda)
