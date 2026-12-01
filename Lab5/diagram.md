# Компонентна діаграма архітектури — Library-system

## Легенда умовних позначень

* **`subgraph LibrarySystem`** — межа бібліотечної системи та її внутрішні архітектурні шари (`UI`, `API / Backend`, `Service`, `Data Access`, `Database`).
* **Зовнішні вузли** — актор `Reader` та незалежні зовнішні сервіси (`PaymentGateway`, `EmailService`), розташовані поза межею `LibrarySystem`.
* **`([Interface])`** — вузол інтерфейсу з ключовими методами, розміщений усередині шару або блоку компонента-постачальника.
* **`Component ---o Interface`** — *Provided interface* (компонент реалізує та надає зазначений інтерфейс).
* **`Consumer -.-> Interface`** — *Required interface* (компонент-споживач залежить від інтерфейсу та викликає його операції).

## Діаграма компонентів

```mermaid
flowchart TD
    %% Стилі елементів
    classDef actorStyle fill:#f8fafc,stroke:#475569,stroke-width:1.5px,color:#0f172a
    classDef compStyle fill:#eff6ff,stroke:#2563eb,stroke-width:1.5px,color:#1e3a8a
    classDef ifaceStyle fill:#fefce8,stroke:#ca8a04,stroke-width:1.5px,color:#713f12
    classDef dbStyle fill:#ecfdf5,stroke:#059669,stroke-width:1.5px,color:#064e3b
    classDef extStyle fill:#fdf2f8,stroke:#db2777,stroke-width:1.5px,color:#831843

    %% Зовнішній користувач
    Reader(["«actor»<br/><b>Reader</b>"]):::actorStyle

    %% Межа бібліотечної системи
    subgraph LibrarySystem ["«system» LibrarySystem"]
        direction TB

        subgraph UILayer ["UI Layer"]
            direction TB
            LibraryWebUI["«component»<br/><b>LibraryWebUI</b><br/><i>UC_Return UI</i>"]:::compStyle
        end

        subgraph APILayer ["API / Backend Layer"]
            direction TB
            IReturnAPI(["«interface»<br/><b>IReturnAPI</b><br/>+ initiateReturn()<br/>+ reportLostBook()"]):::ifaceStyle
            ReturnController["«component»<br/><b>ReturnController</b>"]:::compStyle
            ReturnController ---o IReturnAPI
        end

        subgraph ServiceLayer ["Service Layer"]
            direction TB
            ILoanService(["«interface»<br/><b>ILoanService</b><br/>+ processReturn()<br/>+ processLostBook()"]):::ifaceStyle
            LoanService["«component»<br/><b>LoanService</b><br/><i>UC_CheckLoanStatus, UC_PayFine,<br/>UC_SendNotification</i>"]:::compStyle
            LoanService ---o ILoanService
        end

        subgraph DataAccessLayer ["Data Access Layer"]
            direction TB
            ILoanRepository(["«interface»<br/><b>ILoanRepository</b><br/>+ getActiveLoan()<br/>+ saveCalculatedFine()<br/>+ closeLoan()"]):::ifaceStyle
            IBookRepository(["«interface»<br/><b>IBookRepository</b><br/>+ updateBookStatus()"]):::ifaceStyle
            IReaderRepository(["«interface»<br/><b>IReaderRepository</b><br/>+ getReaderEmail()"]):::ifaceStyle

            LoanRepository["«component»<br/><b>LoanRepository</b>"]:::compStyle
            BookRepository["«component»<br/><b>BookRepository</b>"]:::compStyle
            ReaderRepository["«component»<br/><b>ReaderRepository</b>"]:::compStyle

            LoanRepository ---o ILoanRepository
            BookRepository ---o IBookRepository
            ReaderRepository ---o IReaderRepository
        end

        subgraph DatabaseLayer ["Database Layer"]
            direction TB
            IDataSource(["«interface»<br/><b>IDataSource</b><br/>+ executeQuery()<br/>+ executeUpdate()"]):::ifaceStyle
            LibraryDB[("«database»<br/><b>LibraryDB</b><br/>Tables: Reader, Book, Loan<br/>Loan: return_date, fine_amount<br/>Book status: AVAILABLE, LOANED, LOST")]:::dbStyle
            LibraryDB ---o IDataSource
        end
    end

    %% Зовнішні інтеграції поза межами системи
    subgraph PaymentGatewayBlock ["«external» PaymentGateway"]
        direction TB
        IPaymentGateway(["«interface»<br/><b>IPaymentGateway</b><br/>+ processPayment()"]):::ifaceStyle
        PaymentGateway["«external system»<br/><b>PaymentGateway</b>"]:::extStyle
        PaymentGateway ---o IPaymentGateway
    end

    subgraph EmailServiceBlock ["«external» EmailService"]
        direction TB
        IEmailService(["«interface»<br/><b>IEmailService</b><br/>+ sendConfirmation()"]):::ifaceStyle
        EmailService["«external system»<br/><b>EmailService</b>"]:::extStyle
        EmailService ---o IEmailService
    end

    %% Взаємодії (Required залежності)
    Reader -->|HTTP / Browser| LibraryWebUI
    LibraryWebUI -.-> IReturnAPI
    ReturnController -.-> ILoanService

    LoanService -.-> ILoanRepository
    LoanService -.-> IBookRepository
    LoanService -.-> IReaderRepository

    LoanRepository -.-> IDataSource
    BookRepository -.-> IDataSource
    ReaderRepository -.-> IDataSource

    LoanService -.->|"«sync, max 3 retries on timeout»"| IPaymentGateway
    LoanService -.->|"«async»"| IEmailService
```