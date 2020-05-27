# easyname

* Webseite: <https://www.easyname.at/>
* PHP-Pfade:
  * `/usr/bin/php{major}`
  * `/usr/bin/php{major}{minor}`

## Nicht unterstützte Pakete

* [Large, Unlimited](https://www.easyname.at/de/hosting)

## Anmerkungen

Die Option "PHP Open Basedir" muss in der Konfiguration des Virtual-Hosts deaktiviert werden.

Aktuell erkennt der Contao Manager das PHP-Binary nicht, selbst wenn der richtige Pfad zu einem der PHP CLI-Binarys manuell angegeben wird. Der Contao Manager gibt weiterhin die Meldung "this path does not contain a valid PHP binary" aus.

Darüberhinaus ist die PHP `symlink()` Funktion in den `disable_functions` definiert, welche für Contao 4 jedoch benötigt wird.
