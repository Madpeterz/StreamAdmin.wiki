create the folder on the server
"/backups/streamadmin"

```
    SA7Backup:
        container_name: SA7AutoBackup
        image: fradelg/mysql-cron-backup
        depends_on:
            - SA7Db
        networks:
        - streamadmin
        volumes:
          - type: bind
            source: /backups/streamadmin
            target: /backup
        environment:
        - MYSQL_HOST=SA7Db
        - MYSQL_USER={DBUSER}
        - MYSQL_PASS={DBPASS}
        - MYSQL_DATABASE=streamadmin
        - MAX_BACKUPS=2
        - INIT_BACKUP=1
        - CRON_TIME=0 3 * * *
        - GZIP_LEVEL=9
        restart: unless-stopped
```
add to your stack