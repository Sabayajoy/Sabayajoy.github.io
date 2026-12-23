# Write-up 1: User ID controlled by request parameter

- **Source:** PortSwigger Web Security Academy (practice lab)
- **Bug type:** Broken access control, insecure direct object reference (IDOR)
- **Tools:** Web browser
- **Status:** Solved

## Summary

The account page decided whose data to show from the `id` value in the URL. It never checked that the ID belonged to the signed-in user, so changing one word opened another user's account.

```mermaid
flowchart LR
    A["Signed in as wiener"] --> B["Request /my-account?id=carlos"]
    B --> C{"Does the server check the owner?"}
    C -- "No (the bug)" --> D["Carlos's account and API key"]
    C -- "Yes (the fix)" --> E["403 Forbidden"]
```

## Steps to reproduce

1. Sign in with the lab's test account, `wiener`.
2. Open **My account**. The address ends in `/my-account?id=wiener`.
3. Change the address to `/my-account?id=carlos` and load it.
4. Carlos's account page appears, including his API key.

## Impact

Any signed-in user could read any other user's private data just by knowing a username. An exposed API key could also let an attacker act as that user.

## Fix

Take the user from the session, compare it with the account requested, and refuse if they differ.

```js
app.get('/my-account', requireLogin, (req, res) => {
  if (req.query.id !== req.session.userId)
    return res.status(403).send('Forbidden');
  res.render('account', getUser(req.session.userId));
});
```

## What I learned

Every value in a request can be changed by the user. Being signed in proves who you are, but the server still has to check what you're allowed to see.
