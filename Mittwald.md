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

Mit Contao 4.5 auf einem virtuellem Mittwald-Server gibt es derzeit noch Probleme mit der Umschreibung des Seitennamens in den Seitenalias. Grund: veraltete lib-ICU des Hostings.
Siehe dazu auch: [https://github.com/contao/core-bundle/issues/1352#issuecomment-363071125](https://github.com/contao/core-bundle/issues/1352#issuecomment-363071125). 
Workaround: Manuelle Anpassung der Seitenaliases.



