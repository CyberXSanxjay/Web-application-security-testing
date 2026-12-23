# SQL Injection – Listing Database Contents on Oracle

## Lab Information

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Vulnerability | SQL Injection |
| Lab | Listing the Database Contents on Oracle |
| Difficulty | Practitioner |
| Status | Completed |
| Database | Oracle |
| Testing Tool | Burp Suite Community Edition |
| Technique | UNION-based SQL Injection |

**Official Lab:**  
https://portswigger.net/web-security/sql-injection/examining-the-database/lab-listing-database-contents-oracle

---

## 1. Objective

The objective of this lab was to exploit a SQL injection vulnerability in the application's category filter parameter to enumerate the Oracle database structure and retrieve sensitive information.

The main objectives were:

- Identify the SQL injection vulnerability.
- Determine the number of columns returned by the original query.
- Identify columns that accept string values.
- Enumerate database tables using Oracle system views.
- Identify column names from the discovered table.
- Retrieve administrator credentials.
- Authenticate using the extracted credentials and complete the lab.

---

## 2. Methodology and Exploitation

### Step 1: Initial Request

I opened the lab and selected the Accessories category.

I intercepted the HTTP request using Burp Suite Proxy and sent it to Burp Repeater for further testing.

**Evidence:**

![Initial Request](evidence/0.png)

### Step 2: Testing for SQL Injection

I inserted a single quotation mark into the vulnerable `category` parameter to check whether the application was vulnerable to SQL injection.

**Payload:**

```sql
'
```

**Result:** HTTP 500 Internal Server Error.

The error indicated that the input was affecting the backend SQL query.

**Evidence:**

![Single Quote SQL Injection Test](evidence/1.png)

### Step 3: Testing SQL Comment Syntax

After generating the error, I used the SQL comment sequence to comment out the remaining portion of the original SQL query.

**Payload:**

```sql
'--
```

**Result:** HTTP 200 OK.

The application returned a successful response after using the comment syntax. This provided further evidence of a SQL injection vulnerability.

At this stage, the vulnerability was identified, but successful data extraction had not yet been established.

**Evidence:**

![SQL Comment Test](evidence/2.png)

### Step 4: Determining the Number of Columns

I used a UNION-based SQL injection technique to determine the number of columns returned by the original SQL query.

Since the backend database was Oracle, I used the `DUAL` table. Oracle requires a `FROM` clause for a SELECT statement, and `DUAL` provides a convenient single-row table for such expressions.

First, I tested with one NULL value.

**Payload:**

```sql
' UNION SELECT NULL FROM dual--
```

**Result:** HTTP 500 Internal Server Error.

Next, I increased the number of NULL values to two.

**Payload:**

```sql
' UNION SELECT NULL, NULL FROM dual--
```

**Result:** HTTP 200 OK.

This confirmed that the original query returned two columns.

**Evidence:**

![One NULL Column Test](evidence/3.png)

![Two NULL Columns Test](evidence/4.png)

### Step 5: Identifying String-Compatible Columns

After determining that the query returned two columns, I tested whether the columns accepted string values.

First, I tested the first column with a string value.

**Payload:**

```sql
' UNION SELECT 'a', NULL FROM dual--
```

**Result:** HTTP 200 OK.

Next, I tested both columns with string values.

**Payload:**

```sql
' UNION SELECT 'a', 'a' FROM dual--
```

**Result:** HTTP 200 OK.

Both tests were successful, indicating that both columns were compatible with string values.

**Evidence:**

![First Column String Test](evidence/5.png)

![Both Columns String Test](evidence/6.png)

### Step 6: Enumerating Database Tables

After identifying the number of columns and confirming string compatibility, I proceeded with database enumeration.

I queried the Oracle `ALL_TABLES` system view to retrieve table names accessible to the current database user.

**Payload as recorded during testing:**

```sql
' UNION SELECT table_name, NULL FROM all_tables--
```

The response revealed the following table name:

```text
USERS_TQKNJL
```

**Evidence:**

![Database Table Enumeration](evidence/7.png)

### Step 7: Enumerating Column Names

