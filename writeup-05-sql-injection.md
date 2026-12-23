# Write-up 5: SQL injection in WHERE clause allowing retrieval of hidden data

- **Source:** PortSwigger Web Security Academy (practice lab)
- **Bug type:** SQL injection
- **Tools:** Burp Suite Community or a web browser
- **Status:** Draft, not solved yet

## Summary

The product category in the URL is placed straight into a SQL query, so extra SQL in the URL changes what the query returns.

```mermaid
flowchart LR
    A["Category value from the URL"] --> B{"How is the query built?"}
    B -- "Joined as text (the bug)" --> C["Input changes the query"]
    C --> D["Hidden products appear"]
    B -- "Parameter (the fix)" --> E["Input is treated only as data"]
```

## Steps to reproduce

1. Choose a product category and note `/filter?category=...` in the address.
2. Change the value to `' OR 1=1--` (URL-encoded: `'+OR+1=1--`).
3. The quote ends the text, `OR 1=1` is always true, and `--` comments out the check for released products.
4. Unreleased products appear, which solves the lab.

## What I saw

- Date solved: ____
- What I tried first: ____
- What told me it worked: ____
- Screenshot: ____

## Impact

Here it shows hidden products. In a real application the same flaw could expose or change other data, such as user accounts.

## Fix

```js
db.query(
  'SELECT * FROM products WHERE category = ? AND released = 1',
  [category]
);
```

## What I learned

What does each part of the payload do? ____
