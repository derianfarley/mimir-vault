# Security Policy

## Supported versions

Mímir is currently in beta. Only the latest release is supported.

| Version | Supported |
|---|---|
| 1.0.0-beta (latest) | ✅ Yes |
| Older | ❌ No |

---

## Reporting a vulnerability

**Please do not open a public GitHub issue for security vulnerabilities.**

If you find a security issue — especially one involving encryption, key derivation, data leakage, or authentication bypass — please report it privately so it can be fixed before public disclosure.

**How to report:**

1. Open a [GitHub Security Advisory](https://github.com/derianfarley/mimir-vault/security/advisories/new) (preferred — keeps the report confidential within GitHub).
2. Alternatively, email the maintainer directly. Check the repository profile for contact details.

Please include:

- A clear description of the vulnerability
- Steps to reproduce it
- What an attacker could gain by exploiting it
- If you have a suggested fix, that is always welcome

You will receive an acknowledgement within **72 hours** and a status update within **7 days**. If the issue is confirmed, a fix will be prioritised and a patched release published. You will be credited in the release notes unless you prefer to remain anonymous.

---

## Scope

The following are **in scope** for security reports:

- Encryption or key derivation flaws (AES-256-GCM, PBKDF2-SHA256)
- Authentication bypass (e.g. unlocking the vault without the master password)
- Data leakage (vault contents, master password, or TOTP secrets sent to a third party)
- HIBP privacy issues (sending more than the first 5 hex chars of the SHA-1 hash)
- Cross-site scripting (XSS) in the vault UI
- Privilege escalation or sandbox escape
- Lockout bypass (brute-force protection circumvention)
- Race conditions that expose vault contents after auto-lock

The following are **out of scope**:

- Attacks that require physical access to an unlocked, authenticated session
- Attacks that require the attacker to already know the master password
- Attacks on browsers or operating systems themselves
- Clickjacking (the app has no sensitive CSRF-able actions exposed to other origins)
- Self-hosted deployments using insecure configurations the user controls
- Intentional limitations documented in the README (e.g. single-device, no account recovery)

---

## Security architecture

Mímir is a single-file, client-side-only application. The full security architecture is documented in the README, but in summary:

- **No server.** The app makes no outbound connections except the optional HIBP k-anonymity breach check (`api.pwnedpasswords.com`).
- **Encryption.** Vault data is encrypted with AES-256-GCM. The IV is 96 bits, randomly generated per save using `crypto.getRandomValues`.
- **Key derivation.** The master key is derived from the master password using PBKDF2-SHA256 with a 128-bit random salt and 150,000 iterations (configurable).
- **No key storage.** The derived `CryptoKey` is held in a JavaScript variable in memory and is never serialised or written to disk. It is wiped when the vault locks.
- **Lockout.** Five consecutive wrong-password attempts trigger an exponential backoff lockout (5 s → 10 s → 20 s → … → 5 min cap), stored in `localStorage` so it survives page refresh.
- **Auto-lock race.** A generation counter (`_authGen`) is incremented on every lock event. If auto-lock fires while PBKDF2 derivation is in progress, the stale result is discarded and the vault is not shown.
- **HIBP.** Password SHA-1 hashes are computed in the browser. Only the first 5 hex characters are sent to HIBP. The suffix check is done locally against the returned list.
- **CSP.** A `Content-Security-Policy` meta tag restricts resource loading: no external scripts, no `eval`, images only from `self`, `data:`, and the favicons API; outbound connections only to `api.pwnedpasswords.com` and `icons.duckduckgo.com`.

---

## Known limitations

- **No independent audit.** Mímir has not been reviewed by a third-party security firm. It should not be treated as audited software.
- **localStorage is not encrypted at rest by the OS.** An attacker with file-system access to your browser profile directory can extract the ciphertext. The security guarantee is that the ciphertext is computationally infeasible to decrypt without the master password (given the PBKDF2 iteration count).
- **Browser extensions.** A malicious browser extension with `<all_urls>` permissions can read `localStorage` directly. Consider using a dedicated browser profile for sensitive use.
- **Single-tab.** Concurrent tabs from the same origin share `localStorage`. Opening Mímir in two tabs is not supported and can cause vault corruption (last write wins).

---

## Disclosure policy

Mímir follows a **coordinated disclosure** model:

1. Reporter submits a private report.
2. Maintainer acknowledges within 72 hours.
3. Maintainer investigates and prepares a fix (target: within 30 days for critical issues).
4. Fixed release is published.
5. Reporter may publicly disclose after the fixed release is published, or after 90 days from the report date — whichever comes first.

Thank you for helping keep Mímir users safe.
