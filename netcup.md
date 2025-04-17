# netcup

* Webseite: <https://www.netcup.de/>
* PHP-Pfad: `/usr/local/php{major}{minor}/bin/php`

## Unterstützte Pakete

* [Webhosting 2000, 4000, 8000](https://www.netcup.de/hosting/)

## Anmerkungen

17.04.2025

PHP-Einstellungen der Domain müssen kontrolliert werden. open_basedir muss auf `{WEBSPACEROOT}{/}{:}{TMP}{/}{:}{/}var{/}lib{/}php{/}sessions` eingestellt sein.

***


Der Contao Manager funktioniert auch mit den alten Tarifen "WebExpert M" und "WebExpert S" (getestet mit wenigen Abhängigkeiten).

Im **netcup Webhosting Control Panel (WCP)** muss in den **PHP-Einstellungen** der betreffenden Domain ggf. die folgende Einstellung im Dropdown-Menü gewählt werden, damit der Contao Manager das für den Betrieb der Applikation notwendige Verzeichnis `contao-manager/` im Contao Rootverzeichnis erstellen kann:

**open_basedir**: `{WEBSPACEROOT}{/}{:}{TMP}{/}{:}{/}var{/}lib{/}php5{/}sessions`

Damit die Funktion `proc_open` zur Verfügung steht, muss in den PHP-Einstellungen das Feld **disable_functions** leer sein.
## **Nachtrag vom 13.01.2020:**
Seit Januar 2020 kann das Feld "disable_functions" im Plesk-Panel nicht mehr konfiguriert werden. Es ist Verbindung mit dem Netcup-Support notwendig wenn etwas umgestellt werden muss.

### Memory Limit

Falls das Memory Limit für das Auflösen der Paketabhängigkeiten (oder für andere speicherintensive Composer-Operationen) nicht ausreichen sollte, kann das Limit über den zusätzlichen CLI Parameter `-d memory_limit=…` explizit festgelegt werden, z. B.

```
/usr/local/php72/bin/php -d memory_limit=4G composer.phar update
```
bzw.
```
/usr/local/php72/bin/php -d memory_limit=4G web/contao-manager.phar.php composer update
```