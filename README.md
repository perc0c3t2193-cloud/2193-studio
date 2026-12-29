<div align="center">
  <a href="media/studio-banner.png"><img src="media/studio-banner.png" alt="2193 Studio — Optimizer Series. Rust Preview; CS2, Dota 2, PUBG и GTA 5 Foundation." width="100%"></a>
  <p><sub><a href="media/studio-banner-motion.svg">Motion preview · Анимированный баннер</a> &nbsp;·&nbsp; <a href="media/studio-banner.png">Static PNG</a></sub></p>
  <p><strong>Играй. Измеряй. Настраивай осознанно.</strong></p>
  <p><a href="https://2193.ru"><strong>Официальная витрина 2193 Studio</strong></a> &nbsp;·&nbsp; <a href="https://2193.ru/trust/"><strong>Безопасность и проверки · Trust Pack</strong></a> &nbsp;·&nbsp; <a href="https://github.com/perc0c3t2193-cloud/2193-studio/issues">Обратная связь · GitHub Issues</a></p>
  <p><sub>Independent Windows game-performance projects · Public showcase</sub></p>
  <p><a href="#english-summary">English</a> &nbsp;·&nbsp; <a href="#что-доступно-сейчас">Сейчас</a> &nbsp;·&nbsp; <a href="#что-планируется">Дорожная карта</a> &nbsp;·&nbsp; <a href="#инженерный-подход">Принципы</a></p>
  <p><sub>Навигация обновлена 28 декабря 2026 · Portfolio links updated December 28, 2026</sub></p>
</div>

---

## English summary

**Play. Measure. Tune with confidence.**

2193 Studio develops independent Windows tools for game diagnostics and reversible settings. Rust Optimizer (0.5.0 Preview) has implemented supported reversible CFG changes, a journal, readback and rollback. Its internal Windows x64 build and desktop interface passed CI. The screenshot below is a browser DEMO of the development source, not a benchmark. No FPS improvement has been established by a reproducible in-game A/B test yet. No public EXE is available.

CS2, Dota 2, PUBG and GTA 5 remain Foundation projects, now with working internal desktop interfaces, read-only Steam discovery and imported frame-time analysis. Each passed Windows x64 CI and actual WebView2 smoke tests (on hosted test environments without the installed games). Real in-game optimization and owner-PC acceptance remain pending; no public binaries or releases are available. This repository is a public showcase; the working repositories and source code remain private.

