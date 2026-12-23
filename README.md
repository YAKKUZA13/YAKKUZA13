# Anton Aryanov

[**Voxkera**](https://github.com/YAKKUZA13/Voxkera) · [**Agentic Debugger**](https://github.com/YAKKUZA13/agentic-debugger) · [**Linux в браузере**](https://yakkuza13.github.io/unker_emacs/) · [**Игрушки ↓**](#игрушки)

## R&D Software Engineer · Graphics & Systems
Специализируюсь на разработке высокопроизводительных браузерных приложений, компьютерной графике и проектировании программных систем. Занимаюсь экспериментальными исследованиями производительности, параллельных вычислений и разработкой инженерного инструментария. Отдельное направление исследований — агентная разработка ПО и формализация инженерных процессов.

В свободное время занимаюсь примерно тем же самым, но без какого-либо здравого смысла в плане экономической целесообразности разработки

- Господь дал мне 16.67мс и я намерен использовать их все
- Все мои проекты open source за исключением тех за которые мне стыдно и тех за которые мне платят
- С недоверием отношусь к результатам чужих бенчей, к результатам своих ещё с большим
- Пишу на TypeScript, местами из принципа
- Очень люблю компьютерную графику, поэтому большую часть времени занимаюсь аллокациями памяти
- Считаю преждевременную оптимизацию корнем всех зол, активно практикую
- Периодически читаю документацию чтобы понять что я реализовал

Иногда пишу про всё это в <a href="https://t.me/hyiniakakaya"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/telegram/6BE4BD"><img src="https://cdn.simpleicons.org/telegram/0A7C6A" alt="Telegram" width="17" height="17"></picture>Telegram</a>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/typescript/63E7C3"><img src="https://cdn.simpleicons.org/typescript/127A72" alt="TypeScript" width="34" height="34" title="TypeScript"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/vuedotjs/A5D479"><img src="https://cdn.simpleicons.org/vuedotjs/558332" alt="Vue.js" width="34" height="34" title="Vue.js"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/threedotjs/F1E3C5"><img src="https://cdn.simpleicons.org/threedotjs/716142" alt="Three.js" width="34" height="34" title="Three.js"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/rust/D88762"><img src="https://cdn.simpleicons.org/rust/9F4E36" alt="Rust" width="34" height="34" title="Rust"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/webassembly/62D7B3"><img src="https://cdn.simpleicons.org/webassembly/157D72" alt="WebAssembly" width="34" height="34" title="WebAssembly"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/linux/F2C566"><img src="https://cdn.simpleicons.org/linux/996714" alt="Linux" width="34" height="34" title="Linux"></picture>
</p>

---

## Вклад в open source

[**Uber H3 · h3-js #227**](https://github.com/uber/h3-js/pull/227) · *PR принят*

Оказалось, что если один раз попросить у H3 слишком много соседних ячеек, можно сломать и все последующие запросы. Исправил выделение памяти в WebAssembly для `gridDisk` и `gridDiskDistances` и добавил тесты, которые проверяют, что после ошибки обычные запросы продолжают работать

[**TresJS · tres #1488**](https://github.com/Tresjs/tres/pull/1488) · *PR открыт*

Нашел два способа сломать рендеринг. В одном случае сцена навсегда замирала при переключении с `on-demand` на `always`, в другом кастомный рендер продолжал рисовать сцену каждый кадр, когда его об этом уже никто не просил. [Завел issue](https://github.com/Tresjs/tres/issues/1487), предложил исправление и добавил тесты

---

В процессе разработки какого-нибудь очередного проекта периодически появляется необходимость в инструментарии, которого мне не хватает

В таком случае я обычно начинаю разрабатывать этот инструментарий, в процессе чего появляется необходимость в другом инструментарии

Собственно, примерно так и образовалась большая часть репозиториев на этой странице

### Компьютерная графика и всякое около

[**Voxkera**](https://github.com/YAKKUZA13/Voxkera) — движок для разработки воксельных игр в браузере

Изначально хотел сделать тулзу для генерации игровых ассетов через JSON-рецепты. Сейчас занимаюсь собственным WebGPU-рендерером, организацией вычислений, управлением памятью и прочими вещами, необходимыми для генерации игровых ассетов через JSON-рецепты

`TypeScript` `WebGPU` `WGSL` `Rust` `WASM`

---

**Knotweld** — библиотека для сопряжения B-сплайновых поверхностей с заданной гладкостью · *Репозиторий пока закрыт*

Изучаю, как состыковать две поверхности, чтобы как можно меньше изменить их форму. На глаз всё гладко, но у второй производной на этот счет свое мнение

`Rust` `nalgebra` `WebAssembly` `wasm-bindgen`

---

**SurfacePath** — локальная студия для разбора визуальных инспекций · *Репозиторий пока закрыт*

Теперь над поверхностью из Knotweld можно запустить виртуальный дрон и покадрово посмотреть, какие участки попали в поле зрения камеры, а мимо каких он просто красиво пролетел. На своих снимках можно вручную отмечать интересные места

`JavaScript` `Node.js` `Fastify` `Three.js` `WebGL2` `WebRTC`

---

**Plan2BIM** — работа с планировками и трехмерными моделями зданий в браузере

Также довольно удобный полигон для изучения жизненного цикла объектов в Three.js и выяснения обстоятельств исчезновения оперативной памяти

`TypeScript` `Three.js`

---

### Инструментарий и прочие средства производства

[**Agentic Debugger**](https://github.com/YAKKUZA13/agentic-debugger)  MCP для автономной отладки браузерных приложений

Дал нейронкам возможность самостоятельно искать проблемы с производительностью.

`MCP` `Chrome DevTools` `Performance`

---

**Agentic Engineering (AE)** — плагины для Codex и OpenCode, которые помогают формулировать задачи и проверять результат · *Репозиторий пока закрыт*

До начала разработки договариваемся с нейронкой, что именно должно работать и как мы это проверим. После разработки можно посмотреть, сколько времени и токенов ушло на то, чтобы со второй попытки сделать то, о чем мы договорились с первой

`JavaScript` `Node.js` `SQLite` `Codex` `OpenCode`

---

**Agentic 3D Reconstruction** — восстановление 3D-моделей по одному или нескольким изображениям · *Репозиторий пока закрыт*

Удобнее всего проверять сходство модели с исходной картинкой, пока не начал ее вращать. В одном из экспериментов рыцарь после реконструкции с нескольких ракурсов заметно похудел в профиль. В итоге геометрию оставил от предыдущей версии, а с новой перенес текстуры

Результат можно открыть в Blender или забрать в GLB

`Python` `PyTorch` `CUDA` `OpenCV` `Blender`

---

**WireTape** — инструментарий для проксирования, записи и воспроизведения WebSocket-трафика

Чтобы можно было воспроизвести невоспроизводимое

`WebSocket` `Binary Protocols` `Replay`

---

[**Tres DevTools**](https://github.com/YAKKUZA13/tres-devtools) — редактор 3D-сцен для TresJS

Можно подвигать объект мышкой прямо в работающем приложении и скопировать результат в код. В принципе в IDE его тоже можно подвигать мышкой, если по очереди выделять три циферки

`Vue` `Three.js` `TresJS` `Vite`

---

### По поводу того, что в браузере можно запустить вообще всё

[**unker_emacs**](https://github.com/YAKKUZA13/unker_emacs) — Doom Emacs в браузере

Чтобы открыть текстовый файл на айпаде, сначала загружаем в Safari виртуальную машину с Alpine Linux, в ней запускаем Emacs и уже в нем открываем текстовый файл

[Открыть текстовый файл](https://yakkuza13.github.io/unker_emacs/)

---

## Игрушки

Очень люблю игры, в которых после рабочего дня можно еще часов восемь позаниматься оптимизацией производственных процессов, математикой и проектированием распределенных систем

Помогает отвлечься от работы

<p>
  <a href="https://t.me/hyiniakakaya/5"><img width="49%" src="https://github.com/YAKKUZA13/Voxkera/blob/main/docs/media/showcase/pathofbydlo-crypt-of-ashes.png?raw=true" alt="PathOfBydlo — посмотреть видео игры"></a>
  <a href="https://yakkuza13.github.io/Tower/"><img width="49%" src="https://github.com/YAKKUZA13/Tower/blob/main/docs/media/rts-24/armies.png?raw=true" alt="Tower — запустить стратегию в браузере"></a>
</p>

[**PathOfBydlo**](https://github.com/YAKKUZA13/PathOfBydlo) 

Разрабатывается на собственном движке Voxkera

Также в связи с разработкой игры периодически появляется необходимость дорабатывать движок, в связи с чем разработка игры временно приостанавливается

[Посмотреть, чо получилось](https://t.me/hyiniakakaya/5)

---

[**Tower**](https://github.com/YAKKUZA13/Tower) - воксельная стратегия в реальном времени

У противника есть рабочие, шахты и очередь в казармах. Можно долго выяснять, чья армия сильнее, а можно сходить посмотреть, откуда у него вообще берутся деньги на армию

[Сходить посмотреть](https://yakkuza13.github.io/Tower/)

---

[**Room Factory AR**](https://github.com/YAKKUZA13/room-factory-ar) - экономическая стратегия в дополненной реальности

Хотелось посмотреть, как будет выглядеть маленький заводик на письменном столе. По итогу появилась биржа, коллективные исследования, территориальные конфликты, распределенное производство и необходимость совместного строительства космического лифта

[Построить заводик](https://yakkuza13.github.io/room-factory-ar/) · [Чо там происходит](https://t.me/hyiniakakaya/7)

---

<p align="center">
  <a href="https://github.com/YAKKUZA13?tab=repositories"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2FYAKKUZA13&amp;query=%24.public_repos&amp;label=Repositories&amp;style=flat&amp;labelColor=202840&amp;color=AFD477" alt="Публичные репозитории"></a>
  <a href="https://github.com/YAKKUZA13?tab=repositories&amp;q=&amp;type=&amp;language=&amp;sort=stargazers"><img src="https://img.shields.io/github/stars/YAKKUZA13?affiliations=OWNER&amp;style=flat&amp;logo=github&amp;label=Stars&amp;labelColor=202840&amp;color=F3C866" alt="Звёзды"></a>
  <a href="https://github.com/YAKKUZA13?tab=followers"><img src="https://img.shields.io/github/followers/YAKKUZA13?style=flat&amp;logo=github&amp;label=Followers&amp;labelColor=202840&amp;color=62E3BF" alt="Подписчики"></a>
  <img src="https://komarev.com/ghpvc/?username=YAKKUZA13&amp;label=Views&amp;color=AE5C43&amp;style=flat" alt="Просмотры профиля">
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=YAKKUZA13&amp;locale=ru&amp;disable_animations=true&amp;background=202840&amp;border=C99A50&amp;ring=EBC166&amp;fire=69F3CC&amp;currStreakNum=7EF2D1&amp;sideNums=F4DB9C&amp;currStreakLabel=ACD983&amp;sideLabels=F2E6C9&amp;dates=B0C0BA&amp;stroke=766950" alt="Вклад в проекты GitHub, текущая и самая длинная серии активных дней">
</p>
