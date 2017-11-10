# Mittwald

* Webseite: <https://www.mittwald.de/>
* PHP-Pfad: `/usr/local/bin/php_cli`

## Unterstützte Pakete

* [Managed vServer](https://www.mittwald.de/hosting/vserver)
* [Webhosting XL](https://www.mittwald.de/hosting/webhosting)

## Zusätzliche Information

Ich musste bevor ich den Contao Manager das erstmal gestartet habe bereits von Hand im Root-Verzeichnis (also nicht in "web") den Ordner `contao-manager` anlegen und darin eine Datei `manager.json` mit folgendem Inhalt ablegen:

```
{
    "php_cli": "\/usr\/local\/bin\/php_cli"
}
```

Nur so konnte ich umgehen, dass sich der Contao Manager in einer Endlosschleife selbst aufrief und im Endeffekt den Webserver Prozess zum abstürzen brachte.

Siehe dazu auch https://github.com/contao/contao-manager/issues/139