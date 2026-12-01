# Промт 2

Онови файл diagram.md на основі уточнених критеріїв прийняття (пункти 4-6) у файлі spec.md. Після перевірки першої версії діаграми та звірки з Лаб 1-4 потрібно внести такі зміни:
1. У інтерфейсі ILoanService залиш тільки публічні методи processReturn() та processLostBook() і прибери checkLoanStatus(), оскільки перевірка дати інкапсульована всередині сервісу (пункт 4 spec.md).
2. Приведи назви методів у репозиторіях та зовнішніх сервісах у точну відповідність до Sequence-діаграм із Лаб 3 (пункт 5 spec.md):
   - у ILoanRepository заміни findActiveLoan() та applyFine() на getActiveLoan() та saveCalculatedFine() (залишивши closeLoan());
   - у IBookRepository прибери getBookStatus(), залиш тільки updateBookStatus();
   - у IPaymentGateway заміни chargeFine() на processPayment();
   - у IEmailService об'єднай sendReceipt() та sendConfirmation() в один метод sendConfirmation().
3. У вузлі LibraryDB додай ключові атрибути та статуси сутностей із Лаб 1 і Лаб 4 (return_date, fine_amount, статуси Book: AVAILABLE, LOANED, LOST), а підпис залежності від LoanService до IPaymentGateway уточни до "«sync, max 3 retries on timeout»" (пункт 6 spec.md).