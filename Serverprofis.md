# Serverprofis

* Webseite: <https://www.serverprofis.de/>
* PHP-Pfad: `/opt/alt/php{major}{minor}/usr/bin/php`


## Unterstütztes Paket
* [Business M 5.0](https://www.serverprofis.de/webhosting/webhosting-business/)
* [Private L 5.2 und 5.3](https://www.serverprofis.de/webhosting/webhosting-private/)

## Anmerkungen
Im PHP-Selector muss "intl" und ev. weiteres aktiviert werden.

![](http://sharpsharp.org/PHP-Selector.jpg)

Der Contao Manager funktioniert sauber inkl. Erweiterungen installieren bei dem Hostingpaket "Webhosting Business M 5.0" mit PHP 7.2. Auch mit dem Webhosting Private L 5.2/5.3 und PHP 7.0.30 erfolgreich getestet.
Andere Hostingpakete und PHP-Versionen nicht getestet. 

## cPanel und Basisverzeichnis
In der Domainkonfiguration lässt sich das Basisverzeichnis `public_html` nicht ändern. Dies ist nur für Subdomains bzw. AddOn-Domains möglich. Um dennoch die Hauptdomain zu nutzen, kann ein Symlink erzeugt werden. Dazu ist allerdings ein SSH-Zugriff nötig oder du musst den Support kontaktieren.

**Du gehst dazu wie folgt vor:**
1. Neue Ordnerstruktur für Contao anlegen (`contao/public` bzw. für ältere Versionen `contao/web`)
2. Login per SSH (https://docs.cpanel.net/cpanel/security/ssh-access/#overview)
3. Den Ordner `public_html` umbenennen bzw. löschen
4. Symlink für `public_html` auf das Contao-Verzeichnis erstellen: `ln -s contao/public public_html`
5. Contao-Manager in das Verzeichnis `contao/public` hochladen und Installation durchführen
