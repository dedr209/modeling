# Лабораторна робота № 2 — Діаграма класів

**Студент:** Бондар Віталій, ІПЗ-23-4 · 

**Предметна область:** Інформаційно-аналітична система моніторингу та детекції нестабільних тестів в автоматизованому тестуванні

## Мета

Опанувати нотацію UML-діаграми класів і змоделювати основні сутності предметної області, їхні атрибути, операції та структурні зв’язки (узагальнення, реалізація, композиція, агрегація, асоціація з кратністю, залежність) на основі артефактів Лабораторної роботи № 1.

## Вихідні дані

Основою для побудови діаграми класів стали артефакти Лабораторної роботи № 1 та глосарій репозиторію:

- **Діаграма варіантів використання (Use Case) та специфікації `UC01–UC09`:**
  - `UC01` — Виявити потенційно нестабільні тести;
  - `UC02` — Переглянути результати аналізу;
  - `UC03` — Підтвердити або відхилити класифікацію тесту;
  - `UC04` — Надіслати сповіщення про нестабільні тести;
  - `UC05–UC07` — Передати результати тестування на аналіз (із CI/CD або через ручне завантаження JUnit XML);
  - `UC08` — Перевірити та зберегти результати тестування;
  - `UC09` — Налаштувати проєкт та інтеграції.
- **Актори з Лаб. № 1:** внутрішні актори — QA-інженер, Адміністратор, Модератор результатів, Розробник, Керівник команди; зовнішні системи — CI/CD-система та зовнішні сервіси сповіщень (Slack / Email / Telegram).
- **Глосарій предметної області:** [`glossary.md`](../glossary.md) — джерело єдиної термінології та відповідності українських термінів англійським ідентифікаторам моделі.

## Перелік класів предметної області

Модель містить 13 класів (включно з абстрактним класом `User`), 1 інтерфейс (`Validatable`) та 1 перелічення (`ClassificationStatus`). Назви ідентифікаторів узгоджено з [`glossary.md`](../glossary.md).

| Клас / Інтерфейс / Перелічення | Тип | Призначення в предметній області |
| :--- | :--- | :--- |
| `User` (Користувач) | Абстрактний клас | Базові облікові дані, автентифікація та перегляд результатів аналізу (`UC02`) для всіх внутрішніх ролей; спільний тип автора експертної оцінки (`UC03`). |
| `QAEngineer` (Інженер із забезпечення якості) | Клас (нащадок `User`) | Ініціює аналіз стабільності тестів (`UC01`), завантажує звіти JUnit вручну (`UC07`) і подає експертні оцінки (`UC03`). |
| `Administrator` (Адміністратор) | Клас (нащадок `User`) | Налаштовує інтеграції проєкту з репозиторієм і CI/CD та керує правилами сповіщень (`UC09`). |
| `TeamLead` (Керівник команди) | Клас (нащадок `User`) | Налаштовує інтеграції проєкту й керує правилами сповіщень (`UC09`); успадковує перегляд аналітики (`UC02`). |
| `Moderator` (Модератор) | Клас (нащадок `User`) | Переглядає результати класифікації, надає експертні оцінки та розв’язує спірні випадки (`UC03`). |
| `Validatable` (Валідований об’єкт) | Інтерфейс | Визначає контракт перевірки коректності даних (`validate()`) та отримання переліку помилок (`getValidationErrors()`) для `UC03` і `UC08`. |
| `ClassificationStatus` (Класифікація тесту) | Перелічення (`enum`) | Задає допустимі статуси стабільності тесту з `UC01`: `POTENTIALLY_FLAKY`, `STABLE`, `INSUFFICIENT_DATA`. |
| `Project` (Проєкт) | Клас | Тестований програмний проєкт із прив’язаним репозиторієм, порогом нестабільності, тестовими випадками, прогонами та правилами сповіщень (`UC09`). |
| `TestCase` (Тестовий випадок) | Клас | Описаний автоматизований тест (ідентифікатор, повна назва, шлях до файлу), для якого зберігається історія виконань. |
| `TestRun` (Прогін тестів) | Клас (реалізує `Validatable`) | Одне виконання набору тестів із CI/CD або ручного імпорту з прив’язкою до коміту, середовища, джерела та часу (`UC05–UC08`). |
| `TestExecution` (Тестове виконання) | Клас | Окремий результат запуску тестового випадку в межах прогону (статус, тривалість у мс, стек помилки). |
| `AnalysisResult` (Результат аналізу) | Клас | Висновок детектора щодо тесту на певному коміті: кількість спостережень, похідна частка падінь `/failureRate` і статус класифікації (`UC01`). |
| `ExpertReview` (Експертна оцінка) | Клас (реалізує `Validatable`) | Збережене рішення QA-інженера або модератора щодо класифікації тесту з обґрунтуванням і позначкою хибного спрацьовування (`UC03`). |
| `NotificationRule` (Правило сповіщень) | Клас | Налаштоване порогове правило-тригер для оцінки результату аналізу та ініціювання сповіщення (`UC04`, `UC09`). |
| `Notification` (Сповіщення) | Клас | Повідомлення про виявлені нестабільні тести для доставлення через вибраний зовнішній канал (`UC04`). |

