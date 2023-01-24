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

# PHP auf dem Hosting in der SSH Bash einrichten

## Hostpoint
https://support.hostpoint.ch/de/produkte/webhosting/haeufig-gestellte-fragen/pfade-verzeichnisse-system 
````
alias php='/usr/local/php81/bin/php' 
echo "alias php='/usr/local/php81/bin/php'" >> ~/.bash_profile

export PATH=/usr/local/php81/bin:$PATH
echo "export PATH=/usr/local/php81/bin:\$PATH" >> ~/.bash_profile 
````

## Metanet
https://support.metanet.ch/713#10591-php
````
alias php='/opt/php80/bin/php' 
echo "alias php='/opt/php80/bin/php'" >> ~/.bash_profile

export PATH=/opt/php80/bin:$PATH
echo "export PATH=/opt/php80/bin:\$PATH" >> ~/.bash_profile 
````

## Cyon
https://www.cyon.ch/support/a/php-standardversion-fur-die-kommandozeile-festlegen


# Composer installieren

Bei Cyon muss Composer zuerst installiert werden: https://www.cyon.ch/support/a/composer-installieren


# Projektspezifische Einstellungen

## Asset Volumen ausschliessen
In jedem Volume braucht es eine `.gitignore`.
````
*
!.gitignore
````