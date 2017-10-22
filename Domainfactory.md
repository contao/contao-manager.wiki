# Domainfactory

* Webseite: <https://www.df.eu/>
* PHP-Pfad: `/usr/local/bin/php{major}-{major}{minor}LATEST-CLI`

## Teilweise unterstützte Pakete

* [Managed Server](https://www.df.eu/de/server-hosting/)

## Nicht unterstützte Pakete

* [ManagedHosting Basic](https://www.df.eu/de/webhosting/)
* [ManagedHosting Medium](https://www.df.eu/de/webhosting/)
* [ManagedHosting Professional](https://www.df.eu/de/webhosting/)

## Anmerkungen

Bei den Paketen "ManagedHosting Basic", "ManagedHosting Medium" und "ManagedHosting Professional" stehen nicht genug Skriptlaufzeit und PHP Memory-Limit für den Contao Manager zur Verfügung. Abhängig von der Art und Menge der zu installierenden Pakete, kann es auch in den größeren Paketen zu Problemen kommen.

In den "ManagedServer"-Paketen läuft der Contao Manager zwar, es lassen sich aber keine Erweiterungen (Bundles) updaten oder installieren, da zu wenig Arbeitsspeicher zur Verfügung steht. Die Einstellungen des PHP Memory-Limit sind für den Contao Manager dabei ohne Wirkung. Die Erstinstallation des Contao Manager inkl. aller Bundles läuft dagegen sauber durch.

Wichtig ist bei allen Paketen, das die intl-Erweiterung aktiviert ist (PHP in der Extendedversion benutzen) und auf der Kommandozeile mindestens PHP 5.6 läuft.