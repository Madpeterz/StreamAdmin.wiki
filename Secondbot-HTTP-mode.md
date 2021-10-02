[Docker] [Classic] [Secondbot] [Cron] [1.0.2.4]

using Http and Cron you can speed up how fast messages and group invites are processed skipping the SL server.


1. Enable HTTP on the bot
2. Update the bot config in Streamadmin
3. pickup the old BotCommandQ SL server
4. [In docker] change the stack for cron from ```CRON_FLAG_BOTQ=false``` to ```CRON_FLAG_BOTQ=true```
5. [In classic] add the following -b=true to the bot command Q cron
6. Make a test purchase to check the IM and group invite [if enabled] are sent correctly.


