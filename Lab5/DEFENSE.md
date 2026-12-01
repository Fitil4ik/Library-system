# DEFENSE - Завдання 5: Архітектура (Component)

## Що я просив у AI
Попросив побудувати компонентну діаграму архітектури бібліотечної системи у синтаксисі Mermaid (`flowchart TD`) із межею `LibrarySystem`, розбиттям на шари (`UI`, `API / Backend`, `Service`, `Data Access`, `Database`), зовнішніми сервісами (`PaymentGateway`, `EmailService`) та provided/required інтерфейсами. Промпти: `Lab5/ai/prompt-1.md`, `Lab5/ai/prompt-2.md`.

## Топ-3 розбіжності (spec <-> артефакт) + коміт-виправлення
| # | Що було не так (проти якого пункту spec) | Мій слід (промпт / фідбек / дод. spec) | Виправлення (коміт) |
|---|---|---|---|
| 1 | У коміті `2bb77cc` інтерфейс `ILoanService` містив зайвий публічний метод `checkLoanStatus()`, хоча за архітектурою Лаб 3 перевірка терміну позики інкапсульована всередині сервісу (пункт 4 `spec.md`). | `Lab5/ai/prompt-2.md` (пункт 1) + пункт 4 у `Lab5/spec.md` (коміт `43d2b3f`) | `e912b0a` |
| 2 | У коміті `2bb77cc` назви методів в інтерфейсах репозиторіїв та зовнішніх сервісів (`findActiveLoan()`, `applyFine()`, `getBookStatus()`, `chargeFine()`, `sendReceipt()`) не збігалися з Sequence-діаграмами Лаб 3 (`getActiveLoan()`, `saveCalculatedFine()`, `updateBookStatus()`, `processPayment()`, `sendConfirmation()`) (пункт 5 `spec.md`). | `Lab5/ai/prompt-2.md` (пункт 2) + пункт 5 у `Lab5/spec.md` (коміт `43d2b3f`) | `e912b0a` |
| 3 | У коміті `2bb77cc` у вузлі `LibraryDB` бракувало ключових полів і статусів із Лаб 1 та Лаб 4 (`return_date`, `fine_amount`, `AVAILABLE`, `LOANED`, `LOST`), а на залежності до `IPaymentGateway` замість ліміту в 3 спроби було вказано загальне `«sync, retry»` (пункт 6 `spec.md`). | `Lab5/ai/prompt-2.md` (пункт 3) + пункт 6 у `Lab5/spec.md` (коміт `43d2b3f`) | `e912b0a` |

## Ключове рішення - які альтернативи зважив і чому обрав цю (ADR)
`Lab5/adr/0001-layered-architecture-and-interfaces.md` - обрав вертикальну шарову діаграму в Mermaid `flowchart TD` із вкладеними підграфами всередині межі `LibrarySystem` замість PlantUML (який вимагає окремого рендеру) та плоского графа без інтерфейсів, а provided/required інтерфейси оформив як окремі вузли-капсули зі зв'язками `---o` та `-.->`.

## Перевірка
- Звірив кожен компонент, інтерфейс і метод у `Lab5/diagram.md` (коміт `e912b0a`) з усім ланцюгом попеердніх моделей: таблиці та атрибути `LibraryDB` (`Reader`, `Book`, `Loan`, `return_date`, `fine_amount`, `AVAILABLE`, `LOANED`, `LOST`) узгоджені з ER-моделлю Лаб 1; прецеденти `UC_Return`, `UC_CheckLoanStatus`, `UC_PayFine`, `UC_SendNotification` - із Лаб 2; сигнатури методів інтерфейсів - із Sequence-діаграмами Лаб 3; синхронний виклик `IPaymentGateway` (до 3 повторів при таймауті) та асинхронний сигнал `IEmailService` - із Activity-діаграмою Лаб 4.
- Перевірив рендер діаграми на GitHub та ациклічність залежностей: усі шари взаємодіють в одному напрямку від UI до БД (`UI -> API -> Service -> Data Access -> Database`), а зовнішні сервіси винесені за межі `LibrarySystem`.