## Діаграма класів

Вихідний файл діаграми збережено у [lab02\_classes.puml](lab02_classes.puml). Нижче наведено повний код діаграми у форматі PlantUML для рендерингу безпосередньо у звіті:

```plantuml
@startuml
skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam backgroundColor white
skinparam defaultFontName DejaVu Sans
skinparam defaultFontSize 12
skinparam nodesep 45
skinparam ranksep 55

abstract class User {
  # userId: String
  # fullName: String
  # email: String
  # role: String
  + authenticate(): boolean
  + viewAnalysisResults(project: Project): List<AnalysisResult>
}

class QAEngineer {
  - specialization: String
  - accessLevel: String
  - activeProjectsCount: int
  + triggerAnalysis(project: Project, commitHash: String): List<AnalysisResult>
  + uploadJUnitReport(filePath: String, project: Project): TestRun
}

class Administrator {
  - adminLevel: String
  - integrationToken: String
  - lastConfigUpdate: Date
  + configureIntegration(project: Project, repoUrl: String): void
  + manageNotificationRule(project: Project, rule: NotificationRule): void
}

class TeamLead {
  - teamScope: String
  + configureIntegration(project: Project, repoUrl: String): void
  + manageNotificationRule(project: Project, rule: NotificationRule): void
}

class Moderator {
  - moderationScope: String
  - resolvedDisputesCount: int
  - lastReviewDate: Date
  + reviewClassification(result: AnalysisResult): ExpertReview
  + resolveDispute(review: ExpertReview, comment: String): void
}

interface Validatable {
  + validate(): boolean
  + getValidationErrors(): List<String>
}

enum ClassificationStatus {
  POTENTIALLY_FLAKY
  STABLE
  INSUFFICIENT_DATA
}

class Project {
  - projectId: String
  - name: String
  - repositoryUrl: String
  - flakinessThreshold: double
  + addTestCase(testCase: TestCase): void
  + updateAnalysisSettings(threshold: double): void
}

class TestCase {
  - testId: String
  - fullName: String
  - filePath: String
  + getExecutionHistory(commitHash: String): List<TestExecution>
  + markAsArchived(): void
}

class TestRun {
  - runId: String
  - commitHash: String
  - environmentParams: String
  - source: String
  - executedAt: Date
  + validate(): boolean
  + getValidationErrors(): List<String>
  + addExecution(execution: TestExecution): void
}

class TestExecution {
  - executionId: String
  - status: String
  - durationMs: long
  - failureStackTrace: String
  + isPassed(): boolean
  + getFailureLog(): String
}

class AnalysisResult {
  - analysisId: String
  - commitHash: String
  - observationsCount: int
  - /failureRate: double
  - status: ClassificationStatus
  + calculateMetrics(executions: List<TestExecution>): void
  + exceedsThreshold(threshold: double): boolean
}

class ExpertReview {
  - reviewId: String
  - decision: String
  - justification: String
  - isFalsePositive: boolean
  - createdAt: Date
  + validate(): boolean
  + getValidationErrors(): List<String>
  + recordDecision(decision: String, justification: String): void
}

class NotificationRule {
  - ruleId: String
  - name: String
  - triggerThreshold: double
  - isEnabled: boolean
  + evaluate(result: AnalysisResult): boolean
  + toggleStatus(): void
}

class Notification {
  - notificationId: String
  - channel: String
  - messageBody: String
  - deliveryStatus: String
  + send(): boolean
  + retryDelivery(): boolean
}

' --- 1. Generalization (Узагальнення / Спадкування) ---
User <|-- QAEngineer
User <|-- Administrator
User <|-- TeamLead
User <|-- Moderator

' --- 2. Realization (Реалізація інтерфейсу) ---
TestRun ..|> Validatable
ExpertReview ..|> Validatable

' --- 3. Composition (Композиція) ---
Project "1" *-- "0..*" TestCase : owns
TestRun "1" *-- "1..*" TestExecution : consists of

' --- 4. Aggregation (Агрегація) ---
Project "0..*" o-- "0..*" NotificationRule : applies

' --- 5. Association (Асоціації з множинністю) ---
Administrator "0..*" -- "0..*" Project : configures >
TeamLead "0..*" -- "0..*" Project : configures >
QAEngineer "0..1" -- "0..*" TestRun : uploads manually >
QAEngineer "1" -- "0..*" AnalysisResult : initiates >
User "1" -- "0..*" ExpertReview : authors (QAEngineer or Moderator) >
Project "1" -- "0..*" TestRun : accumulates >
TestExecution "0..*" -- "1" TestCase : records >
AnalysisResult "0..*" -- "1" TestCase : evaluates >
AnalysisResult "1" -- "0..1" ExpertReview : clarified by >
NotificationRule "1" -- "0..*" Notification : triggers >
AnalysisResult "1" -- "0..*" Notification : generates >

' --- Dependency (Залежність від enum) ---
AnalysisResult ..> ClassificationStatus : uses
AnalysisResult ..> TestExecution : analyzes
@enduml
```

