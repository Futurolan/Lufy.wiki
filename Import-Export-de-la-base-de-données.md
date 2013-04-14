## Export de la base de données

`$ mysqldump -u <user> -p <db_name> > backup_db.sql`

## Import de la base de données

`$ mysql -u <user> -p <db_name> < backup_db.sql`