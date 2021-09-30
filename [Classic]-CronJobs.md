if you are not running Streamadmin inside of docker and you want faster services then you will
want to setup the following cronjobs
```
/src/App/CronJob/CronTab.php -t DetailsServer
/src/App/CronJob/CronTab.php -t ClientAutoSuspend
/src/App/CronJob/CronTab.php -t ApiRequests
```
each cronjob should be set to repeat once every 60 secs.