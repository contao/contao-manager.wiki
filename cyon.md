# cyon

* Webseite: <https://www.cyon.ch/>
* PHP-Pfad: `/opt/alt/php{major}{minor}/usr/bin/php`

## Unterstützte Pakete

* [Single, Double, Triple](https://www.cyon.ch/webhosting/)
* [Speedserver](https://www.cyon.ch/speedserver/)
* [Agencyserver](https://www.cyon.ch/agencyserver/)


## Konfiguration des Hostings

### PHP-Einstellungen anpassen

Damit der Contao Manager verwendet werden kann, muss die PHP-Funktion `proc_open` und `proc_close` aktiviert werden.

### Zielordner der Domain

Der Zielordner der Domain muss auf den Unterordner `web` in `public_html` konfiguriert werden. Contao kann auch in einen Unterordner installiert werden, dann ist der Pfad entsprechend anzupassen.

