[2.0.1.0]
- please check the older edits for older versions

You can opt out of some SL server objects and use cron timers.

Pros:
+ Faster updates
+ More often
+ Less SL http
+ Secondbot support

Cons: 
- Have to add some stuff to the stack


To enable add the following to the stack
```
    cron:
        container_name: SA7Cron
        restart: always
        image: madpeter/streamadmin_r7:latest
        entrypoint: /bin/bash
        command: [".docker/CronEntrypoint.sh"]
        networks:
        - streamadmin
        depends_on:
        - SA7Db
        - SA7redis
        environment:
        - SITE_HOST={SITEHOST}
        - CACHE_DRIVER=redis
        - SITE_CACHE_ENABLED=true
        - SITE_CACHE_REDIS_HOST=SA7Redis
        - REDIS_HOST=SA7redis
        - DB_HOST=SA7Db
        - DB_DATABASE=streamadmin
        - DB_USERNAME={DBUSERNANE}
        - DB_PASSWORD={DBPASSWORD}
        - INSTALL_OK=1
```
and change the dbusername and dbpassword


# Cron entrypoints
| Name | Features |
| --| --|
| CronEntrypoint | DetailsServer, ApiRequests, DynamicNotecards, BotcommandQ  | 
| Exporter | Excel info file (Hourly) |

-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-

### Exporter

notes:
make sure you bind the output folder so you can get to the file
and this requires its own container along with the normal CronEntrypoint

```
        volumes:
          - type: bind
            source: /srv/export
            target: /export
```

also add the following 2 ENV values

```
- EXPORT_MAX_BACKUPS=15
- EXPORT_CRON_TIME=0 3 * * *
```

to the end of the cron container
