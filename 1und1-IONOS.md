# 1&1 IONOS

* Webseite: <https://www.ionos.de/>
* PHP-Pfad: `/usr/bin/php{major}.{minor}-cli`

## Unterstützte Pakete

* [Business](https://www.ionos.de/hosting/webhosting)

## Erfahrungen
17.07.2017: Möchte man unter Contao 4.4 app_dev verwenden, so muss man die die app_dev.php aus dem Branch 4.5 (https://github.com/contao/manager-bundle/blob/4.5/src/Resources/skeleton/web/app_dev.php) in seine Installation unter /web installieren - ggf. in app_dev1und1.php umbenennen, damit die Datei bei einem Update nicht überschrieben wird.

05.12.2017: Eine Kundenwebseite konnte auf einem 1&1 "Unlimited Plus"-Paket nicht mit Contao 4 realisiert werden. Die Speicherbeschränkung führte dazu, dass der Composer beim Installieren abgebrochen hat. An die Installation von Erweiterungen war nicht zu denken. Es gibt zwar einen umständlichen Workaround, welcher auch im Community-Forum beschrieben ist. Dieser setzt jedoch voraus, dass eine lokale Installation vorhanden ist. Für die spätere Übergabe an den Kunden war dies nicht praktikabel. Die Realisierung wurde dann mit Contao 3.5 durchgeführt.

21.03.2018: Generell ist 1&1 für eine Contao 4.X Installation sowohl über SSH als auch über den Contao Manager im Paket "Unlimited Plus" nicht möglich. [Verschiedene Foren](https://community.1und1.de/php-composer-bei-1und1-verwenden/) Supportanfragen, [Github Issues](https://github.com/contao/contao-manager/issues/90) etc. zufolge ist wohl kein einziges Paket derzeit kompatibel. Solange 1&1 hier nicht mehr Leistung liefert steht der Anbieter in meinem Fall auf der Blacklist. Für den selben Preis erhält man bei anderen Anbietern (z.b. [All-Inkl](https://all-inkl.com/)) mehr als ausreichend Ressource für eine saubere, updatefähige und Erweiterbare Contao 4 Installation. Einem Kunden sollte dies wichtiger sein, als auf sein 1&1 Hosting zu bestehen. 

23.08.2018: Eine Contao 4.4 Installation über Contao Manager mit Composer Cloud Resolver verlief im 1&1 Dual Starter-Paket (veraltet) mit PHP 7.2.8 ohne Probleme. Auch ein Paket (terminal42/contao-easy_themes) konnte mit Contao Manager testweise installiert werden. Laut Support wird sogar für die kleinsten Pakete mind. 2,5 GB RAM zur Verfügung gestellt. Die Situation wird weiter beobachtet.

Status 17.11.2018: Contao 4.6.8 kann bei 1&1 Webhosting sauber installiert werden mit dem Contao Manager inkl. Erweiterungen. Es ist PHP 7.2 bei 1&1 eingestellt. Es wird die Cloud-Funktion vom Contao Manager für Composer Abhängigkeitsprüfungen genutzt. Ohne die Cloud Funktion geht es nicht.

24.03.2019: Hab gerade 2x Contao 4.4 bei 1&1 IONOS installiert.
Tarife: Homepage Business und Tarif Website 5.0
Einzig ist mir aufgefallen, dass die Konfiguration nicht automatisch erkannt wurde. Ich hab dann 1&1 gewählt. Wobei der Anbieter jetzt 1&1 IONOS heißt. - CF

22.10.2019: Habe gerade Contao 4.4 bei Ionos in einem 1&1 Starter Vertrag problemlos installiert, bzw. die lokale Installation umgezogen über den Contao-Manager. Nichts zu beanstanden.

15.4.2020: Es kann vorkommen, dass man den Manager (Version 1.2.4) nicht starten kann. Es erscheint im Manager eine Fehlermeldung: `Runtime Notice: date(): We selected 'Europe/Berlin' for 'CEST/2.0/DST' instead`. Diese Fehlermeldung behebt man am besten wenn man im `web/` -Order eurer Contao-Installation eine php.ini reinschiebt und folgenden Inhalt darin platziert: `date.timezone = Europe/Berlin`. Außerdem sollte man diesen Forum-Eintrag durchlesen: [https://community.contao.org/de/showthread.php?71656-Runtime-Notice-date()](https://community.contao.org/de/showthread.php?71656-Runtime-Notice-date())