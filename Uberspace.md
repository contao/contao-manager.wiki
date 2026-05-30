# Uberspace

* Webseite: <https://uberspace.de/>
* [Anleitung für Uberspace 7](https://lab.uberspace.de/guide_contao.html)
* [Anleitung für Uberspace 8](https://u8lab.uberspace.de/guide_contao/)
* PHP-Pfad Uberspace 7: `/usr/bin/php` 
* PHP-Pfad Uberspace 8: `/usr/bin/php`

## Unterstützte Pakete

* [Uberspace 7, 8](https://uberspace.de/)

## Anmerkungen

Das Memory-Limit von 1 GB greift auch für Prozesse auf der Konsole (Contao Manager).

### Memory Limit

Falls das Memory Limit für das Auflösen der Paketabhängigkeiten (oder für andere speicherintensive Composer-Operationen) nicht ausreichen sollte, kann das Limit über den zusätzlichen CLI Parameter `-d memory_limit=…` explizit festgelegt werden, z. B.

```
php -d memory_limit=-1 composer update
```
bzw.
```
php -d memory_limit=-1 web/contao-manager.phar.php composer update
```