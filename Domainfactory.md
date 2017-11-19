# Domainfactory

* Webseite: <https://www.df.eu/>
* PHP-Pfad: `/usr/local/bin/php{major}-{major}{minor}LATEST-CLI`

## Teilweise unterstützte Pakete

* [Managed Server](https://www.df.eu/de/server-hosting/)

## Nur über SSH-Konsole unterstützte Pakete

* [ManagedHosting Basic](https://www.df.eu/de/webhosting/)
* [ManagedHosting Medium](https://www.df.eu/de/webhosting/)
* [ManagedHosting Professional](https://www.df.eu/de/webhosting/)

## Anmerkungen

Bei den Paketen "ManagedHosting Basic", "ManagedHosting Medium" und "ManagedHosting Professional" stehen nicht genug Skriptlaufzeit und PHP Memory-Limit für den Contao Manager zur Verfügung, es kann jedoch die Erstinstallation ab "ManagedHosting Medium" erfolgend. Abhängig von der Art und Menge der zu installierenden Pakete kann es auch in den größeren Paketen zu Problemen kommen. Änderung an der php.ini haben keine Auswirkungen auf die Server-RAM-Einstellungen. Der Contao-Manager kann allerdings über die SSH Konsole ausgeführt werden, z.B.
`php7.1.6-cli web/contao-manager.phar.php console require madeyourday/contao-rocksolid-slider`, da hier die dreifache Menge zur Verfügung steht.

In den "ManagedServer"-Paketen läuft der Contao Manager je nach Einstellungen mit Problemen. Sollten Probleme auftreten, kann der Eigentümer des Servers bei der Technik der DomainFactors die RAM-Einstellungen ohne Probleme und kostenfrei bis zum gewünschten Limit erhöhen lassen. Danach lassen sich alle Erweiterungen (Bundles) updaten oder installieren. Die Einstellungen des PHP Memory-Limit sind für den Contao Manager hier ohne Wirkung, Änderungen müssen durch die Technik der DomainFactory erfolgen. Die Erstinstallation des Contao Manager inkl. aller Bundles läuft auch ohne Änderung sauber durch.

Über den technischen Support der DomainFactory können die Servergrenzen bei Managed Servern wie beschrieben jederzeit angehoben werden, in der Regel ist eine Anhebung von 100 MB auf 512 MB pro Aufruf erforderlich. Dies gilt nur für die speicherintensive Installation und Update, nicht für den laufenden Betrieb.

Wichtig ist bei allen Paketen, das die intl-Erweiterung aktiviert ist (PHP in der Extendedversion benutzen) und auf der Kommandozeile mindestens PHP 5.6 (empfohlen: Kommandozeilenaufruf per `php7.1.6-cli` statt `php`) läuft.


## Erfahrungen

19.11.2017: Ich habe den Tarif "Managed Hosting Professional" und hatte keine Probleme, den Contao-Manager und in der Folge Contao 4.4.x zu installieren. Dazu habe ich den Contao-Manager per FTP ins Verzeichnis "web" hochgeladen und via Browser aufgerufen. Bei den vorbereitenden Arbeiten wie MySQL-Datenbank einrichten und Subdomain anlegen, habe ich für die Domain PHP-Version 7.7.1 (Standard/Stable) gewählt und im PHPini-Editor die Erweiterung "intl" aktiviert. Probleme hatte ich anschließend bei dem Versuch, über den Contao-Manager eine Erweiterung zu installieren; hier reichen die 100 MB RAM des Tarifs nicht aus. (Anke)