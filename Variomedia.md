# Variomedia

* Webseite: https://www.variomedia.de
* PHP-Pfad: `/vrmd/webserver/php{major}{minor}/bin/php` (Shared servers)

## Unterstützte Pakete

* Alle (siehe <https://www.variomedia.de/hosting/cms/>)


## Hinweise
In the webspace configuration, different PHP versions can be configured. Version 7.3 is default as of July 2020, but 5.6, 7.0, 7.1, 7.2 and 7.4 are supported.
[See PHP at Variomedia](https://www.variomedia.de/faq/Wie-kann-ich-eine-bestimmte-PHP-Version-auswaehlen/article/193) for more information


Die PHP-Funktion `allow_url_fopen` ist standardmäßig deaktiviert.
Zum Aktivieren im Verzeichnis _/web_ eine Datei namens `php.ini` anlegen, die folgenden Inhalt hat: `allow_url_fopen=1`
(siehe <https://www.variomedia.de/faq/Wie-lade-ich-externe-URLs-mittels-fopen/article/187>)