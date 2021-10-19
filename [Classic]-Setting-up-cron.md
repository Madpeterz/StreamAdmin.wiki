[1.0.2.4]

### Path setup
Due to the way servers are setup you will need to hard set your path

```
Edit the file: /src/App/CronJob/CronTab.php

and change the path info 
    
define("ROOTFOLDER", "/srv/website/src");
define("DEEPFOLDERPATH", "/srv/website");
```

if you are not running Streamadmin inside of docker and you want faster services then you will
want to setup the following cronjobs
```
/usr/local/bin/php /src/App/CronJob/CronTab.php -t=DetailsServer
/usr/local/bin/php /src/App/CronJob/CronTab.php -t=ClientAutoSuspend
/usr/local/bin/php /src/App/CronJob/CronTab.php -t=ApiRequests
/usr/local/bin/php /src/App/CronJob/CronTab.php -t=BotcommandQ -b=false
```
each cronjob should be set to repeat once every 60 secs.


once the cronjobs are going you can mute the output by adding
```
 > /dev/null 2>&1
``` 
to the end of the commands


once these are running you can remove the SL server object for them.