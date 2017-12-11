Backup location on  Snowfox `/mnt/4t/review_backup/`

Backup from Snowfox
```
pg_dump --no-owner -d review -F c  -t reports > 2017-12-11-review.db
```

Import from Backup to local machine
```
pg_restore --dbname=review 2017-12-11-review.db --user review --password -h 127.0.0.1 --clean
``` 