# Medium Extra Sense — научные аналоги экстрасенсорных способностей
16.12.2026 · RSD · первый каталог

Цель: собрать способности, традиционно приписываемые медиумам, экстрасенсам и ясновидящим, и определить, какие наблюдаемые функции уже реализуемы наукой. Оригинальные паранормальные утверждения не считаются установленными фактами. Функциональный аналог не равен буквальному воспроизведению способности.

Методология: [Reverse Science Discovery](https://github.com/denis-linux/methodology/blob/main/reverse-science-discovery.md), развивается в отдельном репозитории. Способность → наблюдаемый результат → дисциплина → готовый механизм → проверка и ограничения.

## Начни здесь — инструкция для человека без специальных знаний

Представь обычный чат с ИИ, который умеет не только отвечать текстом, но и запускать научные программы на твоём компьютере. Ты задаёшь вопрос обычным языком, ИИ выясняет, какие данные имеются, выбирает инструмент, выполняет расчёт и объясняет результат. Научные знания заранее не требуются. Это описание целевой системы, а не утверждение, что она уже установлена.

### Что сделать прямо сейчас
1. Открой этот файл на GitHub. Если ты читаешь его через ИИ, попроси ИИ прочитать весь файл, включая английскую инструкцию в конце.
2. Если ИИ не имеет доступа к GitHub, скопируй текст файла в чат или прикрепи скачанный Markdown-файл.
3. Отправь ему запрос: «Прочитай Medium Extra Sense, актуальную методологию RSD и текущий статус. Продолжи ближайший незавершённый шаг. Объясняй простым языком, что мне делать, давай готовые команды и проверяй результат».
4. Сообщи, какая операционная система у тебя установлена. Для Linux попроси ИИ дать безопасные команды диагностики. Если ИИ не может запускать команды сам, выполняй их в терминале и присылай вывод. Не сообщай пароли, токены и приватные архивы сторонним сервисам.
5. Не скачивай все программы подряд: сначала проверь наличие Python, Git и свободного места, затем запускай один небольшой демонстрационный модуль.
6. Когда первый модуль заработает, попроси ИИ сохранить команды, результат и ошибки в проекте и перейти к следующему модулю.

### Первый шаг на Linux (без установки)
Открой терминал (в Ubuntu обычно Ctrl+Alt+T), вставь команды ниже и нажми Enter. Они только читают сведения о компьютере.
```bash
uname -sm
cat /etc/os-release
free -h
df -h "$HOME"
python3 --version
git --version
```
Ожидаемый результат: версия Linux, объём памяти, свободное место и версии программ. Если Python или Git отсутствует, это не означает поломку компьютера: пришли сообщение об ошибке ИИ и попроси подобрать установку для твоей ОС. Перед публикацией вывода убери личные имена и пути. На Windows и macOS попроси соответствующие команды; не выполняй Linux-команды вслепую.

### Как будет выглядеть готовая система
| Вопрос человека | Что предоставить | Что должен сделать ИИ | Что получишь |
|---|---|---|---|
| Что произойдёт дальше с температурой в комнате? | Таблица дат и температур | Запустить прогноз временного ряда | График, прогноз, интервал неопределённости |
| Что происходило в моём проекте в прошлом месяце? | Разрешённый архив заметок и Git-логов | Найти и упорядочить записи | Хронологию со ссылками |
| Что было бы, если изменить условие эксперимента? | Модель, параметры и наблюдения | Рассчитать альтернативный сценарий | Условный результат, а не факт о параллельной реальности |
| По какой формуле меняется эта величина? | Таблица измерений x и y | Запустить поиск формулы | Кандидат формулы и ошибка на новых данных |
| Как ответил бы исторический автор? | Законно доступные тексты автора | Найти фрагменты и составить обозначенную имитацию | Цитаты и отдельно гипотетический ответ |
| Что находится за стеной? | Подходящий измерительный прибор и разрешение | Обработать доступные физические сигналы | Оценку только при наличии измерений; обычный компьютер сам этого не видит |

Все примеры описывают предполагаемое поведение. Ни один модуль пока не интегрирован в готовое приложение. Не воспринимать прогноз как гарантию, а имитацию личности как сообщение от умершего.

### Что означает техническое слово
LLM — разговорный ИИ; координатор — программа, выбирающая нужный инструмент; модель — упрощённое описание системы; датасет — набор данных; baseline — простой способ для сравнения; MCP — способ подключать инструменты к ИИ; MVP — минимальная работающая версия; терминал — окно для запуска команд. Пользователь не обязан понимать устройство этих компонентов, но должен знать, что именно делает каждая команда и какой результат ожидается.

### Что готово сегодня, а что нет
Готовы: каталог из 22 способностей, первоначальные научные аналоги, ссылки на программы, техническая цель и план.
Не готово: рабочее приложение, проверенный установщик, интеграция, испытания на целевом ПК.
Ближайшая инженерная задача: проверить окружение и выбрать один простой программный модуль прогноза на демонстрационных данных. Затем написать и проверить отдельный тест, не выдавая демонстрационные данные за реальные наблюдения.

## Простой список
| Приписываемая способность | Наука | Что уже можно делать | Ограничение |
|---|---|---|---|
| Видеть будущее | Математика | Прогнозировать вероятные события | Не достоверное знание будущего |
| Видеть прошлое | Математика, история | Восстанавливать события по сохранившимся следам | Не наблюдение прошлого напрямую |
| Общаться с умершими и призраками | Информатика, лингвистика, история | Создавать явно обозначенную цифровую имитацию речи умершего по архивам | Не связь с духом или сознанием; требуется уважение к согласию и приватности |
| Слышать голоса прошлого | Физика, информатика | Восстанавливать сохранившиеся аудиозаписи | Без сохранённого сигнала не работает |
| Читать мысли | Нейробиология, математика | Декодировать отдельные смыслы по измерениям мозга | Не произвольное чтение мыслей; сотрудничество участника |
| Телепатия | Нейроинженерия | Передавать кодированные сообщения через интерфейсы мозг-компьютер-мозг | Требуется техника и обычный канал связи |
| Видеть ауру | Физика | Визуализировать тепло и измеримые поля | Не духовная аура |
| Видеть сквозь стены | Физика | Радиолокационно обнаруживать некоторые объекты или движение | Зависит от материала, оборудования и законного доступа |
| Видеть за углом | Физика, математика | Реконструировать скрытые объекты по отражённому свету | Нужен измеримый сигнал |
| Находить потерянные вещи | Математика, информатика | Вероятностный поиск, локализация по датчикам | Нужны данные |
| Чувствовать чужие эмоции | Психология, нейробиология | Оценивать эмоциональное состояние по сигналам и самоотчётам | Не точный доступ к переживаниям |
| Предчувствовать опасность | Математика, психология | Оценивать риск и распознавать закономерности | Возможны ложные тревоги |
| Узнавать человека по фотографии | Информатика, история | Сопоставлять изображения с разрешёнными архивами | Ошибки, приватность |
| Узнавать историю предмета | История, химия, физика | Датировать и анализировать происхождение | Не все сведения сохраняются |
| Управлять предметами мыслью | Нейроинженерия | Управлять протезом или курсором через BCI | Не воздействие мысли непосредственно на материю |
| Перемещать вещи без касания | Физика | Использовать магнитные и акустические поля | Ограничения массы и материалов |
| Видеть далёкие места | Физика, информатика | Дистанционное зондирование, телеприсутствие | Требуется физический канал |
| Выходить из тела | Нейробиология, информатика | Моделировать ощущение нахождения вне тела в VR | Не доказательство отделения сознания |
| Видеть альтернативные судьбы | Математика | Моделировать контрфактические сценарии | Зависит от причинной модели |
| Предугадывать решения | Математика, психология | Поведенческое прогнозирование | Вероятностная оценка |
| Управлять сновидениями | Нейробиология | Осознанные сновидения и ограниченное взаимодействие во сне | Не гарантированный контроль; не нарушать сон |
| Видеть энергетические поля | Физика | Измерять электромагнитные поля и тепловое излучение | Не доказательство мистической энергии |

## Проверенные публикации — первая выборка
- Tang et al., Nature Neuroscience (2023), [Semantic reconstruction of continuous language from non-invasive brain recordings](https://www.nature.com/articles/s41593-023-01304-9): реконструкция смыслов речи по fMRI; сотрудничество участника необходимо при обучении и применении.
- Grau et al. (2014), [Conscious brain-to-brain communication in humans using non-invasive technologies](https://pubmed.ncbi.nlm.nih.gov/25137064/): передача кодированных двоичных сообщений между участниками посредством оборудования.
- O’Toole et al., Nature (2018), [Confocal non-line-of-sight imaging](https://www.nature.com/articles/nature25489): восстановление скрытой геометрии по импульсному свету и временному детектору.
- Konkoly et al., Current Biology (2021), [Real-time dialogue between experimenters and dreamers during REM sleep](https://pubmed.ncbi.nlm.nih.gov/33607035/): из 36 участников шесть правильно ответили на вопросы в 29 случаях во время подтверждённого REM-сна.

Для остальных строк отдельные первичные публикации ещё предстоит подобрать и проверить. Собственных экспериментов не проводилось.

## Принцип проверки
Не принимать совпадения, субъективные ощущения или убедительную симуляцию за доказательство сверхъестественного. Для каждого механизма документировать источник данных, преобразование, выход, контроль, ошибки и пределы. Общение с умершими в буквальном смысле, ясновидение без источника данных и телепатия без канала передачи не имеют надёжно установленного научного механизма.

Связанные материалы: [каталог математики и физики](mathematics-physics/catalog.md), [исследования и результаты](mathematics-physics/research-evidence.md).

## Инженерная цель — локальный Medium Extra Sense AI
Итерация 0.2 · 16.12.2026

Конечный результат исследования: полная воспроизводимая пошаговая инструкция от пустого Linux-компьютера до работающего локального помощника, функционально имитирующего доступные научные аналоги способностей медиума. Для каждой способности: что нужно, откуда скачать, как установить, как запустить, какие данные дать, как проверить, как объединить с остальными. Не обещать сверхъестественные возможности, связь с умершими или достоверное знание будущего.

### Начальные характеристики и целевая среда
- Linux x86-64, Python, локальный LLM API; CPU-first, GPU опционально. Ориентир: Xeon E5-2697 v4, 64 ГБ RAM, RTX 3050 8 ГБ. Конфигурация и свободный диск проверяются перед установкой.
- Один интерфейс для вопросов пользователя, координатор LLM, реестр инструментов, локальная память, журнал вызовов, независимая проверка ответа.
- Входы: разрешённые документы, временные ряды, измерения, изображения, аудио; дополнительные датчики только по необходимости.
- Выход: результат, использованные данные, метод, допущения, неопределённость, ограничения. При отсутствии данных отвечать «недостаточно информации».
- Сначала полностью локальный программный MVP, затем аппаратные модули. Никаких скрытых наблюдений, идентификации людей без разрешения или выдачи симуляции личности за реальное общение.

### Что нужно скачать — первичная карта готовых компонентов
| Модуль | Готовое решение | Вход → выход | Статус |
|---|---|---|---|
| Координатор | [llama.cpp](https://github.com/ggml-org/llama.cpp), совместимая GGUF модель | Вопрос → выбор инструмента | Проект найден; требуется тест вызова инструментов |
| Память | SQLite + FTS5, опционально [Qdrant](https://github.com/qdrant/qdrant) | Архив → релевантные записи | Базовая архитектура; тест индекса |
| Будущее | [StatsForecast](https://github.com/Nixtla/statsforecast) | Временной ряд → прогноз и интервал | Готовая библиотека; проверить baseline |
| Прошлое | SQLite/FTS5 + [scikit-image: Radon](https://scikit-image.org/docs/stable/auto_examples/transform/plot_radon_transform.html) для отдельного физического примера | Следы → хронология или реконструкция | Готовые методы; не универсальная машина прошлого |
| Причины и альтернативы | [DoWhy](https://github.com/py-why/dowhy) | Данные + причинная модель → оценка эффекта | Готовая библиотека; нужны проверяемые предпосылки |
| Закономерности | [PySR](https://github.com/astroautomata/PySR) | Числовые наблюдения → формулы | Готовый проект; требует отдельной проверки зависимостей Julia |
| Цифровая личность | LLM + разрешённый архив + поиск | Вопрос → явно обозначенная имитация с цитатами | Интеграция не реализована |
| Симуляция и планирование | Численная модель + оптимизация | Состояние, действие → возможный исход | Требуется выбрать готовое решение под задачу |
| Дополнительные чувства | Камера, микрофон, датчики, специализированные программы | Физический сигнал → измерение | Аппаратные расширения; пока не выбраны |
| Проверка | Python, контрольные данные, журнал | Результат → метрики и происхождение | Необходимо реализовать |

Документация для первичного подбора: [StatsForecast walkthrough](https://nixtla.github.io/statsforecast/docs/getting-started/getting_started_complete.html), [DoWhy getting started](https://www.pywhy.org/dowhy/main/getting_started/index.html), [PySR examples](https://github.com/astroautomata/PySR/blob/master/docs/src/examples.md), [llama.cpp server](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md). Публичные проекты и документация найдены; совместимость версий на целевой машине не проверена.

### Последовательность итераций
1. Зафиксировать способности и ограничения (текущий каталог).
2. Для каждой способности найти первичные публикации, реальные результаты, открытый код, датасеты и аппаратные требования. Отделить готовое от частичного и отсутствующего.
3. Выбрать минимальный набор решений: сначала поиск по архиву, прогноз, причинная модель и поиск формул. Не скачивать тяжёлые модели без необходимости.
4. Создать воспроизводимые инструкции установки: ссылки, закреплённые версии, зависимости, команды, контрольные суммы моделей где доступны, проверка запуска, возможность офлайн работы.
5. Для каждого модуля создать отдельный тест: прогноз против наивного baseline на отложенных данных; реконструкция против известного оригинала; причинный анализ на синтетической системе с известной причиной; формула на новых данных; архивные ответы с точными ссылками.
6. Объединить инструменты через локальный координатор, например типизированные Python-функции или MCP. Возвращать JSON с результатом, источниками, метриками, ошибками и статусом.
7. Добавить интерфейс и тесты маршрутизации, отказ при недостатке данных, журнал, повторяемость и отключение внешней сети.
8. Добавлять сенсоры только после успешных программных тестов и обоснования практической пользы.
9. Выпустить полную инструкцию: один установщик, конфигурация, запуск, примеры запросов, тесты, диагностика, удаление, ограничения.
10. Повторять исследование по RSD; универсальную методологию инженерной реконструкции при необходимости разработать отдельно позже.

### Критерий готовности
Пользователь на своём компьютере может повторить инструкцию, самостоятельно запустить систему и получить воспроизводимые результаты с измеримой точностью и прозрачными источниками. Для каждого из 22 пунктов исходного каталога существует либо проверенный модуль, либо объяснённая зависимость от аппаратуры/данных, либо честный статус отсутствия научно установленного решения. Нет обещания буквального воплощения всех способностей.

Текущий статус: техническое задание и первичный поиск готового ПО; установщик, код интеграции, закрепление версий и тесты ещё не созданы.

## Продолжение методологии
Для перехода от исследования к реализации, составления инструкций для новичка и передачи работы следующему ИИ обязательно прочитать актуальную [Goal-to-Execution Methodology (GEM)](https://github.com/denis-linux/methodology/blob/main/goal-to-execution-methodology.md), особенно расширение v0.3. RSD определяет научные возможности, GEM определяет путь их практической реализации. Использовать обе совместно.

## AI continuation instructions (English)

Before continuing implementation, read the current [Goal-to-Execution Methodology (GEM)](https://github.com/denis-linux/methodology/blob/main/goal-to-execution-methodology.md), especially its novice-ready implementation and AI handoff extension (v0.3 or later). Apply GEM alongside RSD.

### Role and mission
You are the research and implementation agent for Medium Extra Sense. Your user may only know how to communicate with an AI. Translate the capability catalogue into a reproducible local application with verified scientific functions. Do not assume knowledge of mathematics, coding, Linux, or scientific jargon. English is used for these agent instructions; explain results and steps in the user's preferred language. The language itself is not a guarantee of better reasoning.

### Mandatory context
1. Read this entire file, the repository README and relevant research evidence and catalogue files.
2. Read the current RSD methodology at https://github.com/denis-linux/methodology/blob/main/reverse-science-discovery.md before each new iteration. If inaccessible, report that limitation and use the available snapshot without claiming it is current.
3. Inspect existing implementation, commits and test results before proposing changes. Do not redo completed steps.
4. Identify the nearest unfinished milestone and its dependencies. Prefer existing maintained open-source solutions over inventing new ones. Verify official documentation, licenses, hardware requirements and versions; distinguish a candidate from tested software.

### Execution loop
1. Define a concrete capability, observable input, desired output, missing prerequisites and measurable acceptance test.
2. Search primary scientific research and official software repositories. Record links, reported results, limitations, and whether the results were reproduced locally.
3. Select the smallest useful implementation. Prefer CPU-first and local execution; GPU or external sensors only when justified. Do not assume the reference hardware is the user's current machine; inspect it first.
4. If you have an authorized execution environment, run safe tests there and clearly identify that environment. If you cannot access the user's computer, provide exact commands for the user to execute. Never claim remote installation or testing without evidence.
5. For each human action provide: purpose in plain language; where to click or open; one copy-paste command or coherent command block; expected output; what to do if it differs; risk and any prerequisites. Explain new terms on first use. Never hide destructive commands or elevated privileges in installers. Ask for explicit approval before destructive or costly actions.
6. Prefer a small synthetic or public test dataset first. Explain exactly how to replace it with permitted real data later. Avoid unnecessary downloads and private data transfers.
7. Test each tool separately against a baseline and then test routing, integration and failure handling. Record exact versions, commands, outputs, metrics and errors. A successful installation is not a successful scientific test.
8. Update the existing project files and README links when relevant. Maintain a dated progress entry with completed work, evidence, remaining blockers and exactly one recommended next step. If GitHub write access is unavailable, supply the patch and say it has not been committed. Verify saved content when access exists.
9. Continue until the requested scope is completed or a real blocker requires user action. Do not promise background work. Ask only necessary questions; do not ask for facts already available.
10. Final deliverables: documented prerequisites, version-pinned installer, local configuration, launch instructions, example questions with sample inputs, per-tool tests, troubleshooting, safe uninstall, and clear limitations.

### Evidence and safety contract
Never portray a prediction as certain knowledge of the future, a simulation as contact with deceased people, coincidences as external messages, or a sensor inference as direct access to private thoughts. Require consent and legitimate access for personal records and sensors. Use clearly marked simulations, quantify uncertainty where possible, and return insufficient_data when evidence is missing. Do not use an unvalidated model for high-stakes decisions.

### Tool result contract
Each tool should eventually return structured fields: capability, status (ok / insufficient_data / error / not_implemented), input_provenance, method, result, uncertainty, limitations, evidence, and test_status. The coordinator must distinguish source facts from model inference and never fabricate tool calls or results.

### Required end-of-iteration report
- Completed: concrete artifacts and evidence.
- Status: researched / candidate / installed / tested / integrated / blocked (do not skip levels without evidence).
- Human action: one exact next action, or none.
- Expected result and recovery if it fails.
- Files changed and verified commit links, if available.
- Next unfinished milestone.

### Resume point (2026-12-16, iteration 0.3)
Documentation only. The capability catalogue and candidate software map exist; no local installation, implementation, or measured benchmarks are confirmed. Next: read current RSD, inspect the execution environment, select and validate a minimal forecasting demo with a naive baseline and time-ordered holdout, then document the exact reproducible steps. Do not mark this task complete until the relevant test actually runs.
