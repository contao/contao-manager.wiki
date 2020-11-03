# hostsharing.net

* Webseite: <https://hostsharing.net/>
* PHP-Pfad: `/usr/bin/php{major}{minor}`

## Unterstützte Pakete

* [alle](https://www.hostsharing.net/angebote/managed-webspace/)

## Anmerkungen

Zu schaffende Voraussetzungen:
1. Lege einen Domain-User und eine Domain an (Domain wird zuerst technisch angelegt, später bestellt)
2. Navigiere zu $HOME des Domain-Users
3. Lege die Verzeichnisse `contao` und `contao/web` an.
4. Lösche die Verzeichnisse doms/\<domain\>/subs/www, doms/\<domain\>/subs-ssl/www und doms/\<domain\>/htdocs-ssl
5. Richte einen Symlink ein von /home/pacs/\<Paketname\>/users/\<domain-user\>/contao/web auf doms/\<domain\>/htdocs-ssl
6. Lege eine php.ini mit deinen Änderungen an unter doms/\<domain\>/fastcgi-ssl (falls notwendig)
7. Kopiere die `contao-manager.phar` in das Verzeichnis `contao/web` und rename zu contao-manager.phar.php
8. Lege einen Datenbank-User und eine Datenbank an
9. Lege einen Mail-User (Postfach) und eine Emailadresse für den Systemadministrator an 

Installiere und konfiguriere Contao nach Anleitung

So ziemlich alles ist frei konfigurierbar: PHP-Version, Datenbanksystem (Mysql, Postgreb), User, ...

Ich habe nur die besten Erfahrungen mit der Unterstützung durch den support und die Mailingliste machen dürfen. Auch gingen sämtliche Vorgänge extrem schnell (Domaintransfer, Domainbestellung, Änderungswünsche z.B. am globalen PhpMyAdmin, ...).

hostsharing.net ist ein nachhaltiger Betrieb. Das heißt, Energie wird nachhaltig genutzt, der Ausbau erneuerbarer Energien wird durch den Anbieter gefördert, das genutzte Paket ist fein skalierbar auf die eigenen Anforderungen hin und verschwendet keine Ressourcen.

hostsharing.net ist genossenschaftlich organisiert, was bedeutet: Du bist gemeinsam mit den anderen Genossen Firmeninhaber!   