# linevast

* Webseite: <https://linevast.de/>
* PHP-Pfad: `/opt/alt/php{major}{minor}/usr/bin/php`

## Unterstützte Pakete

* [Business](https://linevast.de/angebote/webspace-mieten.html)

## Anmerkungen

Zu schaffende Voraussetzungen:
1. Lege ein Verzeichnis web auf der gleichen Ebene wie die vorhandene public_html an.
2. Bitte linevast, den Document Root auf dieses Verzeichnis web zu legen.
3. Kopiere den Contao-Check und die `contao-manager.phar.php` in das Verzeichnis web.
4. Contao wird dann durch den Contao-Manager eine Ebene über web installiert.
5. Lösche nach Aufforderung durch den Contao-Manager alle genannten Verzeichnisse auf der ebene über web. 

PHP ist wählbar von 4.4 bis 7.3.

DB ist MariaDB 10.3.18.