На діаграмі застосовано всі базові типи зв’язків UML: **генералізація** (`User` і його підкласи), **реалізація** (`TestRun` та `ExpertReview` реалізують `Validatable`), **композиція** (`Project ◆ TestCase`, `TestRun ◆ TestExecution`), **агрегація** (`Project ◇ NotificationRule`), **асоціація з кратністю** та **залежність** (`AnalysisResult ..> ClassificationStatus` і `AnalysisResult ..> TestExecution`).

## Обґрунтування агрегації та композиції

Для кожного зв’язку «ціле–частина» застосовано тест життєвого циклу (**«Якщо видалити ціле, чи має сенс частині продовжувати існувати самій по собі?»**) та критерії OMG UML: винятковість володіння, обов’язкова прив’язка й каскадне видалення. Додатково обґрунтовано вибір звичайної асоціації для межової пари `AnalysisResult — ExpertReview`.

| Зв’язок | Тип | Тест життєвого циклу та обґрунтування |
| :--- | :--- | :--- |
| `Project ◆ TestCase` | Композиція (`1` — `0..*`) | **Ні, частина не має сенсу без цілого.** Автоматизований тестовий випадок прив’язаний до конкретного проєкту та його репозиторію (`filePath`). Виконуються всі критерії композиції: винятковість володіння (тест належить лише одному проєкту), обов’язкова прив’язка та каскадне видалення (видалення проєкту видаляє всі його тестові випадки). |
| `TestRun ◆ TestExecution` | Композиція (`1` — `1..*`) | **Ні, частина не має сенсу без цілого.** Окреме тестове виконання (статус, тривалість, стек падіння) не існує поза контекстом конкретного прогону, коміту та середовища. При видаленні або відхиленні дубліката прогону (`UC08`) усі його записи `TestExecution` видаляються каскадно. |
| `Project ◇ NotificationRule` | Агрегація (`0..*` — `0..*`) | **Так, частина може існувати незалежно.** Типове правило сповіщень (наприклад, «Надіслати сповіщення при частці падінь > 20%») може одночасно застосовуватися до кількох проєктів. Якщо один проєкт видаляється із системи, правило продовжує існувати для інших проєктів без каскадного видалення. |
| `AnalysisResult — ExpertReview` | Асоціація (`1` — `0..1`) | **Не є відношенням «ціле–частина».** За специфікацією `UC03` експертна оцінка є окремою сутністю з часом створення; рівно один `User` є її автором, причому роль автора обмежена `QAEngineer` або `Moderator`. Оцінка уточнює початковий висновок детектора, не перезаписуючи й не входячи до його внутрішньої структури. |

Для зв’язків конфігурації використано кратності `0..*` з обох боків: ЛР1 визначає, що керівник команди або адміністратор може налаштовувати проєкт, але не вимагає, щоб кожен із них обов’язково мав хоча б один проєкт.

## Узгодженість з попередніми лабами

### Зміни та трасованість елементів між Лаб. № 1 і Лаб. № 2

