# linevast

* Webseite: <https://linevast.de/>
* PHP-Pfad: `/opt/alt/php{major}{minor}/usr/bin/php`

## Unterstützte Pakete

* [Business](https://linevast.de/angebote/webspace-mieten.html)

## Anmerkungen

Zu schaffende Voraussetzungen:
1. Lege ein Verzeichnis `web` unterhalb von `public_html` an.
2. Bitte linevast, den Document Root auf das Verzeichnis `web` zu legen.
3. Kopiere den Contao-Check und die `contao-manager.phar.php` in das Verzeichnis `web`.
4. Contao wird dann durch den Contao-Manager eine Ebene über `web` installiert.

Der DocumentRoot für die Hauptdomain kann nur über den support geändert werden. Für subdomains gibt es einen passenden Dialog.

PHP ist wählbar von 4.4 bis 7.4.

DB ist MariaDB 10.3.22.

**Stand 11.11.2020:**
Den Docroot für Subdomains kann man selbst im Kundencenter anpassen. Nicht jedoch für Domains.