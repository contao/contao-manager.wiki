# hostNET

* Webseite: <https://hostnet.de/>
* PHP-Pfad: `/usr/local/bin/php`

## Unterstützte Pakete

Aufgrund des "Managed-Root"-Ansatzes sollten alle angebotenen Pakete problemlos laufen.

* [Managed Root Cloud](https://www.hostnet.de/managed-root-cloud.html)
* [Managed Root Server](https://www.hostnet.de/dedicated-managed-root-server.html)
* [Agentur Server](https://www.hostnet.de/agentur-server.html)

## Installation ohne Konsole

Ohne Konsole könnt Ihr die Oberfläche "easyTecc" nutzen.

Hier legt Ihr erst eine neue Domain an, ohne den DocumentRoot direkt auf das `/web`-Verzeichnis zu setzen. Damit sind dann die FTP-Einstellungen bereits sinnvoll gesetzt.

Danach öffnet Ihr noch einmal die Domain und setzt den DocumentRoot auf das spätere `/web`-Verzeichnis um und kopiert den Manager wie gewohnt per FTP.
