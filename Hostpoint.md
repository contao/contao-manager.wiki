# Hostpoint

* Webseite: <https://www.hostpoint.ch>
* PHP-Pfad: `/usr/local/php{major}{minor}/bin/php`

## Unterstützte Pakete

* [Standard, Smart, Business](https://www.hostpoint.ch/webhosting/webhosting.html)

## Anmerkungen

Folgende Werte können in die .user.ini Datei (im root Verzeichnis) geschrieben werden, um die Limite zu erhöhen:
`memory_limit = 1024M`
`post_max_size = 256M`
`max_execution_time = 180`
`max_input_time = 120`

`opcache.revalidate_freq=0`
Wird für die Erweiterung contao-url-rewrite benötigt. Ansonsten gibt es den Fehler «Failed to remove file… »

Laut Support kann 'max_allowed_packet' von Seiten Hostpoint nicht erhöt werden.