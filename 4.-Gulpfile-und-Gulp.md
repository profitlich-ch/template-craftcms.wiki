Im Gulpfile steuert die Variable `modus`, was beim Entwickeln passiert: in `dev? wird JS nicht komprimiert, dev Macros und Funktionen werden eingefügt.  


## Entwicklung starten

Öffne in Visual Code den ganzen lokalen Ordner, nicht nur Dateien. Starte Gulp, indem Du Cmd + Shift + B drückst.

Du wirst gefragt, in welche Ungebung die Dateien übertragen werden sollen: dev, staging oder production.


## Update der Node Module auf major Versionen

https://nodejs.dev/learn/update-all-the-nodejs-dependencies-to-their-latest-version

```
$ sudo npm install -g npm-check-updates
$ ncu -u
$ npm install
```