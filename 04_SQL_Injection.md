# Q4. SQL Injection (In-band, Blind, Time-based)

SQL Injection occurs when untrusted user input is concatenated directly into a SQL query, allowing an attacker to alter the query's logic.

## 1. In-band SQL Injection (classic)

The attacker uses the same channel to inject the payload and retrieve results (e.g., the result is shown directly on the page).

**Payload examples (used in this lab, DVWA Low level):**
```
1' OR '1'='1
%' or '0'='0
```
These bypass the intended "return one user" logic and return every row in the `users` table.

**Union-based example (retrieve data from other tables):**
```
1' UNION SELECT user, password FROM users -- -
```

## 2. Blind SQL Injection (Boolean-based)

The application does not show query output or errors directly, but its behavior (page content, true/false response) changes based on whether the injected condition is true or false.

**Payload examples:**
```
1' AND '1'='1     -- returns normal page (true)
1' AND '1'='2     -- returns different/empty page (false)
```
By asking a series of true/false questions (e.g., about a character of the admin password), the attacker reconstructs data one bit at a time.

## 3. Time-based Blind SQL Injection

Used when there is no visible difference in output at all — the attacker infers truth based on how long the server takes to respond.

**Payload examples:**
```
1' AND IF(1=1, SLEEP(5), 0) -- -
1' AND SLEEP(5)-- -
```
If the response is delayed ~5 seconds, the condition was true. If it returns immediately, it was false. This is slow but works even against fully blind applications.

## Prevention: Prepared Statements (Parameterized Queries)

Prepared statements separate SQL code from data. The database engine compiles the query structure first, and user input is then bound as a parameter — it can never be interpreted as SQL syntax.

**Vulnerable (PHP/MySQLi) example:**
```php
$query = "SELECT * FROM users WHERE id = '" . $_GET['id'] . "'";
```

**Fixed with prepared statement:**
```php
$stmt = $mysqli->prepare("SELECT * FROM users WHERE id = ?");
$stmt->bind_param("s", $_GET['id']);
$stmt->execute();
```

## Additional Defenses

- Use ORM frameworks (Hibernate, Sequelize, Eloquent) which parameterize by default.
- Apply least-privilege database accounts (the web app's DB user should not have admin rights).
- Validate and whitelist input format where possible (e.g., numeric IDs only).
- Use a Web Application Firewall (WAF) as a secondary layer, never as the only defense.
