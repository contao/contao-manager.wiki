# All-Inkl

* Webseite: <https://all-inkl.com/>
* PHP-Pfad: `/usr/bin/php{major}{minor}`

## Unterstützte Pakete

* [all-inkl Privat](https://all-inkl.com/webhosting/)
* [all-inkl PrivatPlus](https://all-inkl.com/webhosting/)
* [all-inkl Premium](https://all-inkl.com/webhosting/)
* [all-inkl Business](https://all-inkl.com/webhosting/)

## Anmerkungen

### all-inkl Privat

Der Tarif hat nur 64 MB RAM, weswegen der Contao-Manager nach kurzer Zeit die Arbeit verweigert. Nach dem Anlegen einer `web/.htaccess` mit dem Inhalt `php_value memory_limit 512M` klappte es mit dem Contao-Manager und Contao wurde installiert. Allerdings ließ sich das Contao Installtool nicht aufrufen, da die `.htaccess` nicht überschrieben wurde. Aus der ZIP-Datei von Contao habe ich deshalb die `.htaccess` auf den Server kopiert und am Anfang die Zeile `php_value memory_limit 512M` hinzugefügt. Danach lief das Contao Installtool. Auch die Installation eines weiteren Bundles mit dem Contao Manager klappte dank der neuen Composer Cloud (aktiv seit 7.6.18).

### Memory Limit

Es empfiehlt sich bei Composer-Operationen das `memory_limit` manuell als Parameter zu übergeben, also bspw.:

```
/usr/bin/php7.1 -d memory_limit=3G …
```