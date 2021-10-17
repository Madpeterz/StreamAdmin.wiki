[Docker] [Classic] [Secondbot] [1.0.2.4]

using Http and Cron you can speed up how fast messages and group invites are processed skipping the SL server.


1. Enable HTTP on the bot and create a scoped token set to "+All" [HTTP-scoped-tokens](https://github.com/Madpeterz/SecondBot/wiki/HTTP-scoped-tokens)

example:
* ScopedToken1
* t:**1234567890**,ws:+ALL

2. Update the bot config in Streamadmin
3. pickup the old BotCommandQ SL server
4. [In portainer] edit the "Streamadmin" stack and change the entrypoint for
the cronjob container to include "WithBot" [Entrypoints](https://github.com/Madpeterz/StreamAdmin/wiki/%5BDocker%5D-CronTab#cron-entrypoints)

5. [In classic] add the following -b=true to the bot command Q cron
6. Make a test purchase to check the IM and group invite [if enabled] are sent correctly.


