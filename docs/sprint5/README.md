# Спринт 5: Регресія і звіт про якість - Довідник пакета інкременту (`finkit1337`)

**Продукт:** П2 "ФінКит" - онлайн-банкінг для фізичних осіб (demo ParaBank + модуль `ua.kpi.tzyapz.finkit` версії `2.0.0`)  
**Період Спринту 5:** 19.11.2026 - 03.12.2026  
**Дата зведення довідника:** 03.12.2026  
**Вердикт готовності до випуску:** **`NO-GO`** (порушено безумовні критерії `К1`, `К4` та умовний `К3-PR`)

---

## 1. Склад команди та ротація ролей у Спринті 5

| № | ПІБ | GitHub-логін | Роль у Спринті 5 | Основні артефакти в інкременті |
| :-: | --- | --- | :---: | --- |
| 1 | Сушко Ілля | `Illsush` | **КТ** | `regression-plan.md`, `quality-report.docx`/`.pdf`, `presentation.pdf`, затвердження статусів у `defects-regression.md` |
| 2 | Бойко Олег | `olegkherson` | **ТА** | `TC-021...TC-040` у `regression-log.xlsx`, `traceability-matrix.xlsx`, розрахунок 7 метрик, розд. 8 звіту, слайд 9 |
| 3 | Закусило Дмитрій | `FB43ZakusyloDmytriy` | **ІТ** | `surefire-v1/`, `surefire-v2/`, `TC-001...TC-020`, `regression-log.xlsx`, `defects-regression.md`, розд. 6-7 звіту, слайди 5, 8 і демо |
| 4 | Бурлачка Артем | `theluminal` | **СМ** | `tasks.md`, `review-checklist.md`, `retro-semester.md`, `docs/sprint5/README.md`, слайд 7 (ІТ Спринту 4) |
| 5 | Топчій Микита | `MykytaTop` | **АО** | `auditor-opinion.md` (Додаток Б звіту, 5 каверзних питань), слайди 4, 6 |

---

## 2. Ключові верифіковані показники інкременту (`v2`)

Усі числові значення пройшли внутрішню рецензію (`review-checklist.md`) та незалежну програмну звірку аудитора (`auditor-opinion.md`) із результатом **`0` розбіжностей**:

- **Рішення `go/no-go`:** **`NO-GO`** (критерії `К1...К5` затверджено `21.11.2026` у `regression-plan.md` до прогонів `22.11 - 25.11.2026`). Порушено `К1` (`2` відкриті `Critical` > `0`), `К4` (`1` нова регресія `v2` > `0`) і `К3-PR` (`62.67 % < 80 %`, `76.00 % < 85 %`); виконано `К2` (`90.70 %`, `High = 100 %`), `К3-E` (`100 %`, `0 Blocked`) і `К5` (`31/31` верифіковано).
- **Виконання тест-набору:** **`75`** кейсів/методів (`40` ручних + `25` JUnit + `10` WebDriver) -> **`47 Passed / 28 Failed / 0 Blocked / 0 Skipped`** (`E = 100.00 %`, `PR_заг = 62.67 %`). За контурами: ручні `45.00 %` (`18/40`), JUnit-методи `76.00 %` (`19/25`), WebDriver `100.00 %` (`10/10`), автоматизація `A = 46.67 %` (`35/75`).
- **Порівняння Surefire `v1` vs `v2` (`79` викликів):** у JUnit `v1` мав `53/69` (`16 Failed`), `v2` має **`63/69` (`6 Failed`, `91.30 %`)**; переходи за викликами JUnit: `51 Passed->Passed`, `12 Failed->Passed`, `4 Failed->Failed`, **`2 Passed->Failed`** (`ІТ-1` і `АО-2`); разом із `10` UI-викликами WebDriver (`10/10 Passed`): **`73/79` (`92.41 %`)**.
- **Покриття вимог `SRS-1.1`:** **`39 / 43` (`90.70 %`)**, для пріоритету `High` - **`23 / 23` (`100.00 %`)**, виправлено прив'язку `TC-030 -> F-140`. Поза покриттям `4` обґрунтовані вимоги: `BL-60` (не реалізовано `recipients.csv` у `v2`), `P-20` (`500` оп/хв поза demo), `D-10`, `D-20` (документацію не надано).
- **Реєстр дефектів:** **`33`** дефекти (**`27` відкритих / `6` закритих**; щільність на 10 вимог: `6.28` відкритих / `7.67` усіх). Статуси: `21 Open` (demo S3), `4 Reopened` (`BUG-M04`, `BUG-M05`, `BUG-M07`, `BUG-M08`), `2` нових `Open` (**`BUG-M09`** - регресія `v2` у `TransferValidator.java:45`; **`BUG-026`** - відсутність денного ліміту `50 000.00` грн у demo), `4 Closed (verified)` (`BUG-M01`, `BUG-M02`, `BUG-M03`, `BUG-M06`), `2 Closed (not reproducible)` (`BUG-002`, `BUG-019`).

