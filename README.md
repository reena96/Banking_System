# Banking System

A web banking app for a fictional bank, **Bank of Hyderabad (BOH)**. Customers open an account, log in, make deposits and withdrawals, and close their account. The front end is HTML with **Bootstrap 3**. The back end is **Java servlets** writing to a **MySQL** database.

Built in 2016 as a college web technologies project. **It's a work in progress:** the four pages and the database design are done, but only the Open Account servlet is written. See [Project status](#project-status).

## System design

```mermaid
flowchart LR
    Browser[Web browser]
    subgraph pages [HTML pages with Bootstrap]
        Home[home.html - login]
        Open[open_account.html]
        Txn[transaction.html]
        Close[close_account.html]
    end
    subgraph servlets [Java servlets]
        LoginS[Login - not written]
        OpenS[OpenAccount]
        TxnS[Transaction - unfinished]
        CloseS[CloseAccount - not written]
    end
    DB[(MySQL database bank)]
    Browser --> pages
    Home -->|GET| LoginS
    Open -->|POST| OpenS
    Txn -->|GET| TxnS
    Close -->|GET| CloseS
    OpenS -->|insert| DB
    TxnS -.->|planned insert and balance update| DB
    CloseS -.->|planned delete with cascade| DB
    LoginS -.->|planned lookup| DB
```

- **Pages.** All four pages share a navigation bar. `home.html` has the login form, and each of the other pages has a form that submits to a servlet of the same name.
- **Servlets.** Each servlet connects with JDBC to the `bank` database on `localhost:3306` and runs an SQL statement built from the form fields.
- **Database.** `bank/bank-table.txt` holds the planned schema and the rules the app should follow.

## How it works

The planned rules, from `bank-table.txt`:

1. Opening an account also registers the customer with a username and password, and the bank generates the account number.
2. Customers must log in before they can make transactions or close an account. Those pages should be locked until then.
3. A transaction adds a row to `transaction` and updates the account balance.
4. Closing an account deletes the customer, and the database cascades the delete to their accounts and transactions.

```mermaid
erDiagram
    CUSTOMER ||--o{ ACCOUNT : owns
    CUSTOMER ||--o{ TRANSACTION : makes
    ACCOUNT ||--o{ TRANSACTION : records
    CUSTOMER {
        int cid PK
        string pname
        date dob
        string gender
        string email
        int mobile
        string current_address
        string username
        string password
    }
    ACCOUNT {
        string account_number PK
        string individual_joint
        string account_type
        double bal
        string cid FK
    }
    TRANSACTION {
        string transaction_no PK
        string transaction_type
        int amount
        int pan_number
        date transaction_date
        string cid FK
        int acno FK
    }
```

The design includes these checks:
- An account is **Individual** or **Joint**. A joint account can list up to four customers (`cid` to `cid4`).
- The account type is **Current**, **Savings**, **Recurring Deposit** or **Fixed Deposit**.
- A transaction is a **Deposit** or a **Withdrawal**, and each one must be under 25,000.

### Mockups

Page designs made before building the site, in `bank/bank-helper/banking_sample/banking_sample/`:

| Home | Open account | Transactions | Close account |
|---|---|---|---|
| ![Home page mockup](bank/bank-helper/banking_sample/banking_sample/homepage.png) | ![Open account mockup](bank/bank-helper/banking_sample/banking_sample/accountpage.png) | ![Transactions mockup](bank/bank-helper/banking_sample/banking_sample/transactions.png) | ![Close account mockup](bank/bank-helper/banking_sample/banking_sample/closeaccount.png) |

The `.ep` files next to them are the editable mockups, made with [Pencil](https://pencil.evolus.vn/).

## Project status

| Part | Status |
|---|---|
| `home.html`, `open_account.html`, `transaction.html`, `close_account.html` | Done |
| Database design (`bank-table.txt`) | Done, as notes. The SQL needs fixes before it runs (see below). |
| `OpenAccount.java` | Written. It inserts the form into the `account` table, but its columns don't match the planned `account` and `customer` tables yet. It handles only GET requests, while `open_account.html` sends a POST, so submitting the form returns "405 Method Not Allowed" until one of them changes. |
| `Transaction.java` | Unfinished. It's a copy of `OpenAccount` that hasn't been changed yet, so it doesn't compile. |
| Login and CloseAccount servlets | Not written |
| `WEB-INF/web.xml` | Not written, so the servlets have no URL mappings yet |
| `bank-helper/` | Reference material: a sample JDBC servlet (`DatabaseAccess.java`), form experiments and the mockups |

## Files

| Path | What it is |
|---|---|
| `bank/home.html` | Home page with the login form |
| `bank/open_account.html` | Account opening form: individual or joint, account type, personal details, username and password |
| `bank/transaction.html` | Deposit or withdrawal form: account number, amount, PAN number and mobile number |
| `bank/close_account.html` | Close account form |
| `bank/OpenAccount.java` | Servlet that saves a new account |
| `bank/Transaction.java` | Unfinished transaction servlet |
| `bank/bank-table.txt` | Planned MySQL schema and business rules |
| `bank/bank-helper/` | Sample code, form experiments and page mockups |

## Building and running

### View the pages

The pages work on their own. Clone the repo and open `bank/home.html` in a browser:

```bash
git clone https://github.com/reena96/Banking_System.git
```

The pages load Bootstrap from a CDN, so you need an internet connection for them to look right.

### Run the back end

The back end isn't complete. To run what's there:

1. Install **Java 8** or later, **MySQL 5.7** (or MariaDB) and a servlet container that uses `javax.servlet`, such as **Apache Tomcat 9**. Tomcat 10 and later use `jakarta.servlet` instead.
2. Create the database. The servlet connects as user `root` with password `system`:
   ```sql
   CREATE DATABASE bank;
   ```
   Then create the tables from `bank/bank-table.txt`. Fix these first:
   - `account` uses `primary key(acno)`, but the column is `account_number`.
   - `bal double(20)` needs a scale, such as `double(20,2)`.
   - MySQL 5.7 ignores `CHECK` constraints and doesn't accept `SYSDATE` inside them. Remove them or move the checks into the servlets.
3. Create a web app folder in Tomcat's `webapps` folder, for example `webapps/bank`, and copy the `.html` files into it.
4. Compile `OpenAccount.java` against Tomcat's `servlet-api.jar` and put the class in `webapps/bank/WEB-INF/classes`. Put the MySQL JDBC driver jar in `webapps/bank/WEB-INF/lib`.
   ```bash
   javac -cp $CATALINA_HOME/lib/servlet-api.jar -d webapps/bank/WEB-INF/classes bank/OpenAccount.java
   ```
5. Write `webapps/bank/WEB-INF/web.xml` that maps the `OpenAccount` servlet to `/OpenAccount`.
6. Start Tomcat and open [http://localhost:8080/bank/open_account.html](http://localhost:8080/bank/open_account.html).

### Next steps

- Change `OpenAccount` to handle POST (rename `doGet` to `doPost`), match its insert to the `customer` and `account` tables, generate the account number, and use `PreparedStatement` instead of joining strings into SQL.
- Write the `Transaction`, `Login` and `CloseAccount` servlets and `web.xml`.
- Store hashed passwords instead of plain text.
