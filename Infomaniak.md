# Infomaniak

* Webseite: <https://www.infomaniak.ch/>
* PHP-Pfad: `/opt/php{major}.{minor}/bin/php`

## Unterstützte Pakete

* [Webhosting](https://www.infomaniak.com/de/hosting/web/)

## Anmerkungen

### PHP-Einstellungen anpassen

Damit der Contao Manager verwendet werden kann, müssen die PHP-Funktionen `allow_url_fopen`und `proc_open` im [manager.infomaniak.com](https://manager.infomaniak.com/) aktiviert werden.

![PHP Einstellungen](http://najbo.ch/files/infomaniak-php-config2.png)

### Composer Memory

Es kommt dieser Fehler vor :

Insufficient PHP memory limit ! 
Command Line Interface - Your PHP configuration only allows for 128M memory (on the command line). This is not enough to run Composer and it was not possible to automatically increase this limit. Please contact your hosting provider for support.

Die Antwort von Infomaniak : 

* [php mit Parameter -d starten](https://www.infomaniak.com/de/support/faq/2156/parameter-fur-php-in-der-kommandozeile-angeben-php-cli) oder
* [user.ini adaptieren](https://www.infomaniak.com/de/support/faq/1928/serverkonfiguration-einer-website-bearbeiten-userini-htaccess)

Leider ohne Erfolg ; habe die manager.json File versucht zu adaptieren mit -d oder, aber es funktionierte nicht.
