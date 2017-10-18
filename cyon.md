# cyon

* Webseite: <https://www.cyon.ch/>
* PHP-Pfad: `/opt/alt/php{major}{minor}/usr/bin/php`

## Unterstützte Pakete

* [Single, Double, Triple](https://www.cyon.ch/webhosting/)
* [Speedserver](https://www.cyon.ch/speedserver/)
* [Agencyserver](https://www.cyon.ch/agencyserver/)

## Konfiguration des Hostings

### PHP-Einstellungen anpassen

Damit der Contao Manager verwendet werden kann, muss die PHP-Funktion `proc_open` und `proc_close` im [my.cyon](https://my.cyon.ch/) aktiviert werden.

![PHP Einstellungen](images/cyon-php-config.png)

### Zielordner der Domain

Der Zielordner der Domain muss auf den Unterordner `web` in `public_html` konfiguriert werden. Contao kann auch in einen Unterordner installiert werden, dann ist der Pfad entsprechend anzupassen.

![Cyon Domain Root](images/cyon-domain-root.png)

Im nachfolgenden Popup kann der neue Pfad eingegeben werden.

![Cyon Domain Popup](images/cyon-domain-popup.png)
