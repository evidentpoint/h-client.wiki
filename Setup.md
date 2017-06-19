### Steps for Setting Up Dev Environment
1. Make sure your node and npm installations are up to date; this caused a lot of problems

2. Install yarn:  
https://yarnpkg.com/en/

3. Set up the server by reading and following:  
https://h.readthedocs.io/en/latest/developing/install/#installing-the-system-dependencies-on-os-x  
**Note:** When cloning, use `git@github.com:evidentpoint/h.git` instead of their repo  
**Note:** Run `export CLIENT_URL=http://localhost:3001/hypothesis` before `make dev`  
**Note:** uses python2.7

4. Set up the client by reading and following:  
https://h.readthedocs.io/projects/client/en/latest/developers/developing/ 
**Note:** Similarly with the server, you'll want to use our version: `git@github.com:evidentpoint/h-client.git`  
Run `export SIDEBAR_APP_URL=http://localhost:5000/app.html` to point to the server and `gulp watch` to start the client  

5. Get frozen Readium-JS omni-repo:  
https://github.com/evidentpoint/dlts-readium-js-viewer.git  
Modify `readium-js-viewer/dev/index_RequireJS_no-optimize.html` by adding after line 60: `require(["http://127.0.0.1:5000/embed.js"], function(){});`  
From the repository root, execute:  
```
  npm install
  npm run dist
```