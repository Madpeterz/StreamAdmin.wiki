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