| Елемент | Де вже є | Що змінилося |
| :--- | :--- | :--- |
| Внутрішні актори (`QAEngineer`, `Administrator`, `Moderator`) | Лаб. № 1 (діаграма Use Case) | Оформлено як підкласи абстрактного класу `User` із власними атрибутами та операціями; додано відповідні терміни до `glossary.md`. |
| Роль «Розробник» | Лаб. № 1 (діаграма Use Case, `UC02`) | Узагальнено через базовий клас `User` (атрибут `role` та метод `viewAnalysisResults()`), без окремого підкласу без унікальної поведінки. |
| Роль «Керівник команди» | Лаб. № 1 (діаграма Use Case, `UC02`, `UC09`) | Представлено підкласом `TeamLead`: унікальна поведінка налаштування проєктів та інтеграцій відповідає актору UC09. |
| Зовнішні актори (CI/CD, сервіси сповіщень) | Лаб. № 1 (діаграма Use Case, `UC04–UC06`) | На рівні доменної діаграми класів представлені через інтеграційні поля та сутності (`TestRun.source`, `Administrator.integrationToken`, `Notification.channel`). |
| Доменні сутності (`Project`, `TestCase`, `TestRun`, `TestExecution`, `AnalysisResult`, `ExpertReview`, `NotificationRule`, `Notification`) | Лаб. № 1 (специфікації `UC01–UC09`) та `glossary.md` | Деталізовано до класів із атрибутами, методами та кратністю зв’язків; у `glossary.md` додано англійські відповідники в дужках і відсутні сутності. |
| Перевірка даних і вердикти класифікації (`Validatable`, `ClassificationStatus`) | Лаб. № 1 (правила валідації в `UC03`, `UC08` та вердикти в `UC01`) | Винесено в окремий інтерфейс `Validatable` та перелічення `ClassificationStatus` і зафіксовано в `glossary.md`. |

### Покриття варіантів використання з Лаб. № 1 класами та методами

| Use Case із Лаб. № 1 | Задіяні класи та ключові методи діаграми класів |
| :--- | :--- |
| `UC01`. Виявити потенційно нестабільні тести | `QAEngineer.triggerAnalysis()`, `Project`, `TestCase`, `TestExecution`, `AnalysisResult` (`calculateMetrics()`, `exceedsThreshold()`), `ClassificationStatus` |
| `UC02`. Переглянути результати аналізу | `User.viewAnalysisResults()`, `AnalysisResult`, `TestCase.getExecutionHistory()`, `TestExecution`, `ExpertReview` |
| `UC03`. Підтвердити або відхилити класифікацію тесту | `QAEngineer`, `Moderator` (`reviewClassification()`, `resolveDispute()`), `AnalysisResult`, `ExpertReview.recordDecision()`, `Validatable` (`validate()`, `getValidationErrors()`) |
| `UC04`. Надіслати сповіщення про нестабільні тести | `AnalysisResult`, `NotificationRule.evaluate()`, `Notification` (`send()`, `retryDelivery()`) |
| `UC05–UC07`. Передати результати тестування на аналіз (CI/CD або вручну) | `QAEngineer.uploadJUnitReport()`, `Project`, `TestRun.addExecution()`, `TestExecution` |
| `UC08`. Перевірити та зберегти результати тестування | `TestRun`, `Validatable` (`validate()`, `getValidationErrors()`) |
| `UC09`. Налаштувати проєкт та інтеграції | `Administrator` або `TeamLead` (`configureIntegration()`, `manageNotificationRule()`), `Project.updateAnalysisSettings()`, `NotificationRule.toggleStatus()` |

## Використання ШІ

- **Що просили:** перевірити повноту структури `lab02_report.md` за вимогами методички, узгодити термінологію між `lab02_classes.puml` і `glossary.md`, виправити семантичні недоліки в діаграмі класів та оформити таблиці переліку класів, обґрунтування агрегації/композиції й узгодженості з `UC01–UC09`.
- **Що запропонував ШІ:** додати шапку звіту, вбудувати код діаграми блоком `plantuml`, уточнити множинності ручного завантаження `TestRun` і авторства `ExpertReview`, додати залежність `AnalysisResult ..> TestExecution`, уніфікувати параметр `project: Project` у `User.viewAnalysisResults()`, а також доповнити `glossary.md` англійськими відповідниками.
- **Що змінено або відкинуто:** код діаграми у звіті синхронізовано з `lab02_classes.puml`; авторство `ExpertReview` задано через одного `User` з роллю `QAEngineer` або `Moderator`; кратність ручного завантаження `TestRun` відображає необов’язковість автора для CI/CD-прогонів. Для `UC09` додано `TeamLead`, а вимогу мати щонайменше один проєкт на адміністратора не запроваджено через відсутність такого правила у вихідних вимогах.

## Висновок

Побудовано та задокументовано UML-діаграму класів інформаційно-аналітичної системи моніторингу та детекції нестабільних тестів (`lab02_classes.puml`), яка охоплює 13 класів, інтерфейс `Validatable` та перелічення `ClassificationStatus`. Обґрунтовано вибір композиції (`Project ◆ TestCase`, `TestRun ◆ TestExecution`), агрегації (`Project ◇ NotificationRule`) та асоціації (`AnalysisResult — ExpertReview`) за тестом життєвого циклу, узгоджено ролі `UC09` і `UC03` з Лабораторною роботою № 1 та ідентифікатори з глосарієм `glossary.md`.