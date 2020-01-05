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

PHP ist wählbar von 4.4 bis 7.3.

DB ist MariaDB 10.3.18.

Für subdomains gibt es die folgende Restriktion:
Der Document Root wird - Vorgabe von linevast - immer mit dem Namen der subdomain enden. 
Für Contao muss der Document Root aber immer auf ein Verzeichnis namens `web` zeigen. 
Das lässt sich nur in Einklang bringen, wenn man die subdomain `web` nennt. Somit kann man real nur diese eine subdomain unter linevast mit Contao verwenden.