1. Github repository anlegen `domain.tld`
2. Git repository clonen mit `git clone` [HTTPS URL]
3. [Craft CMS installieren](https://craftcms.com/docs/4.x/installation.html)
4. `.vscode`, `.gulpfile.js`, `.gitignore` von letztem Projekt kopieren
5. `ddev config`: domain.tld, 
6. `colima start`
7. `ddev start`
8. `ddev status` um URL und Verbindung zu DB auszulesen
9. `ddev ssh`
10. `php craft setup`
11. Daten aus Schritt ddev status verwenden. Site URL ist die ddev web URL.
12. Site language üblicherweise de-CH
13. Admin login `xxx-admin` mit xxx = Kundenkürzel
14. Craft Pro aktivieren (Testversion)
15. Plugins installieren
    - Password Policy: Alle Schalter an, Minimum 20 Zeichen
    - AsyncQueue

# SSH-Agent-Weiterleitung einrichten

Für jedes Projekt muss der Hosting-Server in die Datei `~/.ssh/config` aufgenommen werden. 
https://docs.github.com/de/developers/overview/using-ssh-agent-forwarding
```
Host SERVERNAME  
    ForwardAgent yes
```

Einmalig normal per SSH verbinden und `ssh-add` ausführen:
```
eval `ssh-agent -s`
ssh-add
```

# Projektspezifische Einstellungen

## Asset Volumen ausschliessen
In jedem Volume braucht es eine `.gitignore`.
````
*
!.gitignore
````