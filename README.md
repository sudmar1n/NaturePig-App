<p align="center"><img src="docs/icon.png" width="96" alt=""></p>

<h1 align="center">NaturePig</h1>

NaturePig наблюдает за свиньями по видеозаписи или с камеры. Программа распознаёт животных, присваивает им номера и учитывает двигательную активность. В отчёте доступны этограмма, время покоя и движения, посещение выделенных зон и показатели группы. Масса животного оценивается по площади контура с подстройкой по контрольному взвешиванию.

Программа отмечает животных, у которых по видео наблюдается необычная активность или длительная неподвижность. Эти сигналы помогают выбрать животных для осмотра. Результаты можно сохранить в PDF, CSV и рисунки. Видео анализируется на компьютере пользователя.

## Скачать NaturePig 1.1.0 Beta 3

В бета-версии «Рамки» включены по умолчанию. Вкладка «Станки» поддерживает до шести камер, периодические сводки PDF и CSV и отправку PDF по почте. При резком изменении групповой активности программа сохраняет до пяти минут видео до события.

| Компьютер | Установщик |
|---|---|
| Windows 10 и 11 (64-разрядная) | [NaturePig_Setup.exe](https://github.com/sudmar1n/NaturePig-App/releases/download/v1.1.0-beta.3/NaturePig_Setup.exe) |
| Mac с процессором Apple Silicon (M1 и новее) | [NaturePig-mac-arm64.dmg](https://github.com/sudmar1n/NaturePig-App/releases/download/v1.1.0-beta.3/NaturePig-mac-arm64.dmg) |

[Описание Beta 3](https://github.com/sudmar1n/NaturePig-App/releases/tag/v1.1.0-beta.3) · [Контрольные суммы SHA-256](https://github.com/sudmar1n/NaturePig-App/releases/download/v1.1.0-beta.3/SHA256SUMS.txt) · [Предыдущая Beta 2](https://github.com/sudmar1n/NaturePig-App/releases/tag/v1.1.0-beta.2)

Образ для Mac не нотарифицирован Apple. Gatekeeper может заблокировать первый запуск. Непрерывная 24-часовая работа на физических камерах ещё не проверена.

## Скачать NaturePig 1.0

| Компьютер | Файл |
|---|---|
| Windows 10 и 11 (64-разрядная) | [NaturePig_Setup.exe](https://github.com/sudmar1n/NaturePig-App/releases/download/v1.0/NaturePig_Setup.exe) |
| Mac с процессором Apple Silicon (M1 и новее) | [NaturePig-mac-arm64.dmg](https://github.com/sudmar1n/NaturePig-App/releases/download/v1.0/NaturePig-mac-arm64.dmg) |
| Руководство по установке и активации | [NaturePig_Rukovodstvo_po_ustanovke.pdf](https://github.com/sudmar1n/NaturePig-App/releases/download/v1.0/NaturePig_Rukovodstvo_po_ustanovke.pdf) |

[Все выпуски](https://github.com/sudmar1n/NaturePig-App/releases) · [Контрольные суммы SHA-256 для версии 1.0](https://github.com/sudmar1n/NaturePig-App/releases/download/v1.0/SHA256SUMS.txt)

## Установка

**Windows.** Скачайте и запустите `NaturePig_Setup.exe`. Права администратора для установки не требуются.

**macOS.** Откройте `NaturePig-mac-arm64.dmg` и перетащите NaturePig в папку «Программы» (Applications).

Подробные шаги и окно первого запуска показаны в [руководстве по установке](https://github.com/sudmar1n/NaturePig-App/releases/download/v1.0/NaturePig_Rukovodstvo_po_ustanovke.pdf).

## Купить подписку и активировать программу

Программа работает по годовой подписке. [Запросите условия покупки по электронной почте](mailto:shalaxov.vlad@bk.ru?subject=NaturePig%20%E2%80%94%20%D0%BF%D0%BE%D0%B4%D0%BF%D0%B8%D1%81%D0%BA%D0%B0).

<p align="center"><img src="docs/activation.png" width="520" alt="Окно активации NaturePig"></p>

1. Запустите NaturePig. В окне активации нажмите «Скопировать» рядом с кодом компьютера.
2. Отправьте код на [shalaxov.vlad@bk.ru](mailto:shalaxov.vlad@bk.ru) и укажите название хозяйства или организации.
3. Вставьте полученный ключ, который начинается с `LIC1-`, и нажмите «Активировать».

Ключ вводится один раз. За 30 дней до окончания подписки программа напомнит о продлении. Результаты анализов сохраняются и после окончания срока подписки.

## Требования для версии 1.0

| | Windows | macOS |
|---|---|---|
| Система | Windows 10, 11 (x64) | macOS 12 и новее |
| Процессор | 4 ядра и более | Apple Silicon (M1 и новее) |
| Память | от 8 ГБ, лучше 16 ГБ | от 8 ГБ, лучше 16 ГБ |

Источники видео в версии 1.0 — видеофайлы, камера компьютера и IP-камеры с автоматическим переподключением при обрыве связи.

## Автор

Шалахов Владислав Дмитриевич, [shalaxov.vlad@bk.ru](mailto:shalaxov.vlad@bk.ru).

В этом репозитории размещаются установочные файлы и документация NaturePig.
