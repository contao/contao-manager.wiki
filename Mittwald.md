# Mittwald

* Webseite: <https://www.mittwald.de/>
* PHP-Pfad: `/usr/local/bin/php_cli`

## Unterstützte Pakete

* [Webhosting](https://www.mittwald.de/hosting/webhosting)
* [Managed vServer](https://www.mittwald.de/hosting/vserver)
* [Managed Server](https://www.mittwald.de/hosting/managed-server)
* [Managed Cluster](https://www.mittwald.de/hosting/managed-cluster)
* [Virtual Root Server](https://www.mittwald.de/hosting/virtual-root-server)
* [Dedicated Rootserver](https://www.mittwald.de/hosting/hostingrootserver)

## Softwaremanager (1-Klick-Installation)

Mittwald bietet seinen Kunden über den Softwaremanager immer ein aktuelles Contao 4.x mit vorinstalliertem Contao Manager an, der von "Haus aus" funktioniert und keine Anpassung des PHP-CLI-Pfads benötigt.

Ab Version 1.0.0-beta11 wird Mittwald auch vom Contao Manager automatisch erkannt.

Ab Februar 2018 steht Contao 4.4.7 im Softwaremanager via 1-Klick-Installation bereit. Der Contao-Manager wird mit installiert. 

## Probleme mit FPM und ImageMagick 

ImageMagick Workaround:

* PHP auf 7.2-FPM umstellen – warten bis Umstellung erfolgt
* ImageMagick auf 7.x umstellen – warten bis Umstellung erfolgt
* /etc/php die php.ini anpassen: Zeile extension=imagick.so mit Semikolon auskommentieren
* alle Caches erneuern (Konsole oder Contao-Manager)

Lt. Support soll das mit PHP 7.3 kein Problem mehr sein.
