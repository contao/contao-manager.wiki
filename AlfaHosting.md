# AlfaHosting

* Webseite: <https://alfahosting.de/>
* PHP-Pfad: `/usr/bin/php{major}.{minor}`

## Unterstützte Pakete

* [Multi-Tarife](https://alfahosting.de/webhosting-professionell/) (ab Multi XL; Paket Multi L hat kein SSH Zugang)
* [Business-Tarife](https://alfahosting.de/business-hosting/)

## Hinweise

Es empfiehlt sich bei Composer-Operationen das `memory_limit` und die `max_execution_time` manuell als Parameter zu übergeben, also bspw.:

```
/usr/bin/php7.1 -d memory_limit=2G -d max_execution_time=900 …
```
