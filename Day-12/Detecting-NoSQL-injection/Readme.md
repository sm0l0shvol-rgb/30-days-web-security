# Lab: Detecting NoSQL injection

## Overview

- **Category:** NoSQL Injection (Syntax Injection)
- **Difficulty:** Apprentice
- **Platform:** PortSwigger Web Security Academy
- **Status:** Solved

This lab contains a NoSQL syntax injection vulnerability in the product category filter backed by a MongoDB database. By breaking out of the string context and injecting a JavaScript boolean condition that always evaluates to `true`, an attacker can bypass the category filter and retrieve unreleased products.

---

## Scenario & Mental Model

```text
GOAL
  Bypass the product category filter to display unreleased products
      ↓
TARGET ENDPOINT
  GET /filter?category=Gifts
      ↓
DETECTION (SYNTAX INJECTION)
  Injecting syntax-breaking characters (', ", \) triggers an error or
  changes response behavior, indicating dynamic query evaluation
      ↓
EXPLOITATION (BOOLEAN CONDITION)
  Category parameter: Gifts' || '1'=='1
  Underlying expression evaluates to:
  this.category == 'Gifts' || '1'=='1' (always true)
      ↓
OUTCOME
  The database returns all products, including unreleased items
```

---

## Step-by-Step Walkthrough

### 1. Intercepting the Category Filter Request
1. Opened the lab application and selected a product category (e.g., **Gifts**).
2. Captured the request in **Burp Proxy** and sent it to **Burp Repeater**:

```http
GET /filter?category=Gifts HTTP/1.1
```

### 2. Detecting the Injection Point
1. Appended syntax-breaking characters such as `'`, `"`, and `\` to the `category` parameter.
2. Observed error / anomalous responses indicating that user input was being concatenated directly into a MongoDB JavaScript query expression without proper escaping.

### 3. Bypassing the Filter with a Boolean Payload
Modified the `category` parameter to close the string literal and append a condition that always evaluates to `true` (URL-encoded):

```http
GET /filter?category=Gifts'%20||%20'1'=='1 HTTP/1.1
```

Sending this request caused the query to return every product in the collection, exposing unreleased products and solving the lab.

---

## Key Takeaways & Remediation

### Why It Happened
The backend constructed a NoSQL query (such as a MongoDB `$where` JavaScript expression) by directly concatenating user-supplied input into a string, allowing special characters to alter the query logic.

### Remediation
- **Avoid Dynamic JavaScript Execution:** Do not use `$where` or string concatenation to build NoSQL queries with untrusted input.
- **Use Parameterized / Structured Queries:** Pass query values as typed fields/objects through the official database driver or ODM rather than raw query strings.
- **Strict Input Validation:** Validate `category` against an explicit allowlist of known, released categories before querying the database.