---

## 3. Структура каталогу `docs/sprint5/`

| Файл / каталог | Призначення | Відповідальний |
| --- | --- | :-: |
| [`README.md`](README.md) | Довідник пакета Спринту 5, інструкції запуску тестів та індекс файлів | СМ |
| [`regression-plan.md`](regression-plan.md) | План регресії (усі 75 одиниць, розподіл ручних прогонів, пороги `К1...К5` від `21.11.2026`) | КТ |
| [`regression-log.xlsx`](regression-log.xlsx) | Журнал регресії (`75` записів, `79` викликів Surefire, аркуш `Підсумок`) | ІТ / ТА |
| [`traceability-matrix.xlsx`](traceability-matrix.xlsx) | Повна матриця `43` вимог `SRS-1.1` і `33` дефектів, аркуш `Непокриті`, аркуш метрик | ТА |
| [`defects-regression.md`](defects-regression.md) | Нові дефекти `BUG-M09` і `BUG-026` та зведена верифікація всіх `33` дефектів проєкту | ІТ / КТ |
| [`quality-report.docx`](quality-report.docx) / [`quality-report.pdf`](quality-report.pdf) | Фінальний "Звіт про якість продукту" (Титул, Резюме, розділи 1-9, Додаток А і Додаток Б; `19` стор.) | КТ (за участі ІТ, ТА) |
| [`presentation.pdf`](presentation.pdf) | Презентація захисту (`10` слайдів за розд. 3.9, розподіл між усіма `5` учасниками) | КТ + вся команда |
| [`review-checklist.md`](review-checklist.md) | Протокол внутрішньої рецензії звіту і досьє (`16/16` пунктів DoD, зауваження зі статусом `виправлено`) | СМ |
| [`auditor-opinion.md`](auditor-opinion.md) | Висновок незалежного аудитора-опонента (`0` розбіжностей, 5 каверзних питань і відповідей) | АО |
| [`retro-semester.md`](retro-semester.md) | Окремий протокол ретроспективи семестру за Спринтами 1-5 та перевірка рішень Спринту 4 | СМ |
| [`tasks.md`](tasks.md) | Фіналізована дошка задач Спринту 5 (`S5-01...S5-20`, усі зі статусом `Виконано`) | СМ |
| [`surefire-v1/`](surefire-v1/) | Звіти Maven Surefire (`XML` + `TXT`) для базового прогону на модулі `finkit/v1` (`6` файлів) | ІТ |
| [`surefire-v2/`](surefire-v2/) | Звіти Maven Surefire (`XML` + `TXT`) для `finkit/v2` і WebDriver (`10` файлів) | ІТ |

---

## 4. Інструкція локального запуску тестів Maven (`finkit/v2`)

Збірка та запуск виконуються з кореня робочого каталогу `D:\Tzaps\sprint5_work` (вимоги: JDK `17+`, перевірено на JDK `23`; Apache Maven `3.9.x`, у локальному середовищі `D:\Tzaps\tools\apache-maven\bin\mvn.cmd`):

1. **Запуск юніт-тестів JUnit 5 (offline, без `@Tag("ui")`):**
   ```powershell
   cd D:\Tzaps\sprint5_work
   $env:JAVA_HOME = "C:\Program Files\Java\jdk-23"
   D:\Tzaps\tools\apache-maven\bin\mvn.cmd test
   ```
   **Очікуваний результат на `finkit/v2`:** `Tests run: 69, Failures: 6, Errors: 0, Skipped: 0` (`BUILD FAILURE` за ~4.5 с: `LoanCalculatorTest` `29/29 Passed`, `AccountLedgerTest` `9/11` [`СМ-3`, `АО-3`], `TransferValidatorTest` `25/29` [`ІТ-1`, `ІТ-3`, `КТ-3`, `АО-2`]).

2. **Запуск лише UI-тестів WebDriver у headless Chrome (потрібний доступ до demo ParaBank):**
   ```powershell
   D:\Tzaps\tools\apache-maven\bin\mvn.cmd test -DexcludedGroups=none -Dtest="*UiTest"
   ```
   **Очікуваний результат:** `Tests run: 10, Failures: 0, Errors: 0, Skipped: 0` (`BUILD SUCCESS`).

3. **Повний комбінований прогін (`69` юніт + `10` UI):**
   ```powershell
   D:\Tzaps\tools\apache-maven\bin\mvn.cmd test -DexcludedGroups=none
   ```
   **Очікуваний результат:** `Tests run: 79, Failures: 6, Errors: 0, Skipped: 0`.

---

## 5. Примітка про локальну автономність

Усі файли, оновлення статусів дефектів, документи та звіти Спринту 5 сформовано локально у каталозі `D:\Tzaps\sprint5_work` без внесення змін до віддаленого репозиторію GitHub (`https://github.com/olegkherson/finkit1337`) та без модифікації артефактів Спринтів 1-4 (`docs/sprint1...sprint4/`).
