## 🔐SEMAPHORE_ACCESS_KEY_ENCRYPTION key

It is a **base64‑encoded 32‑byte key** (usually generated from `/dev/urandom`).

### Generate Example
```
openssl rand -base64 32
```

### Set the resulting value in the env:
``` 
SEMAPHORE_ACCESS_KEY_ENCRYPTION=<generated-key-above>
```

### 🔐 Why is it required?

Semaphore stores sensitive data in its database (SQLite in your case).  
It does **not** store secrets in plaintext.  
Instead, it uses this encryption key to **encrypt/decrypt** them.

### ⚠️ If you don’t set an encryption key

✅ Semaphore will generate a random one at startup  
❌ But secrets encrypted with that key will be **lost if the container restarts**  
➡️ Meaning all saved secrets will become **unreadable**

### ✅ Conclusion

You **must provide your own stable encryption key** to ensure that
your secrets can be decrypted consistently across restarts.