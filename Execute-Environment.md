## Start Docker Instances
`docker-compose up` (use -d at the end for background running)  

## Hypothesis Server  
```
cd <path_to_server_repo>
source .venv/bin/activate
export CLIENT_URL=http://localhost:3001/hypothesis
make dev
```  
Originally line 3 was: `export CLIENT_URL=http://localhost:3001/hypothesis`, but the upgraded line lets you access your dev environment externally  

## Hypothesis Client  
```  
cd <path_to_h_client_repo>
export SIDEBAR_APP_URL=http://localhost:5000/app.html
gulp watch
```  

## Readium Client    
```  
cd <path_to_readium_repo>/readium-js-viewer
npm run dist
```  

## External Access  
**WIP**  
`export PACKAGE_SERVER_HOSTNAME=`ipconfig getifaddr en0`  
