# Activity Diagram — Наскрізний процес повернення книги (`UC_Return`)

## Опис діаграми
Діаграма моделює наскрізний бізнес-процес обробки повернення або втрати книги (`UC_Return`) із розподілом відповідальності між чотирма учасниками: `Reader`, `LibrarySystem`, `PaymentGateway` та `EmailService`.

### Умовні позначення на діаграмі
- **Зони відповідальності (`subgraph`)**: 4 вертикальні колонки для акторів та зовнішніх сервісів; дії всередині `LibrarySystem` марковані префіксами компонентів (`[ReturnController]`, `[LoanService]`, `[Repository]`).
- **Початковий та кінцеві стани**: заповнене коло `(( ))` позначає старт процесу, подвійні кола `((( )))` — завершення процесу (успішне, через помилку/відмову, а також завершення обробки листа в `EmailService`).
- **Валідація запиту**: на початку процесу перевіряється існування активної позики за `loanId`; якщо позику не знайдено, читач отримує помилку `404/400` і процес завершується.
- **Синхронний виклик (`PaymentGateway`)**: суцільна стрілка запиту (`-->`) із блокуючим очікуванням та зворотною пунктирною стрілкою відповіді (`-.->`), доповнена циклом повторних спроб при таймауті (`Спроба < 3`).
- **Асинхронний сигнал (`EmailService`)**: асиметричний вузол відправки сигналу (`>]`) та вихідна пунктирна стрілка (`-.->`) без зворотної відповіді, що дозволяє основному потоку продовжувати роботу без блокування.
- **Паралельне виконання (`Fork` / `Join`)**: суцільні чорні смуги синхронізації (ширина задана нерозривними пробілами `&nbsp;`) для паралельного оновлення стану бази даних та відправки сповіщення читачу; у гілці сповіщення `Reader.email` спочатку отримується з репозиторію за `reader_id`.

## Діаграма активності (Mermaid `flowchart TD`)

