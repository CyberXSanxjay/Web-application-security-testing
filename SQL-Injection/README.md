# SQL Injection — Web Application Security Testing

This section documents my practical SQL Injection testing exercises completed through PortSwigger Web Security Academy.

Each lab includes the testing methodology, payloads, observed HTTP responses, evidence screenshots, security impact, and remediation recommendations.

## About SQL Injection

SQL Injection (SQLi) is a web application security vulnerability that occurs when untrusted user input is incorporated into SQL queries without proper handling.

An attacker may exploit this vulnerability to manipulate database queries, bypass authentication, retrieve sensitive information, or compromise application data.

## Labs Completed

| # | Lab | Technique / Concept | Status |
|---|---|---|---|
| 01 | [Retrieving Hidden Data](01-Retrieving-Hidden-Data/README.md) | Basic SQL Injection, Boolean conditions | Completed |
| 02 | [Login Bypass](02-Login-Bypass/README.md) | Authentication bypass | Completed |
| 03 | [UNION Attack — Determining the Number of Columns](03-UNION-Determine-Number-of-Columns/README.md) | UNION-based SQLi, column enumeration | Completed |
| 04 | [UNION Attack — Finding a Column Containing Text](04-UNION-Find-Column-Containing-Text/README.md) | UNION-based SQLi, data type identification | Completed |
| 05 | [UNION Attack — Retrieving Data from Other Tables](05-UNION-Retrieve-Data-from-Other-Tables/README.md) | Database information extraction | Completed |
| 06 | [UNION Attack — Retrieving Multiple Values in a Single Column](06-UNION-Retrieve-Multiple-Values-in-Single-Column/README.md) | SQL string concatenation | Completed |
| 07 | [Querying Database Type and Version on Oracle](07-Querying-Database-Type-and-Version-Oracle/README.md) | Oracle database fingerprinting, `v$version` | Completed |
| 08 | [Querying Database Type and Version on MySQL and Microsoft](08-Querying-Database-Type-and-Version-MySQL-Microsoft/README.md) | MySQL syntax, `@@version` | Completed |

## Skills Practised

- Identifying SQL Injection vulnerabilities through input manipulation.
- Analyzing HTTP requests and responses using Burp Suite.
- Testing SQL Injection payloads using Burp Repeater.
- Understanding SQL comments and query manipulation.
- Determining the number of columns using UNION SELECT.
- Identifying columns that accept string values.
- Retrieving information from database tables.
- Using SQL string concatenation to retrieve multiple values.
- Understanding Oracle-specific SQL syntax and the `DUAL` table.
- Querying database version information using Oracle `v$version` and MySQL `@@version`.
- Documenting security findings and recommending remediation.

## Tools Used

- Burp Suite Community Edition
- Burp Proxy
- Burp Repeater
- Web Browser
- PortSwigger Web Security Academy

## Learning Resources

- [PortSwigger Web Security Academy — SQL Injection](https://portswigger.net/web-security/sql-injection)
- [OWASP — SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

## Repository Structure

```text
SQL-Injection/
│
├── README.md
│
├── 01-Retrieving-Hidden-Data/
│   ├── README.md
│   └── evidence/
│
├── 02-Login-Bypass/
│   ├── README.md
│   └── evidence/
│
├── 03-UNION-Determine-Number-of-Columns/
│   ├── README.md
│   └── evidence/
│
├── 04-UNION-Find-Column-Containing-Text/
│   ├── README.md
│   └── evidence/
│
├── 05-UNION-Retrieve-Data-from-Other-Tables/
│   ├── README.md
│   └── evidence/
│
├── 06-UNION-Retrieve-Multiple-Values-in-Single-Column/
│   ├── README.md
│   └── evidence/
│
├── 07-Querying-Database-Type-and-Version-Oracle/
│   ├── README.md
│   └── evidence/
│
└── 08-Querying-Database-Type-and-Version-MySQL-Microsoft/
    ├── README.md
    └── evidence/
```

## Disclaimer

All testing documented in this repository was performed in authorized training environments, including PortSwigger Web Security Academy, for educational and skill-development purposes only.
