# SQL Injection — UNION Attack: Retrieving Multiple Values in a Single Column

## 1. Lab Information

- **Platform:** PortSwigger Web Security Academy
- **Category:** SQL Injection
- **Lab:** SQL injection UNION attack, retrieving multiple values in a single column
- **Difficulty:** Practitioner
- **Status:** Completed

**Lab URL:** https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-multiple-values-in-single-column

## 2. Overview

This lab demonstrates how multiple database values can be retrieved through a single text-compatible column using SQL string concatenation.

The objective was to retrieve usernames and passwords from the `users` table, combine both values into a single output column, and use the extracted administrator credentials to authenticate successfully.

## 3. Objective

- Identify the SQL injection vulnerability.
- Determine the number of columns returned by the original query.
- Identify a column that accepts string data.
- Use SQL string concatenation to combine multiple database values.
- Retrieve usernames and passwords from the `users` table.
- Authenticate using the administrator credentials.

## 4. Scope

Testing was performed exclusively against the intentionally vulnerable PortSwigger Web Security Academy lab environment.

## 5. Tools Used

- Burp Suite Community Edition
- Burp Proxy
- Burp Repeater
- Web Browser

## 6. Methodology

### 6.1 Initial Request and SQL Injection Verification

I intercepted the product category request using Burp Suite and sent it to Repeater.

First, I appended a single quote (`'`) to the input parameter. The application returned an HTTP 500 Internal Server Error.

Next, I tested a SQL comment sequence (`'--`). The application returned HTTP 200 OK.

These responses provided initial indications that the input was affecting SQL query processing.

### 6.2 Determining the Number of Columns

I used UNION SELECT statements with an increasing number of NULL values to determine how many columns were returned by the original query.

**Test 1 — One NULL value**

```sql
' UNION SELECT NULL--
```

**Response:** HTTP 500 Internal Server Error.

![One NULL value test](evidence/3.png)

**Test 2 — Two NULL values**

```sql
' UNION SELECT NULL, NULL--
```

**Response:** HTTP 200 OK.

![Two NULL values test](evidence/4.png)

The successful response with two NULL values indicated that the original query returned two columns.

### 6.3 Identifying the Text-Compatible Column

Next, I tested string values in the UNION SELECT statement to identify which column accepted text.

**Test 1 — String in the first column**

```sql
' UNION SELECT 'a',NULL--
```

**Response:** HTTP 500 Internal Server Error.

**Test 2 — String in the second column**

```sql
' UNION SELECT NULL,'a'--
```

**Response:** HTTP 200 OK.

The results indicated that the second column was text-compatible.

### 6.4 Retrieving Multiple Values Using String Concatenation

Since the objective was to retrieve both usernames and passwords through a single column, I used SQL string concatenation.

**Successful payload:**

```sql
' UNION SELECT NULL, username ||'~'|| password FROM users--
```

In this payload:

- `username` retrieves the username field.
- `password` retrieves the password field.
- `||` is the SQL string concatenation operator.
- `'~'` is the separator placed between the username and password.
- `FROM users` retrieves the values from the `users` table.

The application returned HTTP 200 OK.

### 6.5 Retrieving Credentials

I inspected the rendered response in Burp Repeater and observed multiple usernames and their corresponding passwords.

The retrieved information included the administrator account credentials.

I copied the administrator password for the authentication test.

### 6.6 Administrator Authentication

I opened the application's login page and entered the retrieved administrator username and password.

Authentication was successful, and the PortSwigger congratulations message confirmed that the lab had been completed.

## 7. Findings

| Finding | Result |
|---|---|
| Vulnerability | SQL Injection |
| Attack technique | UNION-based SQL Injection |
| Number of columns | 2 |
| Text-compatible column | Second column |
| Database table | `users` |
| Extracted fields | Username and password |
| Concatenation operator | `||` |
| Separator | `~~` |
| Authentication | Administrator login successful |
| Lab status | Completed |

## 8. Evidence

The following screenshots document the complete testing and exploitation process.

### 8.1 Initial Request

**Screenshot 0 — Initial intercepted request**

![Initial intercepted request](evidence/0.png)

### 8.2 SQL Injection Verification

**Screenshot 1 — Single quote test resulting in HTTP 500**

![Single quote test](evidence/1.png)

**Screenshot 2 — SQL comment test resulting in HTTP 200**

![SQL comment test](evidence/2.png)

### 8.3 Determining the Number of Columns

**Screenshot 3 — First UNION NULL test**

![First UNION NULL test](evidence/3.png)

**Screenshot 4 — Second UNION NULL test**

![Second UNION NULL test](evidence/4.png)

### 8.4 Identifying the Text-Compatible Column

**Screenshot 5 — First string test resulting in HTTP 500**

![First string test](evidence/5.png)

**Screenshot 6 — Second string test resulting in HTTP 200**

![Second string test](evidence/6.png)

### 8.5 Retrieving Multiple Values

**Screenshot 7 — UNION-based query using string concatenation**

![String concatenation payload](evidence/7.png)

**Screenshot 8 — Retrieved usernames and passwords in the rendered response**

![Retrieved credentials](evidence/8.png)

### 8.6 Administrator Authentication

**Screenshot 9 — Administrator login using retrieved credentials**

![Administrator login](evidence/9.png)

**Screenshot 10 — Successful administrator login and lab completion**

![Lab completion confirmation](evidence/10.png)

## 9. Impact

In a real-world application, a UNION-based SQL injection vulnerability could allow an attacker to extract sensitive information from database tables.

String concatenation can help an attacker retrieve multiple fields through a single text-compatible column.

Exposed credentials could lead to unauthorized account access, including administrator-level access, depending on the application's authentication controls.

## 10. Remediation

- Use parameterized queries and prepared statements.
- Avoid dynamically constructing SQL queries using untrusted user input.
- Apply appropriate input validation.
- Follow the principle of least privilege for database accounts.
- Store passwords using secure, salted password hashing algorithms.
- Handle database errors securely without exposing internal details.

## 11. References

- [PortSwigger — SQL Injection](https://portswigger.net/web-security/sql-injection)
- [PortSwigger — UNION Attacks](https://portswigger.net/web-security/sql-injection/union-attacks)
- [PortSwigger — Retrieving Multiple Values in a Single Column](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-multiple-values-in-single-column)

## 12. Key Learnings

- Identifying potential SQL injection vulnerabilities.
- Determining the number of columns using UNION SELECT.
- Identifying text-compatible columns.
- Understanding SQL string concatenation using `||`.
- Using a separator to distinguish concatenated database values.
- Retrieving multiple fields from a database through one output column.
- Understanding the security impact of exposed credentials.

**Disclaimer:** All testing was performed in PortSwigger Web Security Academy's authorized lab environment for educational purposes.
