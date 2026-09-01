Built with Java + JDBC, connecting to a MySQL database (banking_system) \n
Clean OOP structure — separate classes for User (register/login), Accounts (account creation, account number generation), and AccountManager (credit, debit, transfer, balance check)
Uses PreparedStatements throughout — prevents SQL injection
Implements transaction management (setAutoCommit(false), commit(), rollback()) for money transfers — proper ACID handling so a transfer can't leave one account debited without the other being credited
Security PIN verification before every transaction
Auto-generates unique account numbers based on the last record in the DB
Console-based UI with a menu-driven flow (Register → Login → Open Account → Debit/Credit/Transfer/Check Balance)
