# WebhostOne

* Webseite: <https://www.webhostone.de/>
* PHP-Pfad: `/usr/bin/php{major}{minor}`

## Anmerkung vom 03.10.2025
Bei den alten Hosting-Paketen kommt es zu Problemen beim Setzen der korrekten Datei-Berechtigungen. Empfohlen werden die neuen Hosting-Pakete mit NextGen-Adminpanel. Hier treten diese Probleme nicht mehr auf, da der Apache-Prozess direkt vom jeweiligen User gestartet wird. Die Pakete befinden sich derzeit noch in der Beta-Phase und müssen über den Support angefragt werden.

## Anmerkungen
Die RAM-Power des Pakets "Single-App" reicht für Operationen via Contao Manager (ohne Cloud Resolver) bzw. Composer leider nicht mehr aus.

Bei sehr alten Bestandskunden kann es passieren, dass veraltete Konfigurationseinstellungen in der php.ini definiert sind, die von neueren PHP-Versionen nicht unterstützt werden. Daher kommt es beim Ausführen aktueller PHP Binaries zu Fehlermeldungen. Wenn der Contao Manager angibt, die Binary nicht finden zu können, hilft es eventuell, [folgende Konfigurationseinstellungen im AdminPanel](https://www.webhostone.de/de/faq-programmiersprachen/wie-kann-ich-meine-php-ini-eintragungen-%C3%A4ndern.html) einzutragen (eventuell sind weitere Einträge nötig):

```ini
magic_quotes_gpc = Off
magic_quotes_runtime = Off
magic_quotes_sybase = Off
allow_call_time_pass_reference = Off
```

## Einrichten einer Subdomain
Stand: 25.07.2025 – Adminpanel 2.0

**Einstellungen:**
- Subdomain-Typ: Expert
- Basisordner: `contao5` (Pfad zum Contao-Hauptverzeichnis, ohne public)
- Autosubdomain: Nein
- Reiter “Umleitung”:
  - Option: Kein Flag setzen
  - Weiterleitungspfad: `/public/`
- ggf. im DNS noch die Subdomain eintragen

Wenn es nach der Installation zu Darstellungsfehlern kommt, dann ggf. die Berechtigungen im Dateisystem noch mal prüfen und anpassen.