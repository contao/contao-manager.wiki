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

## Zusätzliche Information

Ich musste bevor ich den Contao Manager das erstmal gestartet habe bereits von Hand im Root-Verzeichnis (also nicht in "web") den Ordner `contao-manager` anlegen und darin eine Datei `manager.json` mit folgendem Inhalt ablegen:

```
{
    "php_cli": "\/usr\/local\/bin\/php_cli"
}
```

Nur so konnte ich umgehen, dass sich der Contao Manager in einer Endlosschleife selbst aufrief und im Endeffekt den Webserver Prozess zum abstürzen brachte.

Siehe dazu auch https://github.com/contao/contao-manager/issues/139