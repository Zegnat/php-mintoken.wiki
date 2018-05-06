Do you fear your tokens have been compromised? Has someone possibly gained access to your database file?

The solution is **not** to empty the `tokens` table. Theoretically, because all tokens are random, you could end up recreating one of your compromised tokens. What you want to do is revoke the compromised tokens so they can no longer be used.

Mintoken implements [IndieAuth’s revoke action](https://indieauth.spec.indieweb.org/#token-revocation), but that can only revoke one token at a time. If you really want to revoke all valid tokens at once, use the following SQL:

```sql
UPDATE tokens SET revoked = CURRENT_TIMESTAMP WHERE revoked IS NULL;
```