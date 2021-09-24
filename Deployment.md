The application will be deployed using docker-compose. No automatization is involved at this moment. 

# Container with REST API

 - The backend project contains the docker-compose skeleton which will handle setting up the stack. 
 - In the project, there is also `.env.production.sample` file which contains placeholders for env vars. On the target server, one should create `.env.production` with real values
 - in case of any customization on the target server minor adjustments may be required in docker-compose.yml (ports, paths, and so on)
 - passwords for the db should be customized on the target server
 
# Container with the database 

 - database container is running on the default configuration
 - it will persist data through docker volumes mechanism, the data is stored on the host local hard drive 

# Container with NGINX 

 - single nginx container is used to serve react app and used as a reverse proxy for backend app
 - no customization to the container was performed, it uses volumes to provide configuration 
 - if no changes are introduced to `osmintegrator.conf, nginx.conf and proxy.conf` it should be working as it is 

# SSL certificates

Certificates are created and renewed with the CERT Bot this process has to be started manually once then will last forever. The certificate is renewed every 90 days 

To create a certificate for the first time there is script in the repo `init-letsencrypt.sh`. **The script requires some manual work before run**:
- there is a section with variables used across the script. If something is going to change those have to be adjusted (right now they contains correct values)
- obtaining certificate is possible only directly on the host assigned to the domain (ones cannot do it locally)
- remember if `staging` variable in script is 0 ones will hit letsencrypt prod!

# Frontend build 

At this moment no fancy features are included here. Simply use `npm run build`. Remember that the `proxy` value should be the server address exposed to the external world 


## caveats:

 - use docker-compose service names as host addresses while referring containers inside the stack (i.e app:9998 in `osmintegrator.conf`) while public addresses when referring the stack from the frontend perspective 
- in general code in the repository is ready to use for the domain: _osmintegrator.eu_ 
- in case the domain is changed scripts need to be adjusted (server_names in nginx config, init-letsencrypt.sh)
- committed code reflects docker-compose structure. in case something is changed: volumes/service names, the code has to be adjusted 

# The build:
ssh to the server

`cd /opt/osmintegrator/osmintegrator-frontend`

Create `secrets.json` file according to [this](https://drive.google.com/drive/folders/1bbh2cCn90thwbdyrI55Zm_yrAaXmmPhB) tutorial (google drive permissions required).

`git pull`

`nano package.json `

lets set proxy value to "proxy": "https://osmintegrator.eu"
`update packages if required`

`npm update `

`npm run build`

`cd /opt/osmintegrator/osmintegrator-backend`

`git pull`

`cp -rf ../osmintegrator-frontend/build/ ./`

`docker-compose build`

### For the every time except first:

`docker-compose restart`


### For the first time:

`docker-compose up -d db app` (nginx and cert bot will fail but we need app and db to be running)

`bash init-letsencrypt.sh` this will guide you to generate the cert (this file contains some internal variables. those should be adjusted in case of first use on new server)

`docker-compose restart` (this will rerun nginx and certbot with renewal functionality)




 