Wenn wir nur Gestaltung und Struktur ändern, behalten wir die Datenbank auf dem Server Zielsystem ohne Änderung, wir überschreiben sie nicht. Redakteure können unterdessen weiterarbeiten. Wenn wir aber Inhalte ändern, sperren wir das Redaktionssystem auf dem Server Zielsystem gegen Bearbeitungen und überschreiben die Datenbank, wenn wir fertig sind.

## Von ddev nach Github
- (Werkzeuge › Projektkonfiguration › YAML-Änderungen anwenden)
- `ddev ssh`
- mysql dump in Hauptverzeichnis: `mysqldump --add-drop-database db > dump.sql`
- `exit`
- git commit und push

## Von Github nach ddev
- Git pull
- `ddev ssh`
- Datenbank überschreiben: `mysql db < dump.sql`
- Update Craft dependencies `composer install --no-interaction`
- Projektkonfiguration aktualisieren: `php craft up`

## Auf den staging oder production Server
Die Datenbank darf nicht überschrieben werden, wenn Redakteure bereits Inhalte einpflegen. Es denn, wir machen einen Redaktionsfreeze (ankündigen bitte). Bitte vorab Hosting-spezifische Schritte [Projekt aufsetzen](https://github.com/profitlich-ch/profitlich-vorlage.ch/wiki/Projekt-aufsetzen) durchführen.

- Lokal Prüfen ob ssh-agent ausgeführt wird: `echo "$SSH_AUTH_SOCK"`
- Lokal prüfen ob ssh-agent sichtbar ist: `ssh-add -L` 
    - Falls nicht: ```ssh-add --apple-use-keychain ~/.ssh/id_ed25519```
- Per SSH verbinden mit Parameter `-A` vor Benutzernamen
- `git clone` beim ersten Mal (mit git Adresse, nicht SSH)
– oder pull oder `git pull --force` danach
- Datenbank überschreiben
    - Metanet: `mysql -h 127.0.0.1 -u dev_profitlich_craft -p dev_profitlich_craft < dump.sql`
    - Hostpoint: `mysql -h HOSTINGBENUTZER.mysql.db.internal -u DATENBANKBENUTZER -p DATENBANK < dump.sql`
    - Cyon: `mysql datenbankname < dump.sql -u datenbankbenutzer -p`
- Update Craft dependencies `composer install --no-interaction`  
- Projektkonfiguration aktualisieren: `php craft up`

## Von staging/production zu ddev
Voraussetzung: Aktuelle Version von rsync: `brew install rsync`  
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