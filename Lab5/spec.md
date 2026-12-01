# Специфікація архітектури - Component Diagram (Library-system)

## Намір
Описати архітектуру бібліотечної системи у вигляді UML Component Diagram, зв'язавши модель даних (Лаб 1), вимоги (Лаб 2), взаємодію об'єктів (Лаб 3) та процес повернення книги (Лаб 4) в єдину компонентну модель.

## Обрана нотація
Обрано компонентну діаграму у декларативному синтаксисі Mermaid (`flowchart` із групуванням шарів через `subgraph`).
- Mermaid нативно рендериться на GitHub прямо у Markdown-файлі без генерації окремих PNG або SVG зображень, як у Лаб 3 та Лаб 4.
- Підграфи дозволяють чітко показати межу системи `LibrarySystem`, розбити її на архітектурні шари та винести зовнішні інтеграції за її межі.
- Provided та required інтерфейси відображаються як окремі вузли-інтерфейси між компонентами.

## Межі
- В межах системи (`LibrarySystem`): клієнтський веб-інтерфейс (`LibraryWebUI`), шар API (`ReturnController`), сервісний шар (`LoanService`), шар доступу до даних (`LoanRepository`, `BookRepository`, `ReaderRepository`) та реляційна база даних (`LibraryDB`).
- Поза межами системи (зовнішні інтеграції): платіжний шлюз `PaymentGateway` та поштовий сервіс `EmailService`.

## Модулі по шарах і зовнішні інтеграції
1. UI-шар:
   - `LibraryWebUI` - веб-інтерфейс читача (`Reader`), через який ініціюється повернення книги або повідомлення про втрату (`UC_Return`).
2. API / Backend шар:
   - `ReturnController` - приймає HTTP-запити від UI (`initiateReturn`, `reportLostBook`) та повертає результат операції.
3. Сервісний шар:
   - `LoanService` - реалізує бізнес-логіку перевірки термінів (`UC_CheckLoanStatus`), розрахунку пені або компенсації, координації оплати (`UC_PayFine`) та сповіщень (`UC_SendNotification`).
4. Шар доступу до даних (Data Access):
   - `LoanRepository` - операції читання, нарахування штрафу та закриття позик (`Loan`).
   - `BookRepository` - перевірка та оновлення статусу примірника (`Book`: `AVAILABLE`, `LOANED`, `LOST`).
   - `ReaderRepository` - отримання контактних даних читача (`Reader.email`).
5. База даних:
   - `LibraryDB` - сховище даних із таблицями `Reader`, `Book`, `Loan` (за ER-моделлю Лаб 1).
6. Зовнішні інтеграції:
   - `PaymentGateway` - зовнішній платіжний шлюз для проведення транзакцій по штрафах.
   - `EmailService` - зовнішній поштовий сервіс для відправки листів-підтверджень та квитанцій.

## Provided/Required інтерфейси
- `IReturnAPI`: надається (`provided`) компонентом `ReturnController`, використовується (`required`) компонентом `LibraryWebUI`.
- `ILoanService`: надається `LoanService`, використовується `ReturnController`.
- `ILoanRepository`: надається `LoanRepository`, використовується `LoanService`.
- `IBookRepository`: надається `BookRepository`, використовується `LoanService`.
- `IReaderRepository`: надається `ReaderRepository`, використовується `LoanService`.
- `IDataSource`: надається `LibraryDB`, використовується репозиторіями `LoanRepository`, `BookRepository` та `ReaderRepository`.
- `IPaymentGateway`: надається зовнішнім `PaymentGateway`, використовується `LoanService` (синхронний виклик із повторними спробами).
- `IEmailService`: надається зовнішнім `EmailService`, використовується `LoanService` (асинхронне надсилання повідомлення).

## Критерії прийняття
1. Одна декларативна компонентна діаграма у синтаксисі Mermaid (`flowchart`) у файлі `Lab5/diagram.md`.
2. Чітко відображена межа системи `LibrarySystem`, розбиття на архітектурні шари (UI, API, сервіси, Data Access, БД) та зовнішні сервіси поза межею системи.
3. Для кожної взаємодії явно показані provided та required інтерфейси, а напрямки залежностей не мають циклів.
4. Інкапсуляція логіки в `ILoanService`: інтерфейс сервісу має містити лише публічні точки входу `processReturn()` та `processLostBook()` без виносу внутрішньої перевірки `checkLoanStatus()`, що відповідає межам відповідальності з Лаб 3.
5. Точна відповідність сигнатур методів до Лаб 3: `IReturnAPI` містить `initiateReturn()` та `reportLostBook()`; `ILoanRepository` містить `getActiveLoan()`, `saveCalculatedFine()` та `closeLoan()`; `IBookRepository` містить `updateBookStatus()`; `IReaderRepository` містить `getReaderEmail()`; `IPaymentGateway` містить `processPayment()`; `IEmailService` містить `sendConfirmation()`.
6. Деталізація даних і політики викликів: у вузлі `LibraryDB` явно відобразити ключові поля та статуси сутностей із Лаб 1 і Лаб 4 (`return_date`, `fine_amount`, `AVAILABLE`, `LOANED`, `LOST`), а на залежності до `IPaymentGateway` вказати обмеження повторів (`sync, max 3 retries on timeout`).