Voraussetzung: Aktuelle Version von rsync: `brew install rsync`  
- `ssh`
- `rsync -a -e [von] [nach]`

Nach dem Upload auf einen staging oder production Server müssen eventuell die Rechte angepasst werden `775`.

## Metanet
dev nach staging: `rsync -a -e 'ssh -p 2121' web/assets/ user@domain-tld:/staging.domain.tld/web/assets/`
staging nach dev: `rsync -a -e 'ssh -p 2121' user@domain-tld:/staging.domain.tld/web/assets/ web/assets/`

## Cyon
dev nach staging: `rsync -a -e ssh web/assets/ user@domain-tld:public_html/staging.domain.tld/web/assets/`
staging nach dev: `rsync -a -e ssh user@domain-tld:public_html/staging.domain.tld/web/assets/ web/assets/`