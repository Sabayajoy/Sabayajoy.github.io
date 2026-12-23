# Write-up 3: Reflected XSS into HTML context with nothing encoded

- **Source:** PortSwigger Web Security Academy (practice lab)
- **Bug type:** Reflected cross-site scripting (XSS)
- **Tools:** Burp Suite Community and its built-in browser
- **Status:** Draft, not solved yet

## Summary

The search page copies the search term into its HTML without encoding it, so the browser runs a typed script as if the site had written it.

```mermaid
flowchart LR
    A["Script typed in the search box"] --> B["Server copies it into the page"]
    B --> C{"Is it encoded?"}
    C -- "No (the bug)" --> D["The browser runs it"]
    C -- "Yes (the fix)" --> E["It shows as plain text"]
```

## Steps to reproduce

1. Open the lab and find the search box.
2. Search for `<script>alert(1)</script>`.
3. An alert box appears, which solves the lab.
4. In Burp's HTTP history, open the response and find the script, unchanged, in the HTML.

## What I saw

- Date solved: ____
- What I tried first: ____
- What told me it worked: ____
- Screenshot: ____

## Impact

An attacker could send a crafted link. Whoever opens it runs the attacker's code with their own session and permissions.

## Fix

```html
<!-- EJS: <%= %> encodes the value, <%- %> does not -->
<p>Search results: <%= term %></p>
```

## What I learned

How is reflected XSS different from stored XSS? ____
