to enable the redis cache for the website running in docker

add the following to the stack under app: -> environment:
```
        - SITE_CACHE_ENABLED=true
        - SITE_CACHE_REDIS_HOST=SA7Dbredis
```
make sure SA7Dbredis is the correct container name in the stack.

new installs do not need todo this.