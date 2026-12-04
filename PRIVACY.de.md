# Datenschutzerklärung JASPE PDF

Stand: 4. Dezember 2026 · [English](PRIVACY.md)

Verantwortlich: Lucas Damme, OxFaTech Computer Services, E-Mail: support@oxfatech.de.
Anschrift siehe Kontaktangaben unter https://oxfatech.de.

## Kurz gesagt

JASPE PDF ist ein Programm zum Ansehen, Bearbeiten und Signieren von PDF-Dateien auf dem eigenen
Rechner. Es sammelt keine Daten, hat keine Werbung, keine Analyse- oder Nutzungsstatistik und kein
Benutzerkonto. Dokumente verlassen den Rechner nicht.

## Was auf dem Rechner gespeichert wird

Nur lokal, im Benutzerprofil: unter Linux in `~/.config/jaspe`, unter Windows in
`%APPDATA%\OxFaTech\JASPE`, in der Version aus dem Microsoft Store im Ordner der App, in der
portablen Version in ihrem Ordner `Daten`:

- Einstellungen und die Liste zuletzt geöffneter Dateien (abschaltbar),
- Signaturvorlagen, eigene Signaturgründe und Zertifikate; private Schlüssel nur verschlüsselt,
- auf Wunsch das Passwort eines Zertifikats im Passwortspeicher des Systems (GNOME Keyring oder
  KWallet unter Linux; Windows-Anmeldeinformationen, Windows Hello oder Sicherheitsschlüssel unter
  Windows),
- nach einem Absturz ein Fehlerbericht mit Fehlermeldung, Programmstelle und Version. Er wird nicht
  verschickt; nur wer ihn selbst per E-Mail sendet, übermittelt ihn.

Vorlagen, Gründe, Zertifikate und die Liste zuletzt geöffneter Dateien lassen sich in den
Einstellungen löschen, gemerkte Passwörter mit „Passwort vergessen“. Beim Deinstallieren der Version
aus dem Microsoft Store entfernt Windows ihren Ordner mit allem darin; nach dem Deinstallieren der
anderen Versionen bleibt der oben genannte Ordner und lässt sich von Hand löschen.

## Verbindungen ins Internet

Netzwerkzugriffe sind ab Werk ausgeschaltet. Nur wenn sie in den Einstellungen erlaubt sind und eine
Signaturvorlage einen Zeitserver nutzt, fragt JASPE beim Signieren diesen Zeitserver nach einem
Zeitstempel (RFC 3161). Übermittelt wird dabei nur ein Prüfwert (Hash) der Signatur und eine Zufallszahl,
nicht das Dokument. Voreingestellt ist der Zeitserver von DigiCert (timestamp.digicert.com); er lässt
sich ändern. Wie jeder Server sieht der Zeitserver dabei die IP-Adresse; für ihn gilt die
Datenschutzerklärung seines Betreibers.

Links in PDF-Dateien öffnet JASPE nicht selbst: Nach Rückfrage (abschaltbar) übergibt es sie an den
Browser oder das Mailprogramm des Systems.

## Download und Updates

Für Kauf, Download und Updates über den Microsoft Store gilt die Datenschutzerklärung von Microsoft.
Der Anbieter erhält von Microsoft nur zusammengefasste Zahlen (etwa Downloads und Abstürze), keine
Daten, die einzelne Personen erkennen lassen. Für Downloads von GitHub gilt die Datenschutzerklärung
von GitHub.

## Ihre Rechte

Da der Anbieter keine personenbezogenen Daten über die App erhält, gibt es dort nichts auszukunften
oder zu löschen. Für Fragen, auch zu einer E-Mail an den Support: support@oxfatech.de. Sie haben
das Recht, sich bei einer Datenschutzaufsichtsbehörde zu beschweren.
