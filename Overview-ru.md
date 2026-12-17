# Murm386 — документация на русском языке

[English documentation](Overview) · [Скачать прошивку](https://github.com/DnCraptor/murm386/releases) · [Исходный код](https://github.com/DnCraptor/murm386)

Murm386 — прошивка для микроконтроллеров RP2350, реализующая совместимую с PC/AT среду. Она объединяет эмулятор x86 на базе ядра XRIP 386, нативную реализацию FreeDOS, эмуляцию периферии PC и, в соответствующих сборках, динамическую трансляцию x86-кода в ARM (JIT).

В отличие от обычного эмулятора PC, часть системных функций выполняется непосредственно на ARM. Обычные программы DOS остаются x86-программами; нативные приложения ELF/EZ выполняются непосредственно на RP2350. Название проекта не означает эмуляцию конкретного PC с фиксированной частотой процессора.

## С чего начать

- [Выбор прошивки и первый запуск](Getting-Started-ru)
- [Часто задаваемые вопросы (FAQ)](FAQ-ru)
- [Горячие клавиши и настройки](BIOS-Setup-ru)
- [Дисковый менеджер и USB](Disk-Manager-ru)
- [Совместимость DOS, игры, EMS и LTEMM](DOS-Compatibility-ru)
- [Wi-Fi-модем и доступ к сети](WiFi-Modem-ru)
- [Запуск нативного Doom](Native-Doom-ru)
- [Нативный X-COM: UFO Defense](Native-XCOM-ru)
- [Устранение неполадок и отчёты о тестировании](Troubleshooting-ru)

## Остальные разделы Wiki (на английском)

Русскоязычные руководства охватывают основные пользовательские сценарии версии 1.38. Это не полный перевод всей Wiki. Подробные справочники пока доступны на английском:

| Тема | Страницы |
| --- | --- |
| Аппаратная часть | [Платы](Supported-Hardware), [распиновка](Board-Pinouts), [подключение периферии](External-Peripherals), [сопроцессор EXT](Coprocessor) |
| Видео, звук, ввод | [Видео](Video-Modes), [матрица режимов](Video-Mode-Matrix), [звук](Audio), [устройства ввода](Input-Devices), [ресурсы PC](PC-Hardware-Reference) |
| Настройка и диагностика | [Параметры config.ini](Configuration-Reference), [диагностика](Diagnostics-Reference), [тестирование UAT](UAT-Guide), [отчёты сообщества](Community-Test-Reports) |
| Программы | [FCOM](FCOM-Reference), [каталог приложений](Application-Catalog), [WINN](WINN-Guide), [Frank DEV Commander](Frank-DEV-Commander), [совместимость игр](Game-Compatibility) |
| Производительность | [Бенчмарки](Benchmarks), [оптимизация](Performance-Tuning), [CPU и JIT](CPU-and-JIT), [кэш JIT](JIT-Cache) |
| Разработка | [Нативные приложения](Native-Applications), [DOS API](Native-DOS-API), [FRANK ABI](FRANK-ABI), [инструменты](Development-Tools), [сборка](Building-from-Source), [CMake](CMake-Reference) |
| Архитектура | [Память](Memory-Architecture), [устройства PC](PC-Device-Architecture), [термины](Glossary) |

Для разработчиков также есть [справочник DOS API на русском языке](https://github.com/DnCraptor/murm386/blob/main/apps/api/DOS-API-REFERENCE-ru.md).

Названия пунктов меню, параметры, имена файлов и команды сохранены в оригинальном виде, чтобы их можно было найти в прошивке. Сведения о возможностях сборок не означают, что все сочетания оборудования и программ прошли аппаратное тестирование.
