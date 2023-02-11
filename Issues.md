* Cron is unable to access the database

if the password you used contains a # when importing the env values it comments out the import breaking ENV setup for the crontab.
to correct this 
1. Backup the database
2. Stop the stack
3. Change the password in the stack
4. Delete the files for mysql volume (You can find the location in Volumes) [Default location given]
>/var/lib/docker/volumes/streamadmin_streamadmin-db/_data
</body>
</html>
5. Start the stack
6. Reimport the database

