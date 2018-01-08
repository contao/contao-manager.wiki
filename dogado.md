# dogado

* Webseite: <http://www.dogada.de/>
* PHP-Pfad: `/opt/plesk/php/{major}.{minor}/bin/php`

## Unterstütztes Paket
* [WEB XL 2.0](https://www.dogado.de/webhosting/)

## Anmerkungen

Der Contao Manager funktioniert sauber inkl. Erweiterungen installieren bei dem SSD-Hostingspaket "WEB XL 2.0".
Andere Hostingpakete von dogado sind nicht getestet.

MySQL-Info: Bei dogado SSD-Webhosting wird "innodb_large_prefix" nicht unterstützt und kann laut Support zur Zeit auch nicht aktiviert werden. Es muss wie auf "https://github.com/contao/managed-edition#innodb-large-prefix" beschrieben verfahren werden bei der Installation von Contao 4.5.1. Der Zeichensatz kann allerdings auf "utf8mb4-unicode" in phpMyadmin bei dogado eingestellt werden bei den einzelnen Datenbanken.