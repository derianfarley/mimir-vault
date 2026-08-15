# Mímir Vault

**Offline, single-file password manager. No server. No account. No cloud.**

Mímir is a self-contained HTML file that runs entirely in your browser. Your passwords are encrypted with AES-256-GCM and PBKDF2-SHA256 and stored only in your browser's `localStorage`. Nothing ever leaves your device — not your master password, not your vault contents, not even an anonymised hash. The only optional network call is a k-anonymity breach check against [Have I Been Pwned](https://haveibeenpwned.com/).

> **Beta software.** Mímir has not undergone an independent security audit. Use it at your own risk, keep regular encrypted backups, and do not use it as your only copy of critical credentials.

---

## How to use it

### Requirements

Mímir uses the Web Cryptography API (`crypto.subtle`), which browsers only expose on **secure origins** — HTTPS pages or `localhost`. Double-clicking the HTML file and opening it as a `file://` URL will not work.

**Options:**

**Serve it locally (recommended):**
```bash
# Python 3
python3 -m http.server 8080
# then open http://localhost:8080/mimir-vault.html

# Node.js (npx)
npx serve .
```

**Host it yourself:** Upload the single file to any HTTPS web server, GitHub Pages, or Cloudflare Pages. Because it is completely static and makes no server calls (except optional HIBP checks), it works on any host.

**Browser support:** Chrome 90+, Firefox 90+, Edge 90+. Safari 15.4+. No mobile browser quirks — the UI is fully responsive.

---

## Features

### Vault
- **Five entry types:** Login, Card, Identity, Note, SSH Key — each with type-appropriate fields
- **Custom fields** on any entry
- **Tag system** with tag-chip filter bar in the sidebar
- **Sort modes:** A–Z, Z–A, Newest, Recently Updated, Recently Used, Favourites First
- **Password history** — last 10 passwords per entry, with timestamps
- **Favourites** — pin entries to the top

### Security
- **AES-256-GCM** encryption with a 96-bit random IV per save
- **PBKDF2-SHA256** key derivation — 150,000 iterations by default (configurable 100k–500k)
- **Brute-force lockout** — 5 attempts before exponential backoff (5 s → 10 s → 20 s → … → 5 min cap)
- **Auto-lock** on idle (default 5 min) and on tab hide (default 60 s), both configurable
- **Clipboard auto-clear** — copies clear themselves after 20 seconds (configurable)
- **HIBP k-anonymity breach check** — only the first 5 hex chars of the SHA-1 hash are sent; the full hash never leaves your device
- **Auth generation counter** — prevents a race condition where auto-lock fires mid-PBKDF2 and the vault is shown after the lock

### TOTP / 2FA
- RFC 6238 TOTP with a live countdown ring
- QR code display for authenticator app transfer
- Paste-from-clipboard for Base32 secrets (with format validation)
- Auto-copy on reveal

### Password generator
- **Character mode** — upper, lower, digits, symbols; configurable length; rejection-sampling for uniform distribution
- **Passphrase mode** — EFF word list (7,776 words), configurable word count, 5 separator styles, optional capitalisation, entropy display

### Security audit dashboard
- Pwned password detection (HIBP)
- Reused passwords across entries
- Weak / fair password scoring (zxcvbn)
- Old passwords (>180 days since last change)
- Missing 2FA
- Per-row retry button for failed HIBP checks

### Backup & export
- **Encrypted `.mimir` export** — AES-256-GCM JSON blob; importable on any device running Mímir
- **Live backup** via the File System Access API — writes an encrypted copy to a file you choose, on every save
- **Auto-snapshot** before a replace-import, so you never lose data by accident
- **Export nudge** — amber banner after 30 days without an export

### UI & accessibility
- Dark and light themes (Settings → Appearance)
- Small / Medium / Large font size
- Fully responsive — sidebar drawer on narrow screens
- ARIA roles, `aria-live` status announcements, focus trapping on modals
- `prefers-reduced-motion` support
- Terminal overlay (`` ` `` key) with tab completion on site names, arrow-key command history, animated boot sequence, matrix idle screensaver after 45 s of inactivity, and a built-in self-test suite

---

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `` ` `` | Open / close terminal |
| `/` | Focus search bar |
| `↑` / `↓` | Navigate entries (from search bar or a selected row) |
| `Enter` | Open first search result |
| `Escape` | Cancel edit / close overlay |
| `?` | Keyboard shortcut overlay (while terminal is open) |

---

## Terminal commands

Open the terminal with the backtick key (`` ` ``) while the vault is unlocked.

```
help             list all commands
ls               list all entries
get <site>       copy password for a matching entry
copy <site> [field]   copy a specific field (password/username/totp/2fa)
search <q>       search entries by site, username, or notes
add              open new entry form
gen              open password generator
audit            show security audit
lock             lock the vault
version          show version and build info
changelog        show release history
test             run built-in self-tests (7 checks)
clear            clear terminal output
exit             close terminal
```

---

## Data format

Entries are stored in `localStorage` under the key `mimir:vault` as an AES-256-GCM ciphertext (base64). The schema version is `v2`.

Exported `.mimir` files are JSON with this shape:

```json
{
  "v": 1,
  "app": "Mímir Vault",
  "created": "<ISO 8601 timestamp>",
  "entries": 42,
  "iter": 150000,
  "salt": "<base64>",
  "iv":   "<base64>",
  "ct":   "<base64>"
}
```

The ciphertext decrypts to a JSON array of entry objects. Entries are portable — you can import a `.mimir` file exported from any version of Mímir.

---

## Settings

| Setting | Default | Range |
|---|---|---|
| Auto-lock (idle) | 5 min | 1–60 min, or off |
| Auto-lock (hidden tab) | 60 s | 10 s – 10 min, or off |
| Clipboard clear | 20 s | 5 s – 5 min, or off |
| PBKDF2 iterations | 150,000 | 100,000 – 500,000 |
| Favicons | Off | On / Off |
| Theme | Dark | Dark / Light |
| Font size | Medium | Small / Medium / Large |

---

## Limitations

- **Single-device, single-tab.** `localStorage` is not shared across browsers or devices. The live backup file is the closest thing to sync — you can point two installs at the same file, but concurrent edits will overwrite each other (last write wins).
- **No account recovery.** If you forget your master password, your vault is unrecoverable. Keep your master password safe and export your vault regularly.
- **Browser storage is not permanent.** Browsers can clear `localStorage` when under storage pressure, or when you clear site data. Always maintain an encrypted `.mimir` export backup.
- **No server, no telemetry.** Mímir never phones home. There is no "forgot my password" button, no sync server, no analytics.

---

## Security model

Mímir's threat model is an attacker who has access to your `localStorage` data but not your master password. It does not protect against:

- An attacker who has your master password
- A compromised browser or OS
- A malicious extension with access to `localStorage`
- Physical access to an unlocked screen

The HIBP breach check is the only network request the app makes. It uses the k-anonymity model: your password is hashed with SHA-1, the first 5 hex characters are sent to HIBP, and the matching suffix is checked locally. Your full password hash never leaves your device.

---

## Build / modify

There is no build step. The entire application is a single HTML file with three inline `<script>` blocks:

| Block | Contents | Size |
|---|---|---|
| 0 | zxcvbn password strength library | ~802 KB |
| 1 | EFF word list, entry type definitions, QR encoder | ~98 KB |
| 2 | Application logic (`'use strict'`) | ~168 KB |

Edit the file in any text editor. All application logic is in block 2.

---

## Version

**1.0.0-beta** — see `changelog` in the terminal for the full release history.

---

## License

MIT — see [LICENSE](LICENSE) for details.
