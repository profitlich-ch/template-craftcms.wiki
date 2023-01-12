Wir clonen und pullen Projekte per SSH von unserer Bash aus. Eine SSH-Agent-Weiterleitung ermöglicht, auch auf der Remote-Bash (Hosting-Server) Git Befehle auszuführen.

## SSH Schlüssel anlegen
Auf jeder Arbeitsstation muss ein SSH-Schlüssel angelegt werden: 
https://docs.github.com/de/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

## Schlüssel in Github hinterlegen
Danach muss der Schlüssel in Github abgelegt werden: 
https://docs.github.com/de/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account

## Gegebenenfalls Agent Forwarding aktivieren
In der `/etc/ssh/ssh_config` das Agent Forwarding aktivieren (default ist true). etc ist ein symlink auf private/etc.
/etc/ssh/ssh_config
````
ForwardAgent yes
````

## Schlüssel in Keychain aufnehmen
Der private Schlüssel muss einmalig in die Keychain aufgenommen werden. Leider kann es sein, dass es bei jeder Sitzung wiederholt werden muss.
```
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```