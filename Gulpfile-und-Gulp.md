Im Gulpfile steuert die Konstante `modus`, was beim Entwickeln passiert:

dev nutzt Browsersync. JS wird nicht komprimiert, dev JS und CSS werden eingefügt.  
staging lädt auf den Entwicklungsserver  
live lädt auf den Live Server

Achte darauf, dass die `ftpVerbindungStaging` und `ftpVerbindungLive` richtig angegeben sind.


## Entwicklung starten

Öffne in Visual Code den ganzen lokalen Ordner, nicht nur Dateien. Starte Gulp, indem Du Cmd + Shift + B drückst.


## Update der Node Module

https://nodejs.dev/learn/update-all-the-nodejs-dependencies-to-their-latest-version

```
$ sudo npm install -g npm-check-updates
$ ncu -u
$ npm install
```