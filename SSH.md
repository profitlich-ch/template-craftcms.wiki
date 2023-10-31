- Lokal Prüfen ob ssh-agent ausgeführt wird: `echo "$SSH_AUTH_SOCK"`
- Den ssh-agent sichtbar machen: `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`  
Prüfung mit `ssh-add -L` möglich

### Cyon
`ssh -A benutzer@domain.tld`

### Metanet
Es muss ein SSH Benutzer im Hosting angelegt werden: https://support.metanet.ch/713  
`ssh -A <benutzername>@<server> -p2121`
