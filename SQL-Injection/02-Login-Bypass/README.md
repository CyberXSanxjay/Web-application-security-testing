# SQL Injection — Login Bypass

![SQL Injection](https://img.shields.io/badge/Category-SQL%20Injection-red?style=for-the-badge)
![PortSwigger](https://img.shields.io/badge/Platform-PortSwigger-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 1. Lab Information

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Lab Name | SQL injection vulnerability allowing login bypass |
| Vulnerability | SQL Injection |
| Difficulty | Apprentice |
| Tool | Burp Suite Community Edition |
| Environment | Authorized PortSwigger lab |
| Status | Completed |

## 2. Overview

SQL Injection is a web application vulnerability that occurs when user-controlled input is incorporated into SQL queries without proper handling.

In authentication functionality, an SQL Injection vulnerability may allow an attacker to manipulate the login query and bypass authentication checks.

In this lab, I investigated the login functionality and demonstrated how SQL Injection could be used to bypass authentication and access the administrator account without knowing the administrator's password.

## 3. Objective

- Understand the application's login functionality.
- Intercept and analyze authentication requests.
- Identify potential SQL Injection vulnerabilities.
- Investigate how SQL query manipulation affects authentication.
- Demonstrate an authentication bypass.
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

I accessed the lab application and examined its login functionality.

I identified the login form and observed the HTTP request generated during authentication.

The login request was intercepted using Burp Suite Proxy and forwarded to Burp Repeater for further analysis.

**Identified functionality:** User authentication

**Endpoint:** Add the actual login endpoint observed in Burp Suite.

**Parameters:** Document the actual username and password parameters observed in your request.

## 7. Testing Methodology

### 7.1 Initial Login Testing

Initially, I accessed the application's login page and submitted the following test credentials:

| Field | Input |
|---|---|
| Username | `admin` |
| Password | `admin` |

I intercepted the login request using Burp Suite Proxy and forwarded it to Burp Repeater.

**Observed response:** The application returned an authentication failure message indicating an invalid username or password.

This established the baseline authentication behavior.

### 7.2 Initial SQL Injection Testing

After establishing the baseline, I modified the username parameter by submitting a single quote (`'`).

**Test input:**

```text
'
```

The modified request was sent through Burp Suite Repeater.

**Observed response:** The application returned a `Parameter missing` message.

This indicated that the modified input affected the application's request processing. However, this response alone does not confirm SQL Injection.

### 7.3 SQL Injection Exploitation

I continued testing the username parameter using the following payload:

**Username:**

```sql
administrator'--
```

**Password:**

```text
admin
```

The modified request was submitted through Burp Suite Repeater.

**Observed response:** The server returned HTTP `302 Found`, indicating that it issued a redirect.

This was a significant change compared with the original authentication failure response.

### 7.4 Successful Authentication Bypass

After receiving the HTTP 302 response, I followed the application's redirect and verified that I had successfully accessed the administrator account.

The PortSwigger Web Security Academy displayed the successful lab completion message.

The results demonstrated that SQL Injection in the authentication functionality could be exploited to bypass the login mechanism.

**Result:** Successful SQL Injection-based authentication bypass in the authorized lab environment.

## 8. Evidence

### 8.1 Original Login Request

![Original Login Request](evidence/01-normal.png)

### 8.2 SQL Injection Testing

![SQL Injection Testing](evidence/02-Injection.png)

### 8.3 Successful Authentication Bypass

![Authentication Bypass](evidence/03-sucessfull.png)

### 8.4 Lab Completion

![Lab Completion](evidence/04-labsolved.png)

## 9. Security Impact

In a real-world application, SQL Injection in an authentication mechanism could allow an attacker to bypass login controls and gain unauthorized access to user accounts.

Depending on the application's functionality and database permissions, the impact could include unauthorized access to sensitive information and privileged functionality.

## 10. Remediation

Recommended security measures:

1. Use parameterized queries or prepared statements.
2. Never concatenate untrusted input directly into SQL queries.
3. Implement secure authentication logic.
4. Apply appropriate input validation.
5. Use least-privilege database accounts.
6. Avoid exposing detailed database errors to users.
7. Perform regular security assessments.

## 11. References

- [PortSwigger — SQL Injection](https://portswigger.net/web-security/sql-injection)
- [PortSwigger — SQL Injection Authentication Bypass](https://portswigger.net/web-security/sql-injection/lab-login-bypass)
- [OWASP — SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

## 12. Key Learnings

Through this lab, I learned:

- How authentication requests work.
- How to intercept and modify login requests using Burp Suite.
- How SQL Injection can affect authentication logic.
- How SQL query manipulation can lead to authentication bypass.
- Why parameterized queries are essential for preventing SQL Injection.

---

**Author:** ShellSecOps

**Project:** Web Application Security Testing

**Disclaimer:** This report documents testing performed in an authorized PortSwigger Web Security Academy environment for educational purposes.
