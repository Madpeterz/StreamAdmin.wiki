[1.0.2.4]

You can opt out of some SL server objects and use cron timers.

Pros:
+ Faster updates
+ More often
+ Less SL http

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
| *CronEntrypoint | DetailsServer, ClientAutoSuspend, ApiRequests, DynamicNotecards  | 
| WithBot| + BotcommandQ |
| ¤AndExporter| + Excel info file (Hourly) |

*Required

¤Requires version: 1.0.2.5

-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-


so for all features you would have
"CronEntrypoint" + "WithBot" + "AndExporter"

or 

"CronEntrypoint" + "AndExporter"

or 

"CronEntrypoint" + "WithBot"

or 

"CronEntrypoint"

Example:
``
        command: [".docker/CronEntrypointWithBotAndExporter.sh"]
``

### Exporter

when using the "AndExporter" please add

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
