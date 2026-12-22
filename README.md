<p align="center"><img src="banner.png" alt="Jadex Vault by NexForge Labs: the team password manager you host yourself" width="100%"></p>

# Jadex Vault: self-hosted team password manager for Windows and Linux

**Jadex Vault is a zero-knowledge, self-hosted team password manager.** It runs on your own server, so your passwords stay on your computer, encrypted, and never pass through anyone else's cloud. Teams share logins by team and role, and every open is logged in an audit log.

It installs on **Windows** and **Linux (Debian, Ubuntu)**, and comes with a **browser extension** for **Chrome and Edge** that fills and saves logins.

**Free for 7 days with every feature, up to 15 people and 100 passwords. No card needed.**

[Quick start](#quick-start) · [Downloads](#downloads) · [Windows warning](#windows-says-unknown-publisher) · [Plans and prices](https://jadexvault.com/pricing.html) · [Help](https://jadexvault.com/docs/)

> This repository holds **downloads only**, not source code.

## What you get

- **Team password vault.** Share logins with teams and roles, with every open logged.
- **Unlimited people and passwords** on every paid plan.
- **Two-step sign-in (2FA) and passkeys** for your people.
- **Single sign-on (SAML) and directory sync** on the Unlimited and Lifetime plans.
- **Backups and an audit log** on every plan.
- **Browser extension** for Chrome and Edge: auto-fill, save and update offers.
- **Infrastructure tools** on the Unlimited plan: SSH terminal and file transfer in the browser, remote screens, session recording, scheduled commands, and a network and device manager.
- **Your server, your data.** One program, one data folder, no cloud account needed.

**System requirements:** Windows 64-bit, or Debian or Ubuntu 64-bit (amd64). A modern browser (Chrome, Edge or Firefox) to open the vault.

## Quick start

Pick your system. Each command downloads the file, **checks it against the published checksum**, and only then starts the install. If the check fails, nothing is installed.

### Windows

Open PowerShell and run:

```powershell
$v = "3.16.0"; $u = "https://github.com/jessopradesh-cell/jadexvault-releases/releases/download/v$v"; $d = "$env:TEMP\jadexvault"
New-Item -ItemType Directory -Force $d | Out-Null
Invoke-WebRequest "$u/JadexVault-Setup-v$v.exe" -OutFile "$d\JadexVault-Setup-v$v.exe"
Invoke-WebRequest "$u/SHA256SUMS-v$v.txt" -OutFile "$d\SHA256SUMS.txt"
$want = (((Get-Content "$d\SHA256SUMS.txt") -match "Setup") -replace ' .*', '')
$got  = (Get-FileHash "$d\JadexVault-Setup-v$v.exe" -Algorithm SHA256).Hash.ToLower()
if ($got -eq $want) { Start-Process "$d\JadexVault-Setup-v$v.exe" } else { Write-Error "The checksum does not match. Do not install this file." }
```

### Linux (Debian, Ubuntu)

```bash
v=3.16.0; u=https://github.com/jessopradesh-cell/jadexvault-releases/releases/download/v$v
cd /tmp && curl -fLO "$u/jadexvault_${v}_amd64.deb" -O "$u/SHA256SUMS-v$v.txt"
grep "amd64.deb" "SHA256SUMS-v$v.txt" | sha256sum -c - && sudo apt install "./jadexvault_${v}_amd64.deb"
```

### Then open the vault

1. Open **https://localhost:7777** in your browser.
2. The first visit shows a certificate warning, because the vault makes its own certificate. Choose **Advanced**, then **Continue**. You can add a free trusted certificate later in **Settings**.
3. Create your administrator account and start your 7-day trial.
4. To keep going after the trial, buy a plan at [jadexvault.com/pricing](https://jadexvault.com/pricing.html), then open **Settings, Licence** in the app, enter the same e-mail, and type the 6-digit code we send you.

### Browser extension

Download `JadexVault-Extension-v3.16.0.zip` from the release and follow the steps on the [extension page](https://jadexvault.com/install.html). It fills and saves logins from your vault.

## Downloads

| File | For | What it is |
|---|---|---|
| `JadexVault-Setup-v3.16.0.exe` | Windows | Installer for the vault server and app |
| `jadexvault_3.16.0_amd64.deb` | Debian, Ubuntu | Package for Linux servers |
| `JadexVault-Extension-v3.16.0.zip` | Chrome, Edge | Browser extension |
| `SHA256SUMS-v3.16.0.txt` | Everyone | Checksums of the files above |
| `NexForge-Labs-CodeSigning.cer` | IT teams | Our public signing certificate |
| `IT-ALLOWLIST-v3.16.0.md` | IT teams | What to approve in a company network |

Docker and a ready-made virtual machine are coming soon.

## Windows says "Unknown publisher"

The Windows files are signed by **NexForge Labs**. The certificate is our own, not one from a public authority, so Windows does not know the publisher yet, and SmartScreen may show **"Windows protected your PC"**. This is expected.

1. Check the checksum (the Quick start above does it for you).
2. Click **More info**, then **Run anyway**.

Our certificate's SHA-256 fingerprint, for IT teams that want to allow it:

```
2C:23:FE:EF:3E:0E:34:B1:79:4E:1E:B0:7B:F2:7F:D3:D2:6B:B6:E1:F7:ED:6B:FD:49:28:58:74:13:75:87:C3
```

## Check a download yourself

Windows: `Get-FileHash .\JadexVault-Setup-v3.16.0.exe -Algorithm SHA256`

Linux: `sha256sum jadexvault_3.16.0_amd64.deb`

The result must match `SHA256SUMS-v3.16.0.txt`. Each release also carries a release signature. Jadex Vault checks that signature before it tells an administrator about an update.

## Update, uninstall and your data

- **Update (Windows):** run the new installer over the old one. Your vault and licence are kept.
- **Update (Linux):** `sudo apt install ./jadexvault_<version>_amd64.deb`.
- **Uninstall:** Windows, in **Settings, Apps**; Linux, `sudo apt remove jadexvault`. Back up your data folder first.
- **Where is my data?** In the `JadexVault` folder inside the Windows user's profile that installed it (for example `C:\Users\Anna\JadexVault`). The database is `jadexvault.db`. The passwords in it are encrypted.

## Frequently asked questions

**Is Jadex Vault free?**
You can try every feature free for 7 days, with up to 15 people and 100 passwords. After that you choose a plan: Starter, Unlimited or Lifetime. See [plans and prices](https://jadexvault.com/pricing.html).

**Is it open source?**
No. These downloads are compiled programs, and this repository holds no source code.

**Does the server need the internet?**
It checks and renews its licence online about every 30 days. A server with no internet can use an **offline licence** instead (Settings, Licence).

**Where are my passwords stored?**
Only on your own server. Jadex Vault does not keep a copy in any cloud.

**Which browsers does the extension support?**
Chrome and Edge.

**How do I move the licence to a new computer?**
Use **Settings, Licence** on the old server to release it, then activate on the new one with the same e-mail.

## Help

- Documents: [jadexvault.com/docs](https://jadexvault.com/docs/)
- Your account, plans and invoices: [jadexvault.com/account](https://jadexvault.com/account.html)
- Questions: support@jadexvault.com
- [Terms](https://jadexvault.com/terms.html) · [Privacy](https://jadexvault.com/privacy.html) · [Refund policy](https://jadexvault.com/refund.html)

Jadex Vault is made by **NexForge Labs**.
