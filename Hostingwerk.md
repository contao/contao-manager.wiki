# Hostingwerk

* Webseite: <https://hostingwerk.de/>
* PHP-Pfad: `/usr/bin/php{major}.{minor}`

## Unterstützte Pakete

* [All-In](https://hostingwerk.de/#paket)
* [Managed vServer](https://hostingwerk.de/managed-vserver)

## Anmerkungen

### Zielordner der Domain

Der Zielordner der Domain muss auf den Unterordner `web` gesetzt werden. Contao kann auch in einen Unterordner installiert werden, dann ist der Pfad entsprechend anzupassen.

![Hostingwerk Domains](images/hostingwerk-domains.png)

Im nachfolgenden Fenster kann der neue Pfad eingegeben werden.

![Hostingwerk Document Root](images/hostingwerk-document-root.png)

## Erfahrungen

### Tarif Hosting All-In

16.11.2018 Grundsätzlich läuft der Contao Manager. Allerdings treten sowohl mit dem Cloud Resolver als auch ohne immer wieder Fehler auf, da Prozesse vorzeitig beendet werden.

Der Contao Manager funktioniert unter PHP 5.6 nicht ohne den Cloud Resolver. Die Aktivierung von PHP 7.x wird zusätzlich erschwert, da dieser nur pro Hosting und nicht pro Domain eingestellt werden kann. Ein Update auf PHP 7.x auf einer Subdomain geht daher nicht.

