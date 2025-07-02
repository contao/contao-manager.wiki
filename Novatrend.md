# Novatrend

* Webseite: <https://www.novatrend.ch/>

## Unterstützte Pakete
* [Premium](https://www.novatrend.ch/de/webhosting)

## Anmerkungen
### Installationsanleitung Novatrend
<https://blog.novatrend.ch/2018/05/29/contao-und-novatrend-das-passt/>

### Dokument-Root / Platzhalterdomain
Es ist wichtig, dass bei einer neuen Bestellung eine Platzhalterdomain genutzt wird. Das kann ein beliebiger Domainname mit der Endung «.tld» sein. Hintergrund: Bei der Hauptdomain kann der Dokumentenstamm «public_html» nicht geändert werden, was für Contao 4 zwingend nötig ist.

Solltest du keine Platzhalterdomain für die Hauptdomain haben, musst du den Dokument-Root über den Support ändern lassen.

### PHP-Extensions
Wenn es zu Problemen mit Umlauten bzw. dem Zeichensatz kommt, dann sollte Folgendes geprüft werden:
Die PHP-Extensions `mysqli` und `pdo_mysql` müssen durch `nd_mysqli` und `nd_pdo_mysql` ersetzt werden.