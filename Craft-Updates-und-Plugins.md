# Updates

Updates werden nur lokal (Umgebung development) durchgeführt. Die Datei `composer.json`muss für Updates gemäss SemVer vorbereitet sein: Versionen brauchen eine Erlaubnis zum Update mit `^3.5.2` statt `3.5.2` (^ minor updates, ~ patch update).  
https://nystudio107.com/blog/updating-craft-cms-without-headaches

Stand 3.1.2023 darf Composer nicht höher als Version 2.2.15 sein (https://github.com/craftcms/cms/issues/12482)  
```
ddev ssh
composer self-update 2.2.15   // Stand 3.1.2023
composer update
php craft up
```


# Plugins
Plugins können über die Weboberfläche installiert werden, aber nur darüber deinstalliert werden, nicht gelöscht. Um ein Plugin ganz zu löschen sind folgende Schritte nötig:

1. Das Plugin aktivieren (nur aktive können deinstalliert werden)  
- über die Weboberfläche
- über SSH: `./craft plugin/enable plugin-handle`

2. Das Plugin deinstallieren  
- über die Weboberfläche
- über SSH: `./craft plugin/uninstall plugin-handle`

3. Das Plugin via SSH und Composer löschen: `composer remove namespace/package-name`  
Der package-name steht in Github und auch in der composer.json