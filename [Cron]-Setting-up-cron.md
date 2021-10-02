The following is marked: Unix,No-Docker

Requires version: 1.0.2.4 or newer

if you are not running Streamadmin inside of docker and you want faster services then you will
want to setup the following cronjobs
```
/src/App/CronJob/CronTab.php -t=DetailsServer
/src/App/CronJob/CronTab.php -t=ClientAutoSuspend
/src/App/CronJob/CronTab.php -t=ApiRequests
/src/App/CronJob/CronTab.php -t=BotcommandQ -b=false
```
each cronjob should be set to repeat once every 60 secs.


once the cronjobs are going you can mute the output by adding
```
 > /dev/null 2>&1
``` 
to the end of the commands


once these are running you can remove the SL server object for them.