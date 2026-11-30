
# 🛡️ Secure Data Wiper

### Delete it. Then *prove* it.

A secure data-wiping tool for Windows and Linux that doesn't just erase data. It issues a **tamper-proof certificate** that proves the wipe happened, and a **verification API** that anyone can use to check it.

## 🎬 Demo
https://github.com/user-attachments/assets/e622718f-2ce7-4eb8-ba18-08c264d7126c
<!-- Add a 20-30 second GIF: select a folder -> wipe -> certificate generated -->
*Walkthrough: system scan → select files → choose security level → confirm → wipe → NIST verification report.*
---

## The problem

When a laptop is recycled, sold, or retired, "I deleted everything" is just a claim. Normal deletion leaves data recoverable, and even when a wipe is done properly, there's usually **no trustworthy evidence** of it.

Companies and e-waste recyclers need more than a promise. They need proof they can show an auditor.

## What makes this different

| Typical wipe tools | Secure Data Wiper |
|---|---|
| Erase data, then you take their word for it | Generates a **signed wipe certificate** (PDF + JSON) |
| Certificates can be edited or faked | Certificates are **SHA-256 hashed**, so any change is detectable |
| No way for a third party to check | Built-in **verification API** validates signatures and log integrity |
| Often all-or-nothing | **Selective** file/folder wipe *or* **full-disk** sanitization |
| Ad-hoc methods | Follows **NIST SP 800-88** media sanitization guidelines |

## Features

- 🗂️ **Selective wipe:** securely erase specific files or folders
- 💽 **Full-disk sanitization:** overwrite and secure-erase whole drives
- 📜 **Auto-generated certificates:** PDF for humans, JSON for systems
- 🔐 **Tamper-resistant:** SHA-256 hashing ties each certificate to its wipe log
- ✅ **Verification API:** check any certificate's authenticity and log integrity
- 🖥️ **Cross-platform:** Windows and Linux
- 📏 **NIST SP 800-88 compliant** wiping methods

## How it works

```
 Select target  →  Wipe (overwrite / secure erase)  →  Log the operation
                                                              ↓
   Verify via API  ←  Certificate (PDF + JSON)  ←  Hash with SHA-256
```

1. You choose what to wipe (files, folders, or a full disk).
2. The engine overwrites or secure-erases it following NIST SP 800-88.
3. Every step is logged, and the log is hashed with SHA-256.
4. A certificate is generated as a PDF and JSON.
5. Anyone can submit the certificate to the verification API to confirm it hasn't been altered.

## Quick start

```bash
# Clone
git clone https://github.com/Aqdas-Mirza/secure-data-wiper.git
cd secure-data-wiper

# Install
npm install            # [confirm: your actual install command]

# Run
npm start              # [confirm: your actual run command]
```

> ⚠️ **Wiping is irreversible.** Test on throwaway files or a virtual machine first. Full-disk wiping needs admin/root privileges.

## Example: verifying a certificate

```bash
curl -X POST http://localhost:PORT/verify \
  -H "Content-Type: application/json" \
  -d @certificate.json
```

```json
{ "valid": true, "logIntegrity": "intact" }
```
<!-- Replace with your real endpoint and response -->

<!-- ## Sample certificate -->

<!-- ![certificate](./docs/certificate.png) -->
<!-- Add a screenshot of a generated PDF certificate. This is your most memorable visual. -->

## Tech stack

Node.js · PDFKit · SHA-256 (crypto) · [add: framework, OS-level commands used]

## Who is this for?

- Organizations retiring old devices
- E-waste recyclers who need to prove data was destroyed
- Anyone who wants verifiable deletion, not just deletion

## Roadmap

- [ ] [your next idea, e.g. web dashboard for certificate lookup]
- [ ] [e.g. digital signatures with public/private keys]
- [ ] [e.g. macOS support]

## Author

**Aqdas Mirza**, B.Tech CS · Full-Stack Developer
[LinkedIn](#) · [GitHub](https://github.com/Aqdas-Mirza) · [Email](aqdasmirza2003@gmail.com)

---

⭐ If this was useful, star the repo.
