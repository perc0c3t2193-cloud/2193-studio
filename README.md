<div align="center">
  <img src="media/studio-banner.svg" alt="2193 Studio — Optimizer Series. Rust Preview; CS2, Dota 2, PUBG и GTA 5 Foundation." width="100%">
  <p><strong>Играй. Измеряй. Настраивай осознанно.</strong></p>
  <p><a href="https://studio-2193.nuttyzinnia128.chatgpt.site"><strong>Официальная витрина 2193 Studio</strong></a> &nbsp;·&nbsp; <a href="https://github.com/perc0c3t2193-cloud/2193-studio/issues">Обратная связь · GitHub Issues</a></p>
  <p><sub>Independent Windows game-performance projects · Public showcase</sub></p>
  <p><a href="#english-summary">English</a> &nbsp;·&nbsp; <a href="#что-доступно-сейчас">Сейчас</a> &nbsp;·&nbsp; <a href="#что-планируется">Дорожная карта</a> &nbsp;·&nbsp; <a href="#инженерный-подход">Принципы</a></p>
  <p><sub>Статус обновлён 26 декабря 2026 · Status updated December 26, 2026</sub></p>
</div>

---

## English summary

**Play. Measure. Tune with confidence.**

2193 Studio develops independent Windows tools for game diagnostics and reversible settings. Rust Optimizer is the only project with a development preview (0.5.0); a public EXE is not available. The screenshot below shows a development interface, not a benchmark. No FPS improvement has been established by a reproducible in-game A/B test yet.

CS2, Dota 2, PUBG and GTA 5 are Foundation projects: concepts, documentation and plans, not released applications. This repository is a public showcase; the working repositories and source code remain private.

[Studio website](https://studio-2193.nuttyzinnia128.chatgpt.site) · [Feedback via GitHub Issues](https://github.com/perc0c3t2193-cloud/2193-studio/issues)

---

## Портфолио

**2193 Studio** разрабатывает независимые Windows-инструменты для диагностики и обратимых игровых настроек. Общая методика измерений, собственная визуальная идентичность каждого проекта.

## Что доступно сейчас

> **Rust — единственный демонстрируемый проект.** Сейчас доступна публичная витрина и демонстрация интерфейса. EXE для скачивания не опубликован.

<div align="center">
  <a href="#rust"><img src="media/01-rust.svg" alt="01 · Rust Optimizer · 0.5.0 Preview" width="70%"></a>
</div>

## Rust

**01 / 0.5.0 Preview · активная разработка**  
<sub>Статус на 26 декабря 2026 г.</sub>

Локальный desktop-инструмент с системной телеметрией, каталогом игровых CFG-параметров и диагностикой кадров. Поддерживаемые изменения проектируются с подтверждением, журналом, проверкой результата и откатом.

<div align="center">
  <img src="media/rust-demo.png" alt="Rust Optimizer — демонстрационный интерфейс из версии в разработке" width="100%">
</div>

> **Демонстрационный интерфейс из версии в разработке — не результат измерения.** Браузерный DEMO. 240 на слайдере — выбранный лимит, не измеренный FPS. Сравнение в реальной игре ещё не подтверждено.

**Статус:** Windows x64 сборка и открытие приложения подтверждены; контролируемое игровое сравнение A/B остаётся этапом разработки. Публичный EXE не опубликован.

## Что планируется

**Дорожная карта · Foundation · 4 проекта**  
Нет доступных приложений, сборок или подтверждённых результатов производительности. Сроки релизов пока не объявлены.

<div align="center">
  <a href="#cs2"><img src="media/02-cs2.svg" alt="02 · CS2 Optimizer · Foundation" width="47%"></a>
  <a href="#dota-2"><img src="media/03-dota2.svg" alt="03 · Dota 2 Optimizer · Foundation" width="47%"></a>
  <br><br>
  <a href="#pubg"><img src="media/04-pubg.svg" alt="04 · PUBG Optimizer · Foundation" width="47%"></a>
  <a href="#gta-5"><img src="media/05-gta5.svg" alt="05 · GTA 5 Optimizer · Foundation" width="47%"></a>
</div>

## CS2

**02 / Foundation · статус на 26 декабря 2026 г.**  
Планируется диагностика frame time, задержек и стабильности тяжёлых сцен Source 2, с проверяемыми настройками и повторяемыми измерениями.

## Dota 2

**03 / Foundation · статус на 26 декабря 2026 г.**  
Планируется диагностика стабильности кадров в насыщенных сражениях и сопоставимые эксперименты в реплеях или разрешённых локальных сценах.

## PUBG

**04 / Foundation · статус на 26 декабря 2026 г.**  
Планируется исследование просадок кадров, загрузки окружения, VRAM и frame pacing, отдельно от сетевой задержки.

## GTA 5

**05 / Foundation · статус на 26 декабря 2026 г.**  
Планируется диагностика графики и времени кадра в воспроизводимых офлайн-сценах с учётом различий Legacy и Enhanced.

> Foundation — документация, концепция и план. Это не готовые продукты.

## Инженерный подход

- **Observe.** Измерять реальную производительность и различать данные, демонстрацию и гипотезу.
- **Control.** Использовать поддерживаемые, обратимые изменения с явным подтверждением.
- **Measure.** Сравнивать одинаковые сцены и сохранять только доказанный вывод, включая нулевой или отрицательный результат.
- **Local first.** Сохранять пользовательские данные локально; не вмешиваться в память игр и античит.

## Обратная связь

[GitHub Issues — вопросы, предложения и замечания к витрине](https://github.com/perc0c3t2193-cloud/2193-studio/issues). Не публикуйте личные данные, ключи доступа или приватные игровые конфигурации.

## Правовой статус

Публичная витрина содержит описания и визуальные материалы; рабочие репозитории и исходный код закрыты. Отдельная лицензия на материалы витрины пока не заявлена. Решение об открытии исходного кода не объявлено. 2193 Studio не является официальным продуктом разработчиков игр или игровых платформ.

---

<div align="center">
  <strong>2193 STUDIO · PUBLIC SHOWCASE</strong><br>
  <sub>Independent projects · Public showcase · No public binaries</sub>
</div>
