# dogado

* Webseite: <https://www.dogado.de/>
* PHP-Pfad: `/opt/plesk/php/{major}.{minor}/bin/php`

## Unterstütztes Paket
* [WEB XL 2.0](https://www.dogado.de/webhosting/)

## Anmerkungen

Der Contao Manager funktioniert sauber inkl. Erweiterungen installieren bei dem SSD-Hostingpaket "WEB XL 2.0".
Andere Hostingpakete von dogado sind nicht getestet.

Contao 4.5.1-MySQL-Info: Bei dogado SSD-Webhosting wird "innodb_large_prefix" nicht unterstützt und kann laut Support zur Zeit auch nicht aktiviert werden. Es muss wie auf "https://github.com/contao/managed-edition#innodb-large-prefix" beschrieben verfahren werden inkl. den Einträgen `charset: utf8` und `collate: utf8_unicode_ci` bei der Installation von Contao 4.5.1, damit es beim Aktualisieren der Datenbank nicht zu Fehlern kommt. Der Zeichensatz der MySQL-Datenbank kann auf "utf8mb4-unicode" in phpMyAdmin bei dogado eingestellt werden bei den einzelnen Datenbanken, was aber nichts bringt, da der utf8-Zeichensatz verwendet werden muss, damit es nicht zu Fehlern kommt bei der Datenbankaktualisierung.

Update 21.04.2019: Dogado unterstützt neuerdings "innodb_large_prefix", auf MySQL 5.7.