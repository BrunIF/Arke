<p align="center"><img src="crates/app/assets/brand/arke.svg" width="96" alt="Логотип Arke"></p>

<h1 align="center">Arke</h1>

<p align="center"><b>Провідник для Windows, який ніколи не зависає.</b><br>
Рендеринг на GPU, написаний на Rust, один невеликий exe.</p>

<p align="center">
  <a href="https://github.com/Koimsurai/Arke/releases"><img src="https://img.shields.io/github/v/release/Koimsurai/Arke?label=version&color=c2410c" alt="Останній випуск"></a>
  <a href="https://github.com/Koimsurai/Arke/stargazers"><img src="https://img.shields.io/github/stars/Koimsurai/Arke?style=flat&label=stars&color=c2410c" alt="Зірки на GitHub"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-c2410c" alt="Windows 10 і 11">
  <a href="#попередній-перегляд-linux"><img src="https://img.shields.io/badge/Linux-beta-c2410c" alt="Linux (бета)"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-c2410c" alt="AGPL-3.0"></a>
</p>

<p align="center">
  <a href="https://trendshift.io/repositories/358399"><picture><source media="(prefers-color-scheme: dark)" srcset="https://trendshift.io/api/badge/trendshift/repositories/358399/daily?language=Rust&theme=dark"><img src="https://trendshift.io/api/badge/trendshift/repositories/358399/daily?language=Rust" width="250" height="55" alt="Trendshift: №1 репозиторій Rust дня"></picture></a>
  <a href="https://upstar.dev/r/Koimsurai/Arke"><picture><source media="(prefers-color-scheme: dark)" srcset="https://upstar.dev/badge/Koimsurai/Arke/award/windows-dark.svg"><img src="https://upstar.dev/badge/Koimsurai/Arke/award/windows.svg" width="250" height="55" alt="Upstar, Windows: №1 за зростанням тижня"></picture></a>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru.md">Русский</a> · <a href="README.fr.md">Français</a> · <a href="README.ko.md">한국어</a> · <b>Українська</b></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.webp">
  <img src=".github/assets/hero.webp" alt="Arke показує папку з областю перегляду та контекстним меню">
</picture>

<div align="center">

### Завантаження

