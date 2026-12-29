# Lab 11 – Blind SQL Injection with Conditional Responses

## Lab Information

- **Platform:** PortSwigger Web Security Academy
- **Vulnerability:** Blind SQL Injection
- **Technique:** Boolean-based SQL Injection
- **Difficulty:** Practitioner
- **Status:** Completed
- **Evidence:** 12 screenshots (`0.png` – `11.png`)

**Official Lab:** [Blind SQL injection with conditional responses](https://portswigger.net/web-security/sql-injection/blind/lab-conditional-responses)

---

## 1. Lab Objective

The objective of this lab was to exploit a blind SQL injection vulnerability using conditional responses.

Unlike regular SQL injection, the application does not directly display database query results. Instead, I used true and false SQL conditions and observed changes in the application's response.

The application displayed a **"Welcome back"** message when the injected condition evaluated to true. This behaviour allowed me to retrieve information from the database.

## 2. Initial Request Analysis

I first intercepted the initial request using Burp Suite and identified the parameter where I could test for SQL injection.

I started by injecting a single quote and then tested Boolean-based conditions to understand how the application responded.

![Initial request](evidence/0.png)

## 3. Identifying Boolean-Based SQL Injection

I tested the following conditions.

### True condition

**Payload:**

```sql
' AND '1'='1
```

**Observation:**

The application displayed the "Welcome back" message.

This indicated that the injected condition evaluated to true.

![True condition](evidence/1.png)

### False condition

**Payload:**

```sql
' AND '1'='2
```

**Observation:**

The "Welcome back" message was not displayed.

This confirmed that the application's response changed depending on whether the injected SQL condition was true or false.

![False condition](evidence/2.png)

## 4. Checking Whether the Users Table Exists

After confirming Boolean-based SQL injection, I tested whether the `users` table existed and contained at least one record.

**Payload:**

```sql
' AND (SELECT 'a' FROM users LIMIT 1)='a
```

**Observation:**

The application displayed the "Welcome back" message.

This indicated that the query returned a matching record from the `users` table.

![Users table verification](evidence/3.png)

## 5. Checking for the Administrator Account

Next, I checked whether an administrator account existed in the users table.

**Payload:**

```sql
' AND (SELECT 'a' FROM users WHERE username='administrator')='a
```

**Observation:**

The application displayed the "Welcome back" message.

This confirmed that an account with the username `administrator` existed.

![Administrator verification](evidence/4.png)


## 6. Determining the Administrator Password Length

I then tested the length of the administrator's password using the SQL `LENGTH()` function.

**Initial payload:**

```sql
' AND (SELECT 'a' FROM users WHERE username='administrator' AND LENGTH(password)>5)='a
```

The application displayed the "Welcome back" message.

I continued testing different password lengths until I reached the exact length.

**Successful payload:**

```sql
' AND (SELECT 'a' FROM users WHERE username='administrator' AND LENGTH(password)=20)='a
```

**Observation:**

The application displayed the "Welcome back" message when the password length was set to 20.

Therefore, the administrator password contained **20 characters**.

![Password length](evidence/5.png)

*Note: I did not capture a screenshot of the initial password-length test.*

## 7. Testing the First Password Character

After determining the password length, I started identifying the password character by character.

I first tested whether the first character was `a`.

**Payload:**

```sql
' AND (SELECT SUBSTRING(password,1,1) FROM users WHERE username='administrator')='a
```

**Observation:**

The application did not display the "Welcome back" message.

This indicated that the first character was not `a`.

![First character test](evidence/6.png)

## 8. Extracting the First Password Character Using Burp Intruder

To automate the character discovery process, I sent the request to Burp Suite Intruder.

### Intruder Configuration

- **Attack type:** Sniper
- **Payload position:** First password character
- **Payload type:** Simple list
- **Character set:** A–Z, a–z and 0–9
- **Grep Match:** Welcome back

I configured Burp Intruder to test possible characters at the first password position.

![Sniper configuration](evidence/7.png)  Sniper attack configuration.

After starting the attack, I analysed the responses using the "Welcome back" message to identify the matching character.

![Sniper results](evidence/8.png)  Sniper attack results.

## 9. Extracting the Complete Password Using Cluster Bomb

After identifying the first character, I configured another Intruder attack to extract the complete 20-character password.

### Intruder Configuration

- **Attack type:** Cluster Bomb
- **Payload position 1:** Password character position
- **Payload 1 type:** Simple list
- **Payload 1 values:** Numbers from 1 to 20
- **Payload position 2:** Character being tested
- **Payload 2 type:** Simple list
- **Payload 2 values:** A–Z, a–z and 0–9
- **Grep Match:** Welcome back

### Attack Methodology

The first payload represented the position of the character in the administrator password.

The second payload represented the possible characters.

Burp Intruder tested the combinations and used the "Welcome back" response to identify matching characters at each position.

By analysing the successful matches, I reconstructed the administrator password.

![Cluster Bomb results](evidence/9.png)  Cluster Bomb attack results.

## 10. Administrator Login Verification

After retrieving the administrator credentials, I navigated to the login page and entered the extracted username and password.

The application accepted the credentials and authenticated me as the administrator.

![Administrator login](evidence/10.png) Administrator login.

## 11. Lab Completion

After successfully logging in, the application displayed the lab completion congratulations message.

This confirmed that the blind SQL injection vulnerability had been successfully exploited.
![Lab completion](evidence/11.png) Lab completion message.

## 12. Vulnerability Impact

An attacker exploiting this vulnerability could:

- Determine whether specific database records exist.
- Identify valid user accounts.
- Extract sensitive information from database tables.
- Retrieve user credentials character by character.
- Potentially gain unauthorized access to user accounts.

The vulnerability demonstrates how an application can expose sensitive database information even when query results are not directly displayed.

## 13. Remediation

The following security measures can help prevent SQL injection:

1. Use parameterized queries and prepared statements.
2. Avoid dynamically constructing SQL queries using untrusted input.
3. Apply strict server-side input validation.
4. Use database accounts with the minimum required privileges.
5. Avoid exposing database-related errors or unnecessary response differences.
6. Conduct regular security testing of application inputs.

## 14. Tools Used

- Burp Suite Community Edition
- Burp Proxy
- Burp Repeater
- Burp Intruder
- PortSwigger Web Security Academy

## 15. Key Learnings

Through this lab, I learned:

- How Boolean-based blind SQL injection works.
- How to identify true and false SQL conditions through application responses.
- How to check for database tables and specific user records.
- How to determine password length using SQL functions.
- How to use `SUBSTRING()` for character-by-character extraction.
- How to automate blind SQL injection testing using Burp Intruder.
- How to use Sniper and Cluster Bomb attack types.
- How to use Grep Match to identify successful responses.

---

**Disclaimer:** This report documents testing performed in an authorized PortSwigger Web Security Academy lab environment. All testing was conducted for educational purposes.
