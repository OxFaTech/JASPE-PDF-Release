# Privacy policy of JASPE PDF

As of December 4, 2026 · [Deutsch](PRIVACY.de.md)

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

Network access is off by default. Only if it is allowed in the settings and a signature template uses
a time server does JASPE ask that time server for a time stamp (RFC 3161) when signing. Only a check
value (hash) of the signature and a random number are sent, never the document. The preset time server
is DigiCert's (timestamp.digicert.com); it can be changed. Like any server, the time server sees your
IP address; its operator's privacy policy applies to it.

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