| | x64 | ARM64 |
| --- | --- | --- |
| **Інсталятор** | [arke-setup.exe](https://github.com/Koimsurai/Arke/releases/latest/download/arke-setup.exe) | [arke-arm64-setup.exe](https://github.com/Koimsurai/Arke/releases/latest/download/arke-arm64-setup.exe) |
| **Портативна версія** | [arke.exe](https://github.com/Koimsurai/Arke/releases/latest/download/arke.exe) | [arke-arm64.exe](https://github.com/Koimsurai/Arke/releases/latest/download/arke-arm64.exe) |

Не знаєте, який вибрати? Більшість ПК — x64.

[Усі випуски](https://github.com/Koimsurai/Arke/releases) · [Scoop](#встановлення) · [Попередній перегляд Linux](#попередній-перегляд-linux)

</div>

> [!IMPORTANT]
> Arke публікується лише тут, у [GitHub Releases](https://github.com/Koimsurai/Arke/releases), і через [Scoop bucket](https://github.com/Koimsurai/scoop-bucket), із дзеркалом на [SourceForge](https://sourceforge.net/projects/arke/). Інші сайти завантажень не належать мені, і їхні файли не збігаються з офіційними випусками; `arke-explorer.com` і `github.com/arke-file-explorer` [поширюють шкідливе програмне забезпечення](https://github.com/Koimsurai/Arke/issues/1034). Кожен випуск містить контрольні суми SHA-256 для перевірки, і Arke ніколи не запитує права адміністратора під час першого запуску.

<table align="center">
  <tr>
    <td align="center" width="25%"><h3>0,2 с</h3>20 000 файлів до кошика<br><sub>Провідник: 47 с</sub></td>
    <td align="center" width="25%"><h3>0,7 с</h3>щоб відкрити папку зі 100 000 файлів<br><sub>Провідник: 2–3 с</sub></td>
    <td align="center" width="25%"><h3>10 с</h3>щоб проіндексувати диск із 4 мільйонів файлів<br><sub>Everything: 21 с</sub></td>
    <td align="center" width="25%"><h3>0</h3>телеметрії, облікових записів<br>чи реклами<br><sub>безкоштовно й з відкритим кодом</sub></td>
  </tr>
</table>

## Чому Arke

- **Він завжди чуйний.** Побудова списку, сортування, мініатюри, пошук і файлові операції
  виконуються поза потоком інтерфейсу. Недоступний мережевий ресурс або папка зі 100 000 файлів
  не заважають прокручувати, вводити текст чи перемикати вкладки.
- **Він миттєво знаходить будь-що.** Arke підтримує індекс імен файлів локальних дисків,
  актуальний у момент відкриття.
- **Він створений для багатьох папок одночасно.** Вкладки на вертикальній бічній панелі, робочі
  області та дві панелі, які переглядають синхронно або порівнюють вміст.
- **Він безпечний для вашої системи.** У Windows нічого не змінюється без вашого запиту ([що може
  змінитися і як це скасовується](docs/system-changes.md)). Розширення оболонки інших програм
  працюють в окремому процесі, тому помилкове не зможе обвалити Arke.

Якщо Arke вам корисний, ⭐ на GitHub допоможе іншим знайти його.

## Можливості

<table>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/layout-editor-dark.webp"><img src=".github/assets/layout-editor.webp" alt="Перетягування кнопки «Видалити» з панелі інструментів до кошика редактора макета"></picture><br><b>Редактор макета</b><br>Перетягуйте кнопки панелі інструментів і розділи бічної панелі просто у вікні та ховайте те, чим не користуєтеся.</td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/photos-dark.webp"><img src=".github/assets/photos.webp" alt="Прокручування перегляду «Фото» з місяцями й роками поруч"></picture><br><b>Перегляд «Фото»</b><br>Зображення у власних пропорціях, без обрізання, з місяцями й роками поруч.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/split-view-dark.webp"><img src=".github/assets/split-view.webp" alt="Вкладка, розділена на дві панелі: ліворуч подробиці, праворуч значки"></picture><br><b>Розділений перегляд</b><br>Дві панелі у вкладці, які переглядають синхронно або порівнюють вміст.</td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/quick-look-dark.webp"><img src=".github/assets/quick-look.webp" alt="Швидкий перегляд файлу Markdown"></picture><br><b>Швидкий перегляд</b><br>Пробіл відкриває перегляд зображень, файлів camera raw, PDF, Office, Markdown, коду, архівів, відео й аудіо.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/context-menu-dark.webp"><img src=".github/assets/context-menu.webp" alt="Контекстне меню Arke"></picture><br><b>Швидке контекстне меню</b><br>Власне меню Arke, а повне меню Windows — за одне клацання.</td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/themes-dark.webp"><img src=".github/assets/themes.webp" alt="Налаштування теми й акцентного кольору, світла та темна"></picture><br><b>Ваші кольори</b><br>Світла, темна й темно-сіра теми, акцентні кольори, відтінок або зображення тла.</td>
  </tr>
</table>

- **Пошук**: під час введення, у папці або на всьому комп’ютері, з фільтрами за типом, розміром і
  датою та пошуком усередині файлів ([синтаксис пошуку](docs/search.md)).
- **Перегляди**: «Подробиці», «Список», значки, стовпці й «Фото». Кожна папка запам’ятовує свій
  перегляд, сортування, групування та стовпці.
- **Файли**: завдання, які можна призупиняти по одному, скасування й повторення, групове
  перейменування та полиця для збирання файлів.
- **Розташування**: мережеві ресурси, що швидко завершуються помилкою поза мережею і приймають багато
  дрібних файлів одразу, стан OneDrive, телефони, SFTP і WebDAV (експериментально), а також архіви
  zip, 7z, tar і RAR.
- **Windows**: за бажанням відкриває папки замість Провідника, а сценарії та засоби запуску можуть
  взаємодіяти з ним ([інтеграція](docs/integration.md)).
- **Клавіатура й екранні читачі**: усе доступне з клавіатури, кожне сполучення можна змінити
  ([посібник з клавіатури](docs/keyboard.md)), і програма працює з екранними читачами (перевірено з
  NVDA).

[Усі можливості](docs/features.md) · [Журнал змін](CHANGELOG.md)

## Продуктивність

<p align="center"><img src=".github/assets/responsive.gif" alt="Arke відкриває папку зі 100 000 файлів, прокручує, пересортовує й фільтрує її одночасно, потім повідомляє про недоступний сервер за секунду, поки перегляд триває (реальний час)"></p>

<table>
  <tr>
    <td width="50%" valign="top"><img src=".github/assets/search-compare.gif" alt="Пошук одного файлу на всьому C: у Провіднику, Files та Arke (швидкість 3×; таймер показує реальні секунди)"><br>Пошук одного файлу на C: у Провіднику, Files та Arke</td>
    <td width="50%" valign="top"><img src=".github/assets/delete-compare.gif" alt="Надсилання тієї самої папки з 20 000 файлів (2,48 ГБ) до кошика: Arke за 0,2 с, Провідник за 47,3 с, потім відновлення з кошика (швидкість 5×; таймери показують реальні секунди)"><br>20 000 файлів до кошика в Arke і Провіднику</td>
  </tr>
</table>

| | Arke | Для порівняння |
| --- | --- | --- |
| Побудова індексу всього диска з нуля (близько 4 мільйонів файлів) | близько 10 с, після цього близько 130 МБ пам’яті | Everything 1.4.1: 21 с, близько 400 МБ |
| Пошук одного файлу будь-де на C: | результати з’являються під час введення | Files 4.3: близько 26 с · Провідник: без результату після 30 с* |
| Відкриття папки зі 100 000 файлів | близько 0,7 с, 128 МБ | File Pilot 0.8.5: 1,0–1,4 с, 563 МБ · Провідник: 2–3 с |
| Надсилання 20 000 файлів (2,48 ГБ) до кошика | 0,2 с | Провідник: 47,3 с |

\* Поза папками, які індексує Windows Search; усередині них Провідник значно швидший.
[Як це вимірювалося](docs/benchmarks.md)

## Встановлення

Обидва завантаження — це той самий Arke з тими самими можливостями й оновленнями:

- **Інсталятор**: додає Arke до меню «Пуск» і до розділу «Параметри › Програми» для вашого
  облікового запису без схвалення адміністратора або для всіх користувачів.
- **Портативна версія**: один exe, який працює з будь-якої папки. «Параметри › Про програму й
  оновлення › **Вилучити Arke з цього комп’ютера**» видаляє його.

За допомогою [Scoop](https://scoop.sh), який потім підтримує його в актуальному стані:

```bash
scoop bucket add arke https://github.com/Koimsurai/scoop-bucket
scoop install arke/arke
```

Arke приблизно раз на годину перевіряє GitHub на нову версію й установлює лише файли, підписані
власним ключем. Exe-файли не мають підпису коду для Windows, тому SmartScreen може попросити
підтвердження під час першого запуску.

### Попередній перегляд Linux

Arke працює і в Linux — поки як попередній перегляд, що входить до кандидатів на реліз: X11 і Wayland,
x86_64 і ARM64. Це встановлює його у вашу домашню папку без прав root:

```bash
curl -fsSL https://github.com/Koimsurai/Arke/releases/latest/download/install.sh | sh
```

[Пакети, дистрибутиви й що вже працює](https://github.com/Koimsurai/Arke/issues/65)

## Часті запитання

<details>
<summary><b>Чи впливає AGPL на мене, якщо я просто користуюся нею вдома або на роботі?</b></summary>

Ні. Ліцензія створює зобов’язання лише тоді, коли ви поширюєте змінений Arke (або надаєте до нього
доступ через мережу); користування, зокрема в компанії, не створює жодних.

</details>

<details>
<summary><b>Що він змінює в моїй системі і як це видалити?</b></summary>

Нічого, якщо ви не попросите. Інсталятор, необов’язкова служба пошуку й необов’язкове налаштування
«Відкривати папки в Arke» записують дані до реєстру, і кожне з них скасовується під час вилучення
або вимкнення. [Що Arke змінює в системі](docs/system-changes.md) перелічує кожен ключ і файл.
«Параметри › Про програму й оновлення › **Вилучити Arke з цього комп’ютера**» видаляє все.

</details>

<details>
<summary><b>Чому SmartScreen або мій антивірус попереджає про нього?</b></summary>

Exe-файли не мають підпису коду, а новий непідписаний exe не має репутації в SmartScreen. Кожен
випуск супроводжується контрольними сумами SHA-256 і перевіркою VirusTotal;
`gh attestation verify arke-<version>.exe -R Koimsurai/Arke` підтверджує, що exe зібрано робочим
процесом випуску цього репозиторію, а ви можете зібрати його з вихідного коду самостійно.

Деякі антивіруси блокують кожну нову версію, доки ви її не дозволите. Якщо він зупиняє нову версію
після оновлення, Arke повертає попередню версію й повідомляє про це; дозвольте `arke.exe` і повторіть
оновлення.

</details>

<details>
<summary><b>Чи буде версія для Linux або macOS?</b></summary>

Linux уже в [попередньому перегляді](#попередній-перегляд-linux). macOS з’явиться пізніше: перше
дослідження показує, що Arke може працювати там, але дати ще немає ([поточний
стан](https://github.com/Koimsurai/Arke/discussions/1314)).

</details>

## Чого Arke не робитиме

Ці питання виникають часто й уже вирішені; [причини та що використовувати натомість](docs/what-arke-wont-do.md).

- **Плагіни, що працюють усередині Arke.** Інші програми взаємодіють з ним через
  [API інтеграції](docs/integration.md).
- **Вставляти код в інші програми за замовчуванням.** Для заміни їхніх діалогів відкриття й
  збереження це було б потрібно; [поточний стан](https://github.com/Koimsurai/Arke/discussions/1288).
- **Самостійно запускатися від імені адміністратора.** Лише операція, якій це потрібно, запитує
  права.
- **Спеціальна підтримка окремої програми.**
- **Мережевий доступ без вашого запиту** або телеметрія.
- **Веббраузер** усередині Arke.
- **Налаштування для кожної переваги** або **щось, що уповільнює Arke**.
- **Pull request** — не раніше версії 1.0.

## Відгуки

**Параметри › Про програму й оновлення › Повідомити про проблему** заповнює issue вашими версіями,
основними параметрами й останніми рядками журналу, вилучаючи імена облікового запису, комп’ютера,
сервера й файлів. У Windows звіт також описує, як установлено Arke (імена папок приховано), обсяг
використаної пам’яті, антивіруси зі списку «Безпека Windows» і чи вони ввімкнені, фільтри файлової
системи антивірусів, а також тип, файлову систему, підтримку Dev Drive, блокування BitLocker і вільне
місце кожного диска (мітки приховано). Ви бачите точний текст, перш ніж його буде надіслано. Якщо Arke
не запускається, журнал розташований у `%LOCALAPPDATA%\Arke\arke.log` (у Linux —
`~/.local/state/arke/arke.log`). Ідеї та виправлення формулювань також вітаються як
[issues](https://github.com/Koimsurai/Arke/issues).

## Збирання з вихідного коду

Потрібні Windows 10 або 11, інструменти збирання MSVC і rustup.

```bash
cargo arke                     # запуск
cargo nextest run --workspace  # тести
```

[CONTRIBUTING.md](CONTRIBUTING.md) містить домовленості й процес випуску,
[docs/architecture.md](docs/architecture.md) — структуру коду.

## Політика підпису коду

Безкоштовний підпис коду надає [SignPath.io](https://about.signpath.io/), сертифікат —
[SignPath Foundation](https://signpath.org/). Автори, рецензенти й затверджувачі:
[Koimsurai](https://github.com/Koimsurai). Підписуються лише exe-файли, зібрані робочим процесом
випуску цього репозиторію в GitHub Actions з позначеного коміту, і кожен випуск затверджується
вручну перед підписом.

## Конфіденційність

Arke не збирає й не надсилає жодних даних про вас чи ваші файли. Він виходить у мережу лише для
перевірки нової версії на GitHub (можна вимкнути), завантаження версії та доступу до мережевих
розташувань, які ви відкриваєте самостійно ([докладніше](docs/system-changes.md#network-access)).

## Подяки

Arke побудовано на [GPUI](https://github.com/zed-industries/zed/tree/main/crates/gpui), UI-фреймворку
редактора Zed. Синтаксис пошуку наслідує [Everything](https://www.voidtools.com/), зовнішній вигляд
багато чим завдячує програмі [Files](https://files.community/), а бічна панель вкладок — це данина
поваги браузеру Arc. Дякуємо спільноті [LINUX DO](https://linux.do).

Arke обрали програмою у [Windows Weekly 1013](https://twit.tv/shows/windows-weekly/episodes/1013),
про нього писали
[Thurrott](https://www.thurrott.com/windows/windows-11/344630/tip-get-this-free-rust-based-file-explorer-replacement),
[Neowin](https://www.neowin.net/news/all-new-windows-11-file-explorer-shows-insane-speed-feats-vs-official-microsoft-app/),
[Wccftech](https://wccftech.com/this-free-rust-based-windows-11-file-explorer-alternative-sends-20000-files-to-the-recycle-bin-in-just-0-2-seconds-over-200x-faster-than-microsofts-own/),
[Mado no Mori](https://forest.watch.impress.co.jp/docs/review/2163895.html) (японською),
[WinFuture](https://winfuture.de/news,163197.html) (німецькою),
[IT-Connect](https://www.it-connect.fr/arke-alternative-explorateur-fichiers-windows/) (французькою) і
[технічний тижневик Жуаня Іфена №420](https://www.ruanyifeng.com/blog/2026/11/weekly-issue-420.html)
(китайською). Його внесено до [awesome-rust](https://github.com/rust-unofficial/awesome-rust),
[awesome-gpui](https://github.com/zed-industries/awesome-gpui) та
[AlternativeTo](https://alternativeto.net/software/arke/about/).

## Назва

Arke (вимовляється «АР-кі») — сестра-близнючка Іриди, грецької богині веселки й вісниці богів.
Спочатку я хотів назвати програму Iris: швидка, гарна й завжди переносить речі з одного місця в
інше. Але Іриду вже всі знають. Arke теж мала мерехтливі крила, доки не стала на бік титанів і Зевс
не забрав їх. Кажуть, вона — друга, тьмяніша веселка поряд із веселкою сестри, тож пошукайте її
наступного разу, коли побачите подвійну веселку. Назва також є даниною браузеру Arc.

## Історія зірок

<a href="https://www.star-history.com/#Koimsurai/Arke&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Koimsurai/Arke&type=Date&theme=dark">
    <img src="https://api.star-history.com/svg?repos=Koimsurai/Arke&type=Date" alt="Зірки Arke на GitHub з часом">
  </picture>
</a>

## Ліцензія

[AGPL-3.0](LICENSE). Повідомлення про сторонні компоненти — у
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), тексти ліцензій залежностей — у
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

Copyright © 2026 Koimsurai ([NOTICE](NOTICE))