[Official website](https://2193.ru) · [Trust Pack](https://2193.ru/trust/) · [General feedback](https://github.com/perc0c3t2193-cloud/2193-studio/issues)

[Support](https://2193.ru/#contact) — General enquiries only. Do not send passwords, CFG files, logs, keys, payment details, personal data or vulnerability details. Separate secure channels for personal data and vulnerabilities are not yet open.

[Поддержка](https://2193.ru/#contact) — Только общие вопросы. Не отправляйте пароли, CFG, логи, ключи, платёжные данные, персональные сведения или подробности уязвимостей. Отдельные защищённые каналы для ПД и уязвимостей ещё не открыты.

**Public GitHub showcases:** [CS2](https://github.com/perc0c3t2193-cloud/cs2-optimizer-2193-showcase) · [Dota 2](https://github.com/perc0c3t2193-cloud/dota2-optimizer-2193-showcase) · [PUBG](https://github.com/perc0c3t2193-cloud/pubg-optimizer-2193-showcase) · [GTA 5](https://github.com/perc0c3t2193-cloud/gta5-optimizer-2193-showcase). Rust Preview is described here and on the [official product page](https://2193.ru/products/rust/); there is no public source repository.

Do not submit private data, captures, access keys or vulnerability details in public Issues. A separate verified private security reporting channel has not yet been established.

---

## Портфолио

**2193 Studio** разрабатывает независимые Windows-инструменты для диагностики и обратимых игровых настроек. Общая методика измерений, собственная визуальная идентичность каждого проекта.

**Публичные GitHub-витрины:** [CS2](https://github.com/perc0c3t2193-cloud/cs2-optimizer-2193-showcase) · [Dota 2](https://github.com/perc0c3t2193-cloud/dota2-optimizer-2193-showcase) · [PUBG](https://github.com/perc0c3t2193-cloud/pubg-optimizer-2193-showcase) · [GTA 5](https://github.com/perc0c3t2193-cloud/gta5-optimizer-2193-showcase) · [Rust Preview на сайте](https://2193.ru/products/rust/). Рабочие репозитории и программы не публикуются.

## Прозрачность и безопасность

[Trust Pack на официальном сайте](https://2193.ru/trust/) · [SAFETY](docs/SAFETY.md) · [FAQ](docs/FAQ.md) · [QA-STATUS](docs/QA-STATUS.md) · [Сторонние компоненты](docs/THIRD_PARTY_NOTICES.md). Материалы описывают пределы текущей Preview, а не утверждение о готовности коммерческого релиза.

## Что доступно сейчас

> **Rust — проект в стадии Preview.** Публично доступны витрина и демонстрация интерфейса. Рабочие сборки всех пяти проектов остаются внутренними; скачивание и продажа пока недоступны.

<div align="center">
  <a href="#rust"><img src="media/01-rust.svg" alt="01 · Rust Optimizer · 0.5.0 Preview" width="70%"></a>
</div>

## Rust

**01 / 0.5.0 Preview · активная разработка**  
<sub>Статус на 26 декабря 2026 г.</sub>

Локальный desktop-инструмент с системной телеметрией, каталогом игровых CFG-параметров и диагностикой кадров. Поддерживаемые изменения CFG уже реализованы с нативным подтверждением, журналом, проверкой записанного значения и выборочным откатом. Benchmark PRO поддерживает последовательную проверку параметров; доказанный прирост FPS пока не установлен.

<div align="center">
  <a href="media/rust-demo.png"><img src="media/rust-demo.png" alt="Rust Optimizer 0.5.0 — браузерный DEMO диагностики PRO с терракотовой темой" width="100%"></a>
</div>

> **Демонстрационный интерфейс из версии в разработке — не результат измерения.** Браузерный DEMO актуальных исходников 0.5.0. Нажмите на изображение, чтобы открыть его целиком. Данные реальной игры отсутствуют; цели FPS не являются измерениями.

[Компактный кадр интерфейса (980×800)](media/rust-demo-compact.png) · [Полный кадр (1440×900)](media/rust-demo.png).

**Статус:** ранее подтверждённый внутренний Windows x64 CI и WebView2 smoke: 317 frontend-тестов и 291 Windows Rust-тест (20 ignored). Это историческая проверка, не приёмка актуальной сборки. [Текущие ограничения и статус проверок](docs/QA-STATUS.md). Реальная игровая приёмка актуальной сборки и воспроизводимый A/B остаются впереди. Публичной сборки для скачивания нет.

## Что планируется

**Дорожная карта · Desktop Foundation · 4 проекта**  
В каждом проекте уже реализованы внутренний интерфейс, обнаружение Steam-установок без записи и анализ импортированных интервалов кадров. Все четыре Windows x64 EXE собраны и проверены в GitHub Actions: по 13 тестов discovery и 4 нативных теста на проект, фактическое открытие окон WebView2 и штатное закрытие. Это приёмка внутреннего фундамента, а не реальные замеры в играх. Общедоступных сборок нет; сроки релизов не объявлены.

<div align="center">
  <a href="#cs2"><img src="media/02-cs2.svg" alt="02 · CS2 Optimizer · Foundation" width="47%"></a>
  <a href="#dota-2"><img src="media/03-dota2.svg" alt="03 · Dota 2 Optimizer · Foundation" width="47%"></a>
  <br><br>
  <a href="#pubg"><img src="media/04-pubg.svg" alt="04 · PUBG Optimizer · Foundation" width="47%"></a>
  <a href="#gta-5"><img src="media/05-gta5.svg" alt="05 · GTA 5 Optimizer · Foundation" width="47%"></a>
</div>

## CS2

[GitHub-витрина](https://github.com/perc0c3t2193-cloud/cs2-optimizer-2193-showcase) · [Страница на официальном сайте](https://2193.ru/products/cs2/)

**02 / Desktop Foundation · статус на 26 декабря 2026 г.**  
**Внутренняя Windows x64 CI и WebView2: PASS.** Далее — диагностика frame time, задержек и стабильности тяжёлых сцен Source 2, с проверяемыми настройками и повторяемыми измерениями.

## Dota 2

[GitHub-витрина](https://github.com/perc0c3t2193-cloud/dota2-optimizer-2193-showcase) · [Страница на официальном сайте](https://2193.ru/products/dota2/)

**03 / Desktop Foundation · статус на 26 декабря 2026 г.**  
**Внутренняя Windows x64 CI и WebView2: PASS.** Далее — диагностика стабильности кадров в насыщенных сражениях и сопоставимые эксперименты в реплеях или разрешённых локальных сценах.

## PUBG

[GitHub-витрина](https://github.com/perc0c3t2193-cloud/pubg-optimizer-2193-showcase) · [Страница на официальном сайте](https://2193.ru/products/pubg/)

**04 / Desktop Foundation · статус на 26 декабря 2026 г.**  
**Внутренняя Windows x64 CI и WebView2: PASS.** Далее — исследование просадок кадров, загрузки окружения, VRAM и frame pacing, отдельно от сетевой задержки.

## GTA 5

[GitHub-витрина](https://github.com/perc0c3t2193-cloud/gta5-optimizer-2193-showcase) · [Страница на официальном сайте](https://2193.ru/products/gta5/)

**05 / Desktop Foundation · статус на 26 декабря 2026 г.**  
**Внутренняя Windows x64 CI и WebView2: PASS.** Далее — диагностика графики и времени кадра в воспроизводимых офлайн-сценах с учётом различий Legacy и Enhanced.

> Desktop Foundation — внутренний работающий фундамент приложения, но не готовый коммерческий продукт. Реальные игры на тестовых CI-хостах не установлены; игровая приёмка, безопасные индивидуальные изменения настроек и контролируемые замеры ещё впереди.

## Инженерный подход

- **Observe.** Измерять реальную производительность и различать данные, демонстрацию и гипотезу.
- **Control.** Использовать поддерживаемые, обратимые изменения с явным подтверждением.
- **Measure.** Сравнивать одинаковые сцены и сохранять только доказанный вывод, включая нулевой или отрицательный результат.
- **Local first.** Сохранять пользовательские данные локально; не вмешиваться в память игр и античит.

## Обратная связь

[GitHub Issues — общие вопросы, предложения и замечания к витрине](https://github.com/perc0c3t2193-cloud/2193-studio/issues). Не отправляйте личные данные, ключи доступа, идентификаторы, приватные игровые конфигурации, необработанные логи или сведения об уязвимостях. Отдельный безопасный канал необходимо определить до выпуска; открытые Issues для этого не предназначены.

## Правовой статус

Публичная витрина содержит описания и визуальные материалы; рабочие репозитории и исходный код закрыты. Отдельная лицензия на материалы витрины пока не заявлена. Решение об открытии исходного кода не объявлено. 2193 Studio не является официальным продуктом разработчиков игр или игровых платформ.

---

<div align="center">
  <strong>2193 STUDIO · PUBLIC SHOWCASE</strong><br>
  <sub>Independent projects · Public showcase · No public binaries</sub>
</div>
