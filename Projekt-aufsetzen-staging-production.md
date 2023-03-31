# Domain und Subdomain einrichten

Auf dem Server heissen die Domains und Ordner der Umgebung entsprechend

| Domain | Ordner | Zielordner Hosting
|-|-|-
| staging.domain.tld | staging.domain.tld | staging.domain.tld/web
| domain.tld | domain.tld | domain.tld/web

## PHP Version
Beim Einstellen der PHP Version kann es sein, dass das Hosting die htaccess ändert (bei Cyon). Das ergibt eine Kollision mit git. Dann muss die ergänzte Zeile in die htaccess des Projekt aufgenommen werden.

## PHP Einstellungen
`allow_url_fopen` und `proc_*` müssen aktiviert sein.


# Datenbanken einrichten

Manche Hoster geben ein Präfix vor, manche erlauben nur kurze Namen. Vom unten angegebenen Schema darf dann abgewichen werden. Ziel ist, dass erkennbar sind: staging, Domain und Toplevel-Domain und das CMS. So soll in der Hostingverwaltung erkennbar sein, wozu die Datenbank dient. Das verringert das Risiko unabsichtlicher Löschung.

| Domain | Datenbankname | Datenbak-Benutzername
|-|-|-
| staging.domain.tld | staging_domaintld_craft | staging_domaintld_craft
| domain.tld | domaintld_craft | domaintld_craft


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