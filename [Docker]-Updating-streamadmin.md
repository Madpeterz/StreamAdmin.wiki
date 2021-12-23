1. Login to Portainer
2. Select the endpoint (Default: localhost)
3. Select stacks
4. Click on the "Streamadmin" stack
5. Select "PHPmyadmin" container and start it
6. Load the PHPmyadmin page using the link on the right "Under published ports"
7. Login using the database details
8. Select "Streamadmin" database from the left
9. Click "Export" then Click on "Go" (to make a backup)
10. Click SQL
11. open the SQL update folder on [gitHub](https://github.com/Madpeterz/StreamAdmin/tree/main/Versions)
12. select the current version number of your database [found on homepage] (example: 1.0.2.0.sql)
13. Click on the "Raw" button
14. Copy the text and paste into PHPmyadmin  
15. Click on "GO"
16. Go back into Portainer
17. Goto 'Images' Next to docker.io fill in "madpeter/streamadmin_r7:latest" and click "Pull the image"
18. Goto 'Stacks' click on 'Streamadmin', 
then click on 'Editor' **(Its at the top of the page)** then click 'Update the stack'
19. Select the PHPmyadmin container and stop.
20. [Skip if you dont have Redis enabled] Select the Redis container, select Exec option [4th] and enter ```redis-cli FLUSHALL```
- if unable to connect then use putty and the direct command ```docker exec -it container-name redis-cli FLUSHALL```