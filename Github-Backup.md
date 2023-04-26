# Installation

### Python installieren
Per Homebrew: `brew install python`

### Python dem Path hinzufügen
https://codetinkering.com/homebrew-python-not-found/

### Backup Skript installieren
Es braucht den Fork von froggleston, der die Nutzung von Fine Graded Tokens ermöglicht.  
`pip install git+https://github.com/froggleston/python-github-backup.git#egg=github-backup`

# Backup
Den Token aus der Passwortverwaltung kopieren.
```
export ACCESS_TOKEN=""
export ORGANIZATION="profitlich-ch"
export REPO="profitlich-vorlage.ch"
# Einzelrepository
github-backup $ORGANIZATION -P -f $ACCESS_TOKEN -o /Users/mprofitl/Profitlich/GithubBackup --all -O -R $REPO
# Den ganzen Account
github-backup $ORGANIZATION -P -f $ACCESS_TOKEN -o /Users/mprofitl/Profitlich/GithubBackup --all -O
```