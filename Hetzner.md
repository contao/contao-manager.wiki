# Hetzner

* Webseite: <https://www.hetzner.de/>
* PHP Pfad: `/usr/bin/php71`

## Unterstützte Pakete

* [Webhosting Level 19](https://www.hetzner.de/webhosting/level-19)

## Anmerkung

Die htaccess muss erweitert werden um z.B. PHP 7.1 nutzen zu können 
`FcgidWrapper "/home/httpd/cgi-bin/php71-fcgi-starter.fcgi" .php
Action application/x-httpd-php71 /cgi-sys/php71-fcgi-starter.fcgi
AddType application/x-httpd-php71 .php`
Das PHP Memory-Limit von 384MB, auch für Konsolen-Tasks, darf nicht überschritten werden. Was bei größeren Paketen und Abhängigkeitsprüfungen zu Problemen führt.