# Privacy policy of JASPE PDF

As of December 22, 2026 · [Deutsch](PRIVACY.de.md)

Responsible: Lucas Damme, OxFaTech Computer Services, email: support@oxfatech.de.
Postal address: see the contact details at https://oxfatech.de.

## In short

JASPE PDF is a program to view, edit and sign PDF files on your own computer. It collects no data,
shows no ads, has no analytics or usage statistics and no user account. Documents do not leave your
computer.

## What is stored on your computer

Only locally, in your user profile: on Linux in `~/.config/jaspe`, on Windows in
`%APPDATA%\OxFaTech\JASPE`, in the Microsoft Store version in the folder of the app, in the portable
version in its folder `Daten`:

- settings and the list of recently opened files (can be turned off),
- signature templates, your own signing reasons and certificates; private keys only encrypted,
- if you choose so, the password of a certificate in the system's password store (GNOME Keyring or
  KWallet on Linux; Windows Credential Manager, Windows Hello or a security key on Windows),
- after a crash, an error report with the error message, the place in the program and the version.
  It is not sent anywhere; it is only transmitted if you email it yourself.

Templates, reasons, certificates and the list of recent files can be deleted in the settings,
remembered passwords with "Forget password". Uninstalling the Microsoft Store version makes Windows
remove its folder with everything in it; after uninstalling the other versions, the folder named
above stays and can be deleted by hand.

## Connections to the internet

JASPE goes online only in the following cases. Documents or their contents are never sent.

**Time stamps when signing.** Off by default. Only if “Allow network access” is on in the settings
and a signature template uses a time server does JASPE ask that time server for a time stamp (RFC
3161) when signing. Only a check value (hash) of the signature and a random number are sent. The
preset time server is DigiCert's (timestamp.digicert.com); it can be changed.

**Text recognition for scans.** Improving scanned pages needs recognition files once (about 190 MB).
JASPE asks first and downloads them from GitHub (github.com/OxFaTech/JASPE-PDF-Release) only if you
agree. The recognition itself then runs on your own computer.

**Dictionaries for scans.** To check words read with doubt, JASPE can download the German and
English dictionaries of LibreOffice (about 5 MB, raw.githubusercontent.com). This happens only if
you agree when improving pages, or with the “Load” button in the settings. It also works without
them.

The two downloads for scans do not depend on the setting “Allow network access”, only on your
agreement each time.

Like any server, these servers see your IP address. The time server operator's privacy policy
applies to the time server, GitHub's to the downloads.

JASPE does not open links in PDF files itself: after asking (can be turned off) it hands them to the
system's browser or mail program.

## Downloads and updates

Microsoft's privacy statement applies to purchase, download and updates through the Microsoft Store.
The provider only receives aggregated figures from Microsoft (such as downloads and crashes), no data
that identifies individual people. For downloads from GitHub, GitHub's privacy statement applies.

## Your rights

As the provider receives no personal data through the app, there is nothing to disclose or delete
there. For questions, including about an email to support: support@oxfatech.de. You have the right to
lodge a complaint with a data protection supervisory authority.