```mermaid
flowchart TD
    %% Стилі елементів UML Activity Diagram
    classDef startNode fill:#111827,stroke:#111827,color:#ffffff;
    classDef endSuccess fill:#065f46,stroke:#064e3b,stroke-width:3px,color:#ffffff;
    classDef endError fill:#991b1b,stroke:#7f1d1d,stroke-width:3px,color:#ffffff;
    classDef syncBar fill:#000000,stroke:#000000,color:#000000;
    classDef decisionNode fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#111827;
    classDef asyncSignal fill:#e0f2fe,stroke:#0284c7,stroke-width:1.5px,stroke-dasharray: 5 5,color:#0c4a6e;
    classDef systemAction fill:#f8fafc,stroke:#475569,stroke-width:1px,color:#0f172a;
    classDef externalAction fill:#f3e8ff,stroke:#7e22ce,stroke-width:1px,color:#3b0764;

    %% 1. Зона відповідальності Читача
    subgraph Reader ["Reader (Читач)"]
        direction TB
        start(( )):::startNode
        initReq["Ініціювати повернення або<br/>повідомити про втрату (loanId)"]:::systemAction
        recvNotFound["Отримати повідомлення:<br/>активну позику не знайдено"]:::systemAction
        endNotFound((( ))):::endError
        recvPayFail["Отримати повідомлення:<br/>помилка оплати, позика з боргом"]:::systemAction
        endPayFail((( ))):::endError
        recvSuccess["Отримати підтвердження<br/>успішного закриття позики"]:::systemAction
        endSuccess((( ))):::endSuccess
    end

    %% 2. Зона відповідальності Бібліотечної системи
    subgraph LibrarySystem ["LibrarySystem (Бібліотечна система)"]
        direction TB
        fetchLoan["[Repository] Отримати дані позики<br/>та книги за loanId"]:::systemAction
        isLoanValid{"Активну позику<br/>знайдено?"}:::decisionNode
        retNotFound["[ReturnController] Сформувати<br/>відповідь про помилку (404/400)"]:::systemAction

        isLost{"Книгу<br/>втрачено?"}:::decisionNode
        markLost["[LoanService] Встановити Book.status = LOST<br/>та нарахувати компенсацію 500.00 грн<br/>у Loan.fine_amount"]:::systemAction
        checkDueDate{"current_date <= планова<br/>дата повернення?"}:::decisionNode
        noFine["[LoanService] Встановити<br/>Loan.fine_amount = 0.00 грн"]:::systemAction
        calcOverdue["[LoanService] Розрахувати пеню:<br/>10.00 грн * overdue_days<br/>у Loan.fine_amount"]:::systemAction

        hasFine{"Loan.fine_amount<br/>> 0.00 грн?"}:::decisionNode
        initAttempt["[LoanService] Встановити лічильник<br/>спроб оплати: attempt = 1"]:::systemAction
        sendPayReq["[LoanService] Надіслати синхронний<br/>запит на оплату штрафу"]:::systemAction
        evalPayRes{"Результат<br/>запиту оплати?"}:::decisionNode
        checkRetry{"attempt < 3?"}:::decisionNode
        incAttempt["[LoanService] Збільшити лічильник:<br/>attempt = attempt + 1"]:::systemAction
        keepDebt["[Repository] Залишити позику відкритою<br/>із зафіксованим боргом"]:::systemAction
        retPayFail["[ReturnController] Сформувати<br/>повідомлення про помилку оплати"]:::systemAction

        %% Смуга розгалуження Fork (нерозривні пробіли, щоб смуга не стискалася)
        forkBar["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]:::syncBar

        %% Гілка А: оновлення БД
        closeLoanDb["[Repository] Записати фактичну дату<br/>закриття (Loan.return_date = currentDate)<br/>та оновити Book.status = AVAILABLE<br/>(якщо статус не LOST)"]:::systemAction

        %% Гілка Б: асинхронне сповіщення
        fetchEmail["[Repository] Отримати Reader.email<br/>за reader_id"]:::systemAction
        hasEmail{"Наявний<br/>Reader.email?"}:::decisionNode
        sendEmailSig>"[LoanService] Надіслати асинхронний<br/>сигнал на відправку чеку/листа"]:::asyncSignal

        %% Смуга сходження Join (нерозривні пробіли)
        joinBar["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]:::syncBar

        retSuccess["[ReturnController] Повернути фінальне<br/>підтвердження операції"]:::systemAction
    end

    %% 3. Зона відповідальності Платіжного шлюзу
    subgraph PaymentGateway ["PaymentGateway (Платіжний шлюз)"]
        direction TB
        pgProcess["Обробити платіжну транзакцію<br/>(очікування відповіді)"]:::externalAction
    end

    %% 4. Зона відповідальності Поштового сервісу
    subgraph EmailService ["EmailService (Поштовий сервіс)"]
        direction TB
        esProcess["Поставити лист у чергу та<br/>відправити на Reader.email"]:::externalAction
        esEnd((( ))):::endSuccess
    end

    %% Потоки керування та обмін повідомленнями
    start --> initReq
    initReq --> fetchLoan
    fetchLoan --> isLoanValid

    %% Валідація позики
    isLoanValid -- "Ні" --> retNotFound
    retNotFound --> recvNotFound
    recvNotFound --> endNotFound

    %% Розгалуження 1: втрата або перевірка строків
    isLoanValid -- "Так" --> isLost
    isLost -- "Так (втрачено)" --> markLost
    isLost -- "Ні (повернення)" --> checkDueDate
    checkDueDate -- "Так (вчасно)" --> noFine
    checkDueDate -- "Ні (прострочено)" --> calcOverdue

    markLost --> hasFine
    noFine --> hasFine
    calcOverdue --> hasFine

    %% Розгалуження 2: оплата штрафу із циклом retry
    hasFine -- "Так (> 0.00 грн)" --> initAttempt
    initAttempt --> sendPayReq
    sendPayReq -- "Синхронний запит (оплата)" --> pgProcess
    pgProcess -. "Відповідь: CONFIRMED / DECLINED / Timeout" .-> evalPayRes

    evalPayRes -- "Timeout" --> checkRetry
    checkRetry -- "Так (спроба < 3)" --> incAttempt
    incAttempt --> sendPayReq

    checkRetry -- "Ні (3 спроби вичерпано)" --> keepDebt
    evalPayRes -- "DECLINED" --> keepDebt
    keepDebt --> retPayFail
    retPayFail --> recvPayFail
    recvPayFail --> endPayFail

    %% Перехід до паралельної секції Fork / Join
    hasFine -- "Ні (0.00 грн)" --> forkBar
    evalPayRes -- "CONFIRMED" --> forkBar

    %% Паралельна гілка А
    forkBar --> closeLoanDb
    closeLoanDb --> joinBar

    %% Паралельна гілка Б
    forkBar --> fetchEmail
    fetchEmail --> hasEmail
    hasEmail -- "Так" --> sendEmailSig
    sendEmailSig -. "Асинхронний сигнал (без очікування)" .-> esProcess
    sendEmailSig --> joinBar
    hasEmail -- "Ні (email відсутній)" --> joinBar

    %% Завершення обробки сигналу в EmailService
    esProcess --> esEnd

    %% Завершення після Join
    joinBar --> retSuccess
    retSuccess --> recvSuccess
    recvSuccess --> endSuccess
```
