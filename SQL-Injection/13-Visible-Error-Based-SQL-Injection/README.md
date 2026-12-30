# Visible Error-Based SQL Injection

## 1. Lab Overview

This lab demonstrates a **Visible Error-Based SQL Injection** vulnerability in which database error messages disclose sensitive information from the backend database.

During testing, I identified the `TrackingId` cookie as the injection point. By manipulating SQL expressions and triggering database conversion errors, I was able to extract the administrator username and password.

**Vulnerability:** Visible Error-Based SQL Injection  
**Injection Point:** `TrackingId` cookie  
**Database:** PostgreSQL-style error behavior  
**Technique:** SQL injection using `CAST()` and database error messages  
**Result:** Administrator credentials extracted and administrator access obtained.

## 2. Lab Objectives

- Identify the SQL injection vulnerability.
- Analyze database error messages.
- Test SQL expressions using `CAST()`.
- Identify the administrator account.
- Extract administrator credentials.
- Verify the impact through administrator authentication.

## 3. Testing and Exploitation

### Step 1: Initial Request

I first sent a normal request using the application's category parameter to observe the default application behavior.

**Response:** HTTP 200 OK.

**Evidence:**

![Initial request](evidence/0.png)

### Step 2: Single Quote Injection Test

Next, I tested the `TrackingId` cookie by appending a single quote (`'`) to its value.

The application generated a database error. The error message revealed information about the underlying SQL query, suggesting that the input was being processed by the database without proper handling.

This was the first indication of a possible SQL injection vulnerability.

**Response:** Database error.

**Evidence:**

![Single quote injection test](evidence/1.png)

### Step 3: SQL Comment Test

To investigate further, I appended the SQL comment sequence `--` to the input.

This commented out the remaining part of the SQL query and removed the previous error.

**Response:** HTTP 200 OK.

This behavior strengthened the suspicion of SQL injection.

**Payload suffix:**

```sql
'--
```

**Evidence:**

![SQL comment test](evidence/2.png)

### Step 4: Testing CAST() with a Subquery

I then tested whether I could execute a SQL expression using the following payload:

```sql
' AND CAST((SELECT 1) AS int)--
```

The application returned an error indicating that the argument of `AND` must be of type Boolean.

This indicated that the expression supplied to the `AND` operator needed to evaluate to a Boolean value.

**Evidence:**

![CAST expression error](evidence/3.png)

### Step 5: Correcting the Boolean Expression

I modified the previous payload to create a Boolean comparison:

```sql
' AND 1=CAST((SELECT 1) AS int)--
```

The application returned HTTP 200 OK.

This confirmed that the modified SQL expression was accepted.

**Response:** HTTP 200 OK.

**Evidence:**

![Boolean CAST expression](evidence/4.png)

### Step 6: Attempting to Extract the Username

Next, I attempted to extract the username from the `users` table:

```sql
' AND 1=CAST((SELECT username FROM users) AS int)--
```

The application generated an error containing database information. However, the output was truncated because of the character limit.

**Evidence:**

![Username extraction attempt](evidence/5.png)

### Step 7: Handling the Multiple-Row Error

To free up additional characters, I removed the existing TrackingId value and modified the cookie to:

```sql
TrackingId=' AND 1=CAST((SELECT username FROM users) AS int)--
```

The application returned a new error indicating that the subquery returned more than one row.

This suggested that the `users` table contained multiple records and the scalar subquery needed to return only one row.

**Evidence:**

![Multiple rows error](evidence/6.png)

### Step 8: Extracting the Administrator Username

I modified the query by adding `LIMIT 1`:

```sql
TrackingId=' AND 1=CAST((SELECT username FROM users LIMIT 1) AS int)--
```

The database returned an invalid input syntax error containing the value:

```text
administrator
```

This revealed the administrator username through the database error message.

**Evidence:**

![Administrator username revealed](evidence/7.png)

### Step 9: Extracting the Administrator Password

After identifying the administrator account, I modified the query to retrieve the password:

```sql
TrackingId=' AND 1=CAST((SELECT password FROM users LIMIT 1) AS int)--
```

The database generated a conversion error that exposed the password value in the error message.

The extracted credential is intentionally redacted from this public report.

**Evidence:**

![Password extraction through database error](evidence/8.png)

### Step 10: Administrator Login and Lab Completion

Finally, I navigated to the application's login page and entered the administrator credentials obtained during testing.

Authentication was successful, and I obtained administrator access.

**Result:** Lab successfully completed.

**Evidence:**

![Administrator login and successful lab completion](evidence/9.png)

## 4. Technical Analysis

The vulnerability occurred because the application incorporated user-controlled cookie data into a SQL query without safely handling the input.

The `CAST()` function was used to convert database values into an integer.

For example:

```sql
CAST((SELECT password FROM users LIMIT 1) AS int)
```

Since a password is generally not a valid integer, the database generated a conversion error. The error message exposed the value supplied to the conversion function.

This made it possible to retrieve sensitive information through visible database errors.

## 5. Security Impact

An attacker exploiting this vulnerability could potentially:

- Retrieve sensitive information from database tables.
- Discover usernames and passwords.
- Compromise administrator accounts.
- Gain unauthorized access to application functionality.
- Expose confidential application data.

## 6. Remediation

The following security measures can prevent or reduce the risk of this vulnerability:

1. **Parameterized queries:** Use prepared statements instead of directly concatenating user input into SQL queries.
2. **Input handling:** Validate user-controlled input using appropriate server-side validation.
3. **Error handling:** Never expose raw database errors to application users.
4. **Least privilege:** Restrict database account permissions to only the operations required.
5. **Monitoring:** Monitor suspicious requests and repeated database errors.
6. **Secure development:** Review database interactions and perform regular security testing.

## 7. Key Learnings

Through this lab, I learned:

- How visible database errors can reveal SQL injection vulnerabilities.
- How SQL comments can affect query execution.
- How the `CAST()` function can be abused to trigger conversion errors.
- How subqueries can retrieve values from database tables.
- How database error messages can disclose sensitive information.
- How to verify the impact of SQL injection through authentication.

## 8. Conclusion

This lab demonstrated the impact of Visible Error-Based SQL Injection.

By identifying the `TrackingId` cookie as the injection point and manipulating SQL expressions using `CAST()`, I was able to extract the administrator username and password through database error messages.

I then verified the vulnerability's impact by successfully logging in with the administrator credentials.

**Final Result:** SQL injection confirmed, administrator credentials exposed, and administrator access obtained.
