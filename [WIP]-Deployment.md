The application will be deployed using docker-compose. No automatization is involved at this moment. 

There are 3 parts of the app ecosystem:
1) container with REST API
2) container with the database 
3) container with NGINX 

1) 
 - The backend project contains the docker-compose skeleton which will handle setting up the stack. 
 - In the project, there is also `.env.production.sample` file which contains placeholders for env vars. On the target server, one should create `.env.production` with real values
 - in case of any customization on the target server minor adjustments may be required in docker-compose.yml (ports, paths, and so on)
 - passwords for the db should be customized on the target server
 
2) 
 - database container is running on the default configuration
 - it will persist data through docker volumes mechanism, the data is stored on the host local hard drive 
3) 
 - single nginx container is used to serve react app and used as a reverse proxy for backend app
 - no customization to the container was performed, it uses volumes to provide configuration 
 - if no changes are introduced to `osmintegrator.conf, nginx.conf and proxy.conf` it should be working as it is 
4) SSL certificates
Certificates are created and reneved with the CERT Bot (this still needs to be done)



4) Frontend buildpackage.json 
At this moment no fancy features are included here. Simply use `npm run build`. Remember that the `proxy` value should be the server address exposed to the external world 


caveats:
 - use docker-compose service names as host addresses while referring containers inside the stack (i.e app:9998 in `osmintegrator.conf`) while public addresses when referring the stack from the frontend perspective 

 