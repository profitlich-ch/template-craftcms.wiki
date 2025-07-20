# Craft Updates

Updates werden nur lokal (Umgebung development) durchgeführt. Die Datei `composer.json`muss für Updates gemäss SemVer vorbereitet sein: Versionen brauchen eine Erlaubnis zum Update mit `^3.5.2` statt `3.5.2` (^ minor updates, ~ patch update).  
https://nystudio107.com/blog/updating-craft-cms-without-headaches

```
ddev ssh
composer self-update
composer update
php craft up
```


# Craft Plugins
Plugins können über die Weboberfläche installiert werden, aber nur darüber deinstalliert werden, nicht gelöscht. Um ein Plugin ganz zu löschen sind folgende Schritte nötig:

1. Das Plugin aktivieren (nur aktive können deinstalliert werden)  
- über die Weboberfläche
- über SSH: `./craft plugin/enable plugin-handle`

2. Das Plugin deinstallieren  
- über die Weboberfläche
- über SSH: `./craft plugin/uninstall plugin-handle`

3. Das Plugin via SSH und Composer löschen: `composer remove namespace/package-name`  
Der package-name steht in Github und auch in der composer.json


# Update der Node Module auf major Versionen

https://nodejs.dev/learn/update-all-the-nodejs-dependencies-to-their-latest-version

```
$ sudo npm install -g npm-check-updates
$ ncu -u
$ npm install
```


# Craft Probleme
## CKEditor erzeugt SQLSTATE[42S22]: Column not found
Dieser Fehler ist bisher direkt nach Aufsetzen eines neuen Projekts aufgetreten, wenn ein Feld vom Typ CKEditor angelegt wird. Die Deinstallation des Plugins hilft nicht. Stattdessen muss die [Datenbank neu erzeugt](https://stackoverflow.com/questions/76266496/ddev-is-there-a-command-to-re-create-an-empty-database) werden:
```
ddev delete --omit-snapshot
ddev start
ddev ssh
php craft setup
```
