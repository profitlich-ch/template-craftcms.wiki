# Colima
Sollte Colima beim Starten eines Tasks stecken bleiben, kann das Problem durch das Löschen und erneute Starten von Colima behoben werden.

## Schritte zur Fehlerbehebung
1. Colima stoppen:
```
colima stop
```
2. Colima löschen
```
colima delete
```
3. Colima neu starten
```
colima start
```

## Bekannte Fehler bisher:
* Steckenbleiben beim Task "user session is ready for ssh"

# Datenbank
Sollten nicht Datenbankfehler auftreten, kann die Datenbank gelöscht werden und ohne Inhalte von vorne begonnen werden. Die Struktur in Craft bleibt bestehen, dank der YAML Konfigurationsdateien.
````
ddev delete --omit-snapshot
````
Frontend öffnen
Installieren

## Bekannte Fehler bisher:
* SQLSTATE[42S22]: Column not found: 1054 Unknown column (Anlegen von CKEditor fields war nicht möglich)



# Craft Probleme
## CKEditor erzeugt SQLSTATE[42S22]: Column not found
Dieser Fehler ist bisher direkt nach Aufsetzen eines neuen Projekts aufgetreten, wenn ein Feld vom Typ CKEditor angelegt wird. Die Deinstallation des Plugins hilft nicht. Stattdessen muss die [Datenbank neu erzeugt](https://stackoverflow.com/questions/76266496/ddev-is-there-a-command-to-re-create-an-empty-database) werden:
```
ddev delete --omit-snapshot
ddev start
ddev ssh
php craft setup
```