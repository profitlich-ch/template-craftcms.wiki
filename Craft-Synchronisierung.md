Wenn wir nur Gestaltung und Struktur ändern, behalten wir die Datenbank auf dem Server Zielsystem ohne Änderung, wir überschreiben sie nicht. Redakteure können unterdessen weiterarbeiten. Wenn wir aber Inhalte ändern, sperren wir das Redaktionssystem auf dem Server Zielsystem gegen Bearbeitungen und überschreiben die Datenbank, wenn wir fertig sind.

## Voraussetzungen
- Die .env Datei ist _nicht_ im Git
- ddev/config.yaml ist im Git
- Aktuelle Version von rsync: `brew install rsync`

## Von ddev nach Github
- (Werkzeuge › Projektkonfiguration › YAML-Änderungen anwenden)
- `ddev ssh`
- mysql dump in Hauptverzeichnis: `mysqldump --add-drop-database db > dump.sql`
- `exit`
- git push

## Von Github nach ddev
- Git pull
- `ddev ssh`
- Datenbank überschreiben: `mysql db < dump.sql`
- Update Craft dependencies `composer install --no-interaction`
- Projektkonfiguration aktualisieren: `php craft up`

## Auf den staging oder production Server
Die Datenbank darf nicht überschrieben werden, wenn Redakteure bereits Inhalte einpflegen. Es denn, wir machen einen Redaktionsfreeze (ankündigen bitte). 

- Prüfen ob ssh-agent ausgeführt wird: `echo "$SSH_AUTH_SOCK"` (lokal)
- Prüfen ob ssh-agent sichtbar ist: `ssh-add -L` 
    - Falls nicht: ```ssh-add --apple-use-keychain ~/.ssh/id_ed25519```
- Per SSH verbinden mit Parameter `-A` vor Benutzernamen
- Git clone beim ersten Mal
– oder pull oder `git pull --force` danach
- Datenbank überschreiben
    - Metanet: `mysql -h 127.0.0.1 -u dev_profitlich_craft -p dev_profitlich_craft < dump.sql`
    - Hostpoint: `mysql -h HOSTINGBENUTZER.mysql.db.internal -u DATENBANKBENUTZER -p DATENBANK < dump.sql`
- Update Craft dependencies `composer install --no-interaction`
- Projektkonfiguration aktualisieren: `php craft up`

## Von Server zu ddev
- `ssh`
- Datenbank dump: `mysqldump -u BENUTZERNAME -p DATENBANKNAME > dump.sql`
- Assets kopieren: `rsync -a -e 'ssh -p 2121' profitlich-ssh@profitlich.ch:/staging.profitlich.ch/web/assets/ web/assets/`


### Erläuterung des mysql Befehls
**mysql | -h 127.0.0.1 | -u dev_profitlich_craft | -p | dev_profitlich_craft | < | dump.sql**
Rufe mySQL auf  
Verbinde mit Host  
Benutze ein Passwort  
Datenbankname  
überschreibe von  
Datei, mit der überschrieben werden soll