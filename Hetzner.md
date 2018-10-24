# Hetzner

* Webseite: <https://www.hetzner.de/>
* PHP Pfad: `/usr/bin/php{major}{minor}`

## Unterstützte Pakete

* [Webhosting Level 19](https://www.hetzner.de/webhosting/level-19)

## Anmerkung

Die htaccess muss erweitert werden, um z.B. PHP 7.1 nutzen zu können.

```
FcgidWrapper "/home/httpd/cgi-bin/php71-fcgi-starter.fcgi" .php
Action application/x-httpd-php71 /cgi-sys/php71-fcgi-starter.fcgi
AddType application/x-httpd-php71 .php
```

Das PHP Memory-Limit von 384 MB (Konsole und Web) darf nicht überschritten werden, was bei größeren Paketen und Abhängigkeitsprüfungen zu Problemen führt.

Kleinere Pakete sind insbesondere wegen Memory Limit und fehlendem SSH-Zugang (für den Notfall) nicht geeignet.

Stand 24.10.2018: Dank Composer Cloud Resolver ist ein Contao 4 selbst in einem "Level 4" lauffähig. Dazu habe ich ein kleines Contao 4 Projekt aufgesetzt. Läuft alles ohne Probleme.