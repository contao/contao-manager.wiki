# Strato

* Webseite: <https://www.strato.de/>
* PHP-Pfad: `/opt/RZphp{major}{minor}/bin/php-cli` (Shared Hosting)
* PHP-Pfad: `/usr/bin/php{major}{minor}` (Managed Server)

## Anmerkungen

Bei Strato fehlt in allen Shared-Hosting-Paketen die `intl`-Extension, die für den Betrieb von Contao 4 benötigt wird. Nach letzter Aussage des Strato-Supports wird die Extension auch nicht hinzugefügt.

Ergänzung: Die PHP `intl`-Extension scheint inzwischen verfügbar zu sein (zumindest unter PHP 7.2).

Status 27.06.2018: Contao 4.4.20 ohne Probleme via Contao Manager 1.0.1 und Composer Cloud Resolver unter PowerWeb Basic und PHP Version 7.1.1 installiert.

Hinweis:
Es empfiehlt sich den Cloud Resolver nicht zu installieren, da es hier in dem Power Web Basic-Paket Probleme gibt. Außerdem ist es wichtig, die Composer.lock zusammen mit dem Befehl: `php composer.phar install --ignore-platform-reqs` statt `php composer.phar install` zu installieren.