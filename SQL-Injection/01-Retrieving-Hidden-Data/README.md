# SQL Injection — Retrieving Hidden Data

<p align="center">

  ![SQL Injection](https://img.shields.io/badge/Category-SQL%20Injection-red?style=for-the-badge)
  ![PortSwigger](https://img.shields.io/badge/Platform-PortSwigger-orange?style=for-the-badge)
  ![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</p>

## 1. Lab Information

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Lab Name | SQL injection vulnerability allowing retrieval of hidden data |
| Vulnerability | SQL Injection |
| Difficulty | Apprentice |
| Tool | Burp Suite Community Edition |
| Status | Completed |
| Environment | Authorized PortSwigger lab |

## 2. Overview

SQL Injection (SQLi) is a web application vulnerability that allow an attacker to interfere with the queries that an application makes to its database. This can can allow an attacker to retrieve a data
that they are not able to retrieve normally. 

In this lab, the objective was to identify and exploit a SQL Injection vulnerability in the product category filtering functionality to retrieve unreleased products.

## 3. Objective

- Identify the category parameter used by the application.
- Analyze HTTP requests and responses.
- Test the parameter for SQL Injection.
- Demonstrate retrieval of unreleased products.
- Understand the vulnerability and its remediation.

## 4. Scope

Testing was restricted to the assigned PortSwigger Web Security Academy lab.

No third-party or production systems were tested.

## 5. Tools Used

- Burp Suite Community Edition
- Burp Browser
- PortSwigger Web Security Academy
- Kali Linux

## 6. Reconnaissance and Enumeration

I accessed the shopping application and examined its product category filtering functionality.

When selecting a category, the application generated an HTTP request containing a category parameter.

**Identified parameter:** `category`

**Endpoint:** /filter?category=Corporate+gifts

The parameter was selected for further testing because it influenced which products were displayed.

## 7. Testing Methodology

### 7.1 Request Interception

Used Burp Suite Proxy to capture the HTTP request generated when selecting a product category.

The request was forwarded to Burp Repeater for manual testing.

### 7.2 Baseline Analysis

Sent the original request without modification and examined the server response.

Recorded the HTTP status code, response content, and displayed products.

### 7.3 Initial Input Testing

To perform an initial input validation test, I modified the category parameter by appending a single quotation mark (') to its original value.

Test input:
/filter?category=Corporate+gifts'

**Observed response:** 

The application returned an HTTP 500 Internal Server Error after receiving the modified request.

Analysis:

The change in application behavior indicates that the supplied input affected backend request processing.

This may indicate improper handling of user input or a possible SQL syntax error. However, the HTTP 500 response alone is not sufficient to confirm SQL Injection.

Further testing was required to validate the vulnerability and determine whether the application was interpreting user input as part of an SQL query.

### 7.4 SQL Injection Validation

After the initial input testing, I continued investigating the `category` parameter to determine whether the application was vulnerable to SQL Injection.

I modified the category parameter using a Boolean-based SQL injection payload.

**Testing payload:**

```sql
' OR 1=1--
```

**Testing methodology:**

1. Identified the `category` parameter in the HTTP request.
2. Modified its value using a SQL injection condition.
3. Sent the modified request through Burp Suite Repeater.
4. Examined the server response.
5. Compared the returned products with the original baseline response.

**Technical explanation:**

The payload introduces an `OR` condition that evaluates to TRUE because `1=1` is always true.

The SQL comment sequence (`--`) can neutralize the remaining portion of the original query, depending on the database syntax and query structure.

This can cause the application to return products beyond the originally selected category.

**Observed response:**

The application returned unreleased products that were not visible under normal category filtering.

**Validation result:**

The successful retrieval of unreleased products confirmed that the category parameter was vulnerable to SQL Injection in the authorized lab environment.

### 7.5 Successful Demonstration

After submitting the SQL Injection payload through Burp Suite Repeater, the application returned products that were not normally visible through the standard category filtering functionality.

This demonstrated that the `category` parameter could be manipulated to alter the intended SQL query logic and retrieve unreleased products.

The successful exploitation was verified by:

- Observing unreleased products in the HTTP response.
- Comparing the response with the original baseline request.
- Confirming that the PortSwigger lab displayed the successful completion message.

**Result:** SQL Injection successfully demonstrated in the authorized lab environment.

## 8. Evidence

Screenshots captured during the assessment:

### 8.1 Original HTTP Request

![Normal Request](evidence/01-normal-request.png)

### 8.2 SQL Injection Test

![Injection Test](evidence/02-injection-test.png)

### 8.3 Successful Exploitation

![Successful Exploitation](evidence/03-successful-exploitation.png)

### 8.4 Lab Completion

![Lab Completion](evidence/04-lab-solved.png)

## 9. Security Impact

In a real-world application, a similar vulnerability could allow an attacker to manipulate database queries and retrieve information that should not be accessible.

The actual impact depends on the database permissions, application functionality, and data accessible through the affected query.

## 10. Remediation

Recommended security measures:

1. Use parameterized queries or prepared statements.
2. Avoid constructing SQL queries through unsafe string concatenation.
3. Apply appropriate input validation.
4. Follow the principle of least privilege for database accounts.
5. Avoid exposing detailed database errors to end users.
6. Conduct regular security testing.

## 11. References

- [PortSwigger — SQL Injection](https://portswigger.net/web-security/sql-injection)
- [OWASP — SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

## 12. Key Learnings

Through this lab, I learned:

- How application parameters influence backend functionality.
- How to intercept HTTP requests using Burp Suite Proxy.
- How to modify and resend requests using Burp Repeater.
- How to investigate SQL Injection through application responses.
- Why parameterized queries are important for SQL Injection prevention.

---

**Author:** ShellSecOps

**Project:** Web Application Security Testing

**Disclaimer:** This report documents testing performed in an authorized PortSwigger Web Security Academy environment for educational purposes.
