The following is marked: Docker only
Requires version: 1.0.2.4 or newer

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
        - SA7Dbredis
        environment:
        - CACHE_DRIVER=redis
        - SITE_CACHE_ENABLED=true
        - SITE_CACHE_REDIS_HOST=SA7Redis
        - REDIS_HOST=SA7Dbredis
        - DB_HOST=SA7Db
        - DB_DATABASE=streamadmin
        - DB_USERNAME={DBUSERNANE}
        - DB_PASSWORD={DBPASSWORD}
        - INSTALL_OK=1
        - CRON_FLAG_BOTQ=false
```
and change the dbusername and dbpassword