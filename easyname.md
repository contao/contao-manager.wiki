* PHP paths:
  * `/usr/bin/php` (currently PHP 5.6)
  * `/usr/bin/php7` (currently PHP 7.0)

## Unsupported service plans

### Large

The Contao Manager can be run by disabling the _PHP Open Basedir_ option in the virtual host configuration. However, the Contao Manager is currently unable to detect a valid PHP binary and if you provide the correct path to any of the PHP CLI binaries, Contao Manager will still claim that "this path does not contain a valid PHP binary".