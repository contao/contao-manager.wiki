# AlfaHosting

* Webseite: <https://alfahosting.de//>
* PHP-Pfad: `/usr/bin/php{major}.{minor}`

## Hinweise

Es empfiehlt sich bei Composer Operationen das `memory_limit` und die `max_execution_time` manuell als Parameter zu übergeben, also bspw.:
```
/usr/bin/php7.1 -d memory_limit=2G -d max_execution_time=900 …
```