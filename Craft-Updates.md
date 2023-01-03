Updates werden nur lokal (Umgebung development) durchgeführt. Die Datei `composer.json`muss für Updates gemäss SemVer vorbereitet sein: Versionen brauchen eine Erlaubnis zum Update mit `^3.5.2` statt `3.5.2` (^ minor updates, ~ patch update).  
https://nystudio107.com/blog/updating-craft-cms-without-headaches

Stand 3.1.2023 darf Composer nicht höher als Version 2.2.15 sein (https://github.com/craftcms/cms/issues/12482)  
```
composer self-update 2.2.15   // Stand 3.1.2023
ddev ssh
composer update
```