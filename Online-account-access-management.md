## 1. Password Management

Ideal way to store passwords for all accounts would be, of course, to keep remember them, and never write it down in physical or digital form. However as in practice there are so many of them, it's best to use a **password manager** as it store encrypted list of your passwords.
I prefer **offline** password managers (for example KeePassXC) as storing passwords online doesn't sound safe enough to me.

### 1.1. Password Creation
- Use **strong, unique passwords** for every account.
- Avoid reused or patterned passwords.
- Generate passwords using an **offline password manager** (e.g., **KeePassXC**).

### 1.2. Password Storage
- Store passwords in an **encrypted offline database** (e.g., KeePassXC `.kdbx` file).
- Maintain **three secure backups** of the password database:
  1. **Local PC** (main access)
  2. **File server** (controlled environment)
  3. **Offline media** (e.g., encrypted USB flash drive or offline backup server)

### 1.3. Backup Security
- All backup locations must be **physically controlled** by you.
- Use **strong encryption algorithms** only (e.g., **AES-256**, **ChaCha20**).
- **Do not** use deprecated or compromised algorithms such as **3DES**, **MD5**, or **SHA-1**.
- Some algorithms are cryptographically stronger `AES128` < `AES256` than others.

---

## 2. Two-Factor Authentication (2FA)

The next step to furthermore increase safety of your offline account is by using 2FA (two factor authentication) methods. However note that if you lose your device you 

### 2.1. Recommended Methods
- Prefer **open-source and privacy-oriented authenticators**, e.g., **2FAS**, **Aegis Authenticator**, or **AuthenticatorPro**.
- Avoid cloud-synced or closed-source apps that may leak metadata.

### 2.2. Recovery Codes Management
- Backup **2FA recovery codes** in a **separate encrypted database** from your password database.
- This recovery database should be:
  - Stored in a **local Git repository**
  - **Version controlled** to prevent accidental loss during modification
  - Replicated to **two encrypted USB flash drives**
  - Optionally **pushed to a private GitHub repository** (encrypted content only)

---

## 3. Recovery Database Workflow

```mermaid
flowchart TD
    A[Generate Recovery Codes] --> B[Store in Encrypted Database]
    B --> C[Initialize Local Git Repository]
    C --> D[Commit & Version Control Changes]
    D --> E[Copy Repo to USB #1]
    D --> F[Copy Repo to USB #2]
    E --> G[Push Encrypted Repo to Private GitHub]
    F --> G
```