After discovering the `USERS_TQKNJL` table, I queried the Oracle `ALL_TAB_COLUMNS` system view to identify the columns belonging to that table.

**Payload:**

```sql
' UNION SELECT column_name, NULL FROM all_tab_columns WHERE table_name='USERS_TQKNJL' --
```

The response revealed the following column names:

```text
USERNAME_BKWQBN
PASSWORD_AJOFHN
```

These columns contained username and password information.

**Evidence:**

![Database Column Enumeration](evidence/8.png)

### Step 8: Extracting Administrator Credentials

After identifying the table and its columns, I constructed a UNION query to retrieve the stored usernames and passwords.

**Payload:**

```sql
' UNION SELECT USERNAME_BKWQBN, PASSWORD_AJOFHN FROM USERS_TQKNJL --
```

The response revealed administrator credentials.

```text
Username: administrator
Password: iiidrfneszhgkzn5pdgu
```

**Evidence:**

![Extracted Administrator Credentials](evidence/9.png)

### Step 9: Administrator Authentication

I opened the application's login page and entered the extracted administrator credentials.

The application successfully authenticated me and provided access to the administrator account.

**Evidence:**

![Administrator Login](evidence/10.png)

### Step 10: Lab Completion

After successfully accessing the administrator account, the PortSwigger lab displayed the congratulations message confirming successful completion.

**Evidence:**

![Lab Completion](evidence/11.png)

---

## 3. Findings

| Finding | Result |
|---|---|
| SQL injection | Confirmed |
| Database type | Oracle |
| Number of columns | 2 |
| String-compatible columns | Both columns |
| Database table | `USERS_TQKNJL` |
| Username column | `USERNAME_BKWQBN` |
| Password column | `PASSWORD_AJOFHN` |
| Administrator credentials | Successfully extracted |
| Administrator authentication | Successful |
| Lab status | Completed |

---

## 4. Security Impact

Successful exploitation of this vulnerability could allow an attacker to:

- Enumerate database tables and their structure.
- Access sensitive information stored in database tables.
- Extract usernames and password data.
- Compromise user accounts using retrieved credentials.
- Gain unauthorized access to privileged accounts, including administrator accounts.

The successful extraction and use of administrator credentials demonstrates a serious impact on application confidentiality and account security.

---

## 5. Remediation

The following security measures can help prevent SQL injection vulnerabilities:

1. **Use parameterized queries:** Use prepared statements and bind variables instead of dynamically constructing SQL queries with user-controlled input.
2. **Validate user input:** Apply appropriate input validation and allowlist-based validation where possible.
3. **Apply least privilege:** Restrict database account permissions to only the operations required by the application.
4. **Protect credentials:** Store passwords using strong salted password-hashing algorithms such as Argon2id or bcrypt.
5. **Handle errors securely:** Avoid exposing database errors and internal implementation details to users.
6. **Perform regular security assessments:** Test applications for SQL injection and other security weaknesses.

---

## 6. Key Learning Outcomes

Through this lab, I practised:

- Identifying SQL injection vulnerabilities.
- Using UNION-based SQL injection.
- Determining the number of columns in a SQL query.
- Identifying string-compatible columns.
- Understanding Oracle's `DUAL` table.
- Enumerating database tables using `ALL_TABLES`.
- Enumerating database columns using `ALL_TAB_COLUMNS`.
- Extracting sensitive information from database tables.
- Understanding the security impact of database information disclosure.

---

## 7. Tools Used

- Burp Suite Community Edition
- Burp Proxy
- Burp Repeater
- PortSwigger Web Security Academy

---

## 8. References

- [PortSwigger – SQL Injection](https://portswigger.net/web-security/sql-injection)
- [PortSwigger – UNION Attacks](https://portswigger.net/web-security/sql-injection/union-attacks)
- [Oracle – Database Reference](https://docs.oracle.com/en/database/oracle/oracle-database/)
- [OWASP – SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

---

**Disclaimer:** This assessment was performed against an intentionally vulnerable PortSwigger Web Security Academy lab for educational purposes. No unauthorized systems were tested.
