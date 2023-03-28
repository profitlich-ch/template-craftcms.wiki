`rsync -a -e [von] [nach]`

## Metanet
staging nach dev: `rsync -a -e 'ssh -p 2121' user@domain-tld:/staging.domain.tld/web/assets/ web/assets/`

## Cyon
dev nach staging: `rsync -a -e ssh web/assets/ user@domain-tld:public_html/staging.domain.tld/web/assets/`