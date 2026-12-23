# Write-up 4: Username enumeration via different responses

- **Source:** PortSwigger Web Security Academy (practice lab)
- **Bug type:** Authentication flaw
- **Tools:** Burp Suite Community (Intruder)
- **Status:** Draft, not solved yet

## Summary

The login page gives one error for an unknown username and a different one for a wrong password, which reveals the usernames that exist.

```mermaid
flowchart LR
    A["List of usernames"] --> B["Login page"]
    B --> C["Different error for one name"]
    C --> D["Password list for that name"]
    D --> E["Signed in"]
```

## Steps to reproduce

1. Try any login and find the `POST /login` request in Burp's HTTP history.
2. Send it to Intruder and mark the username as the position to change.
3. Run the lab's username list. One response has a different length and says the password is wrong.
4. Keep that username, mark the password, and run the lab's password list.
5. The response with status 302 has the right password. Sign in to solve the lab.

## What I saw

- Date solved: ____
- What I tried first: ____
- What told me it worked: ____
- Screenshot: ____

## Impact

An attacker can narrow password guessing to accounts that exist. With no limit on attempts, weak passwords fall quickly.

## Fix

```js
// Same message for both failures, plus a limit on attempts
return res.status(401).send('Wrong username or password');
```

## What I learned

Why find the username before guessing the password? ____
