# Hostpoint

* Webseite: <https://www.hostpoint.ch>
* PHP-Pfad: `/usr/local/php{major}{minor}/bin/php`

## Unterstützte Pakete

* [Standard, Smart, Business](https://www.hostpoint.ch/webhosting/webhosting.html)

## Anmerkungen

Folgende Werte können in die .user.ini Datei (im root Verzeichnis) geschrieben werden, um die Limiten zu erhöhen:
`memory_limit = 1024M`
`post_max_size = 256M`
`max_execution_time = 180`
`max_input_time = 120`

`opcache.revalidate_freq=0`
wird für die Erweiterung contao-url-rewrite benötigt. Ansonsten gibt es den Fehler «Failed to remove file… »

Supportnachricht vom 19.12.2023:
> Die Anpassung von max_allowed_packet & innodb_page_size ist ab einem Flex M Server möglich, auf einem Shared Hosting ist dies leider nicht möglich.
> Derzeit wird ein Webhosting Standard für 15.90CHF/Monat bezogen.
Der benötigte Flex Server M würde sich auf 170CHF/Monat belaufen.<br>
Edit: Wahrscheinlich ist es 17.90/Monat und der Support hatte sich geirrt oder vertippt.

## Fehlermeldungen
### Fehlermeldung nach Datenbank-Update 
`ALTER TABLE tl_module ADD rsts_thumbs_height VARCHAR(64) CHARACTER SET ascii DEFAULT \'1x1\' NOT NULL COLLATE ``ascii_bin`

Supportnachricht von RockSolid:
> Navigieren Sie bitte in phpMyAdmin zur Tabelle `tl_module` und klicken dort auf den Reiter „Struktur“. Ganz unten links finden Sie den Informations-Bereich „Speicherplatzverbrauch“ an dessen Ende sich der Link „Optimiere Tabelle“ befindet. Nachdem Sie diese Optimierung durch Klick auf den Link durchgeführt haben, sollte das Datenbankupdate über den Manager wieder wie gewohnt funktionieren.

Nach der Optimierung der Tabelle gab es keine Fehlermeldung mehr.