when setting up the stack you can mount folders anything you put in the Images folder will over write the Containers version
allowing you to customize the logo without damaging the container or having to load from a database.

example addon for the "app" service in the stack found in "docker-compose.yml"
```
        volumes:
          - type: bind
            source: /srv/Images
            target: /srv/website/src/public_html/Images
          - type: bind
            source: /srv/logs
            target: /srv/logs
```

the output would look something like this

**### Please do not use this config it maybe out of date, its only here to show adding the volumes to app!**
```
# Replace {DOMAIN} with your domain example: https://streamadmin.magicmadpeter.xyz/
# Replace {DBPASSWORD} with a random password used to sign into phpmyadmin

version: '3'
services:
    app:
        container_name: SA7Website
        restart: always
        image: madpeter/streamadmin_r7:azurecastdev
        networks:
        - streamadmin
        ports:
        - 8082:80
        expose:
        - '8882/tcp'
        depends_on:
        - db
        - redis
        environment:
        - SITE_HOST={DOMAIN}
        - SITE_TITLE=StreamAdmin
        - DB_HOST=db
        - DB_DATABASE=streamadmin
        - DB_USERNAME=streamadminDBuser
        - DB_PASSWORD={DBPASSWORD}
        - REDIS_HOST=redis
        - SESSION_DRIVER=redis
        - CACHE_DRIVER=redis
        - INSTALL_OK=0
        volumes:
          - type: bind
            source: /srv/Images
            target: /srv/website/src/public_html/Images
          - type: bind
            source: /srv/logs
            target: /srv/logs

    db:
        container_name: SA7Db
        image: mariadb
        restart: always
        networks:
        - streamadmin
        environment:
        - MYSQL_RANDOM_ROOT_PASSWORD=yes
        - MYSQL_ALLOW_EMPTY_PASSWORD=no
        - MYSQL_USER=streamadminDBuser
        - MYSQL_PASSWORD={DBPASSWORD}
        - MYSQL_DATABASE=streamadmin
        volumes:
        - streamadmin-db:/var/lib/mysql

    phpmyadmin:
        container_name: SA7PHPmyAdmin
        environment:
        - PMA_HOST=db
        networks:
        - streamadmin
        image: 'phpmyadmin/phpmyadmin:latest'
        ports:
        - 8081:80
        expose:
        - '8881/tcp'
        depends_on:
        - db

    redis:
        container_name: SA7Redis
        image: redis:4.0-alpine
        networks:
        - streamadmin

networks:
  streamadmin:

volumes:
  streamadmin-db:
```



