# SQL Injection — Querying the Database Type and Version on Oracle

## 1. Lab Information

- **Platform:** PortSwigger Web Security Academy
- **Category:** SQL Injection
- **Lab:** SQL injection attack, querying the database type and version on Oracle
- **Database:** Oracle
- **Status:** Completed

**Lab URL:** https://portswigger.net/web-security/sql-injection/blind/lab-sql-injection-querying-the-database-type-and-version-oracle

## 2. Overview

This lab demonstrates how SQL Injection can be used to identify the database management system and retrieve its version information.

The testing involved identifying the SQL injection vulnerability, determining the number of columns returned by the original query, identifying text-compatible columns, and querying Oracle's built-in version information.

## 3. Objective

- Identify the SQL injection vulnerability.
- Determine the number of columns in the original query.
- Identify columns that accept string values.
- Understand Oracle-specific UNION SELECT syntax.
- Retrieve database type and version information using Oracle's `v$version` view.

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

First, I appended a single quote (`'`) to the input parameter.

``` sql
'
```

The application returned an HTTP 500 Internal Server Error.

Next, I tested a SQL comment sequence (`'--`). The application returned HTTP 200 OK.

``` sql
'--
```

These responses provided initial indications that the input was affecting SQL query processing.

### 6.2 Understanding Oracle UNION SELECT Syntax

Initially, I attempted a UNION SELECT statement with a single NULL value.

**Test 1 — UNION SELECT with one NULL value**

```sql
' UNION SELECT NULL--
```

**Result:** HTTP 500 Internal Server Error.

I repeated this test three times and received the same error.

While researching Oracle UNION SELECT syntax, I learned that Oracle SELECT statements require a FROM clause. Oracle provides a built-in dummy table called `DUAL`, which can be used for this purpose.

I modified the query to include the DUAL table.

**Test 2 — UNION SELECT with one NULL value using DUAL**

```sql
' UNION SELECT NULL FROM DUAL--
```

**Result:** HTTP 500 Internal Server Error.

### 6.3 Determining the Number of Columns

Next, I tested a UNION SELECT statement containing two NULL values.

one-column query with DUAL still returned HTTP 500, while the two-column query returned HTTP 200. This suggests the column-count mismatch was the reason the one-column UNION failed; DUAL handles Oracle's FROM requirement.

**Test 3 — UNION SELECT with two NULL values**

```sql
' UNION SELECT NULL,NULL FROM DUAL--
```

**Result:** HTTP 200 OK.

The successful response indicated that the original query returned two columns.

### 6.4 Identifying Text-Compatible Columns

After identifying the number of columns, I tested whether both columns could accept string values.

**Test 1 — String in the first column**

```sql
' UNION SELECT 'a',NULL FROM DUAL--
```

**Result:** HTTP 200 OK.

**Test 2 — Strings in both columns**

```sql
' UNION SELECT 'a','a' FROM DUAL--
```

**Result:** HTTP 200 OK.

Both tests were successful, indicating that both columns accepted string values.

### 6.5 Retrieving the Oracle Database Version

After identifying the text-compatible columns, I referred to the PortSwigger SQL Injection cheat sheet to identify an Oracle-specific query for retrieving database version information.

I used the following payload:

```sql
' UNION SELECT BANNER,NULL FROM v$version--
```

**Result:** HTTP 200 OK.

The application returned the following Oracle database version information:

**Retrieved Database Version:**

```text
Oracle Database 11g Express Edition Release 11.2.0.2.0 - 64bit Production
```

This confirmed that the target application was using Oracle Database 11g Express Edition, version 11.2.0.2.0 (64-bit).

The application response displayed Oracle database version information through the `BANNER` column of the `v$version` view.

### 6.6 Successful Lab Completion

After retrieving the database version, I captured the final application response showing the Oracle version information and the PortSwigger congratulations message.

This confirmed that the lab objective had been achieved.

## 7. Findings

| Finding | Result |
|---|---|
| Vulnerability | SQL Injection |
| Database management system | Oracle |
| Attack technique | UNION-based SQL Injection |
| Number of columns | 2 |
| First column | Accepts string data |
| Second column | Accepts string data |
| Oracle dummy table | `DUAL` |
| Version information source | `v$version` |
| Retrieved field | `BANNER` |
| Lab status | Completed |

## 8. Evidence

The following screenshots document the complete testing process.

### 8.1 Initial Request

**Screenshot 0 — Initial intercepted request**

![Initial request](evidence/0.png)

### 8.2 SQL Injection Verification

**Screenshot 1 — Single quote test resulting in HTTP 500**

``` sql
'
```

![Single quote test](evidence/1.png)

**Screenshot 2 — SQL comment test resulting in HTTP 200**

``` sql
'--
```

![SQL comment test](evidence/2.png)

### 8.3 Testing Oracle UNION SELECT Syntax

**Screenshot 3 — UNION SELECT with one NULL value and DUAL**

```sql
' UNION SELECT NULL FROM DUAL--
```

![One NULL with DUAL](evidence/3.png)

### 8.4 Determining the Number of Columns

**Screenshot 4 — UNION SELECT with two NULL values and DUAL**

```sql
' UNION SELECT NULL,NULL FROM DUAL--
```

![Two NULL values](evidence/4.png)

### 8.5 Identifying Text-Compatible Columns

**Screenshot 5 — Testing a string in the first column**

```sql
' UNION SELECT 'a',NULL FROM DUAL--
```

![First column string test](evidence/5.png)

**Screenshot 6 — Testing strings in both columns**

```sql
' UNION SELECT 'a','a' FROM DUAL--
```

![Both columns string test](evidence/6.png)

### 8.6 Retrieving Database Version

**Screenshot 7 — Oracle database version query**

```sql
' UNION SELECT BANNER,NULL FROM v$version--
```

![Oracle database version](evidence/7.png)

### 8.7 Lab Completion

**Screenshot 8 — Oracle version displayed and PortSwigger lab completed**

![Lab completion confirmation](evidence/8.png)

## 9. Impact

In a real-world application, SQL Injection may allow an attacker to retrieve sensitive database information, including database type, version, configuration details, and potentially application data.

Database version disclosure can help an attacker identify the underlying technology and research relevant vulnerabilities.

## 10. Remediation

- Use parameterized queries and prepared statements.
- Avoid dynamically constructing SQL statements using untrusted input.
- Apply appropriate input validation.
- Restrict database account privileges.
- Avoid exposing detailed database errors to users.
- Limit unnecessary access to database metadata and system views.
- Keep database software updated with security patches.

## 11. References

- [PortSwigger — SQL Injection](https://portswigger.net/web-security/sql-injection)
- [PortSwigger — SQL Injection Cheat Sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
- [PortSwigger — Querying Database Type and Version on Oracle](https://portswigger.net/web-security/sql-injection/blind/lab-sql-injection-querying-the-database-type-and-version-oracle)
- [Oracle — Database SQL Language Reference](https://docs.oracle.com/en/database/)

## 12. Key Learnings

- Identifying SQL Injection through input manipulation.
- Understanding Oracle-specific UNION SELECT syntax.
- Understanding the purpose of the Oracle `DUAL` table.
- Determining the number of columns returned by a query.
- Identifying text-compatible columns.
- Querying Oracle's `v$version` view.
- Retrieving database version information through SQL Injection.

**Disclaimer:** All testing was performed in PortSwigger Web Security Academy's authorized lab environment for educational purposes.
