* Cron is unable to access the database

if the password you used contains a # when importing the env values it comments out the import breaking ENV setup for the crontab.
to correct this 
1. Backup the database
2. Stop the stack
3. Change the password in the stack
4. Delete the mysql volume
5. Start the stack
6. Reimport the database

