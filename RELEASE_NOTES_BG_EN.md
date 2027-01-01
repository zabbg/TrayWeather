# TrayWeather 1.37.2 — Bulgarian Edition & Temperature Tray Improvements

> Community build by zabbg, based on TrayWeather 1.37.2. This is an unofficial Windows test release, not an upstream release. Tested on Windows 11; other systems and configurations may behave differently.

## English

### What's new
- **Bulgarian interface:** Added the Bulgarian translation (`bg_BG`) to the application's language selector and Qt translation resources.
- **Temperature icon:** Improved degree-symbol rendering and positioning in the Windows notification area, drawing the symbol separately from the temperature digits.
- **Adjustable temperature text scale:** Added a dedicated **Temperature text scale** setting to fine-tune the size of the digits in the system tray; the value is saved and restored.
- **Preview and rendering:** Updated the tray temperature rendering logic while retaining existing font, color and icon configuration options.
- **Portable Windows test package:** Added a GitHub Actions build workflow that bundles Qt components, SVG support, MinGW runtime libraries and OpenSSL dependencies for easier testing.

### Known limitation
The Windows system tray icon has very limited space. Two-digit and especially negative temperatures with a degree symbol may still look smaller or crowded. For best readability, turn off the degree symbol or adjust **Temperature text scale** and the font.

### Installation
Download the Windows ZIP artifact or attached release archive, extract **all files and folders** to the same directory, and run `TrayWeather.exe`. Do not launch the executable without its bundled DLLs and Qt plugin folders. To select Bulgarian, open **Settings → Other → Language → Български**. Existing configuration is generally retained; backing up settings before testing is recommended.

### Project and credits
Original project: [FelixdelasPozas/TrayWeather](https://github.com/FelixdelasPozas/TrayWeather).
Community fork: [zabbg/TrayWeather](https://github.com/zabbg/TrayWeather).
Bulgarian localization and community build improvements by **zabbg**. Licensed under the original project's license.

---

## Български

### Какво е новото
- **Български интерфейс:** Добавен е преводът `bg_BG` в списъка с езици и ресурсите на приложението.
- **Температура в системната област:** Подобрено е изчертаването и позиционирането на символа за градус, който се визуализира отделно от цифрите.
- **Регулируем размер на температурата:** Добавена е самостоятелна настройка **Temperature text scale** за промяна на размера на цифрите в системната област. Стойността се запаметява.
- **Визуализация и настройки:** Актуализирано е изчертаването на температурата, като са запазени съществуващите възможности за избор на шрифт, цвят и настройки на иконата.
- **Преносим тестов пакет за Windows:** Добавена е автоматична компилация чрез GitHub Actions, която включва необходимите Qt компоненти, SVG поддръжка, MinGW библиотеки и OpenSSL зависимости.

### Известно ограничение
Пространството в иконата на Windows е ограничено. При двуцифрени и особено отрицателни температури със символ за градус надписът може да остане дребен или сгъстен. За по-добра четливост може да изключите символа за градус или да настроите **Temperature text scale** и шрифта.

### Инсталиране
Изтеглете ZIP архива за Windows, разархивирайте **всички файлове и подпапки** заедно и стартирайте `TrayWeather.exe`. Програмата изисква включените DLL файлове и папки с Qt плъгини. За български език отворете **Настройки → Други → Език → Български**. Препоръчва се да запазите резервно копие на настройките преди тестване.

### Проект и авторство
Оригинален проект: [FelixdelasPozas/TrayWeather](https://github.com/FelixdelasPozas/TrayWeather).
Потребителска версия: [zabbg/TrayWeather](https://github.com/zabbg/TrayWeather).
Български превод и подобрения по компилацията от **zabbg**. Важи лицензът на оригиналния проект.
