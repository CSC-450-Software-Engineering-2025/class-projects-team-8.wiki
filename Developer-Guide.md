## Developer Tools - Install / Download Links
### Node.js (includes npm)
* Required for both front end and backend
* Download LTS version from the official site: https://nodejs.org/

### Ionic CLI
* Command line tool for creating, building, managing ionic apps
* Official Ionic “How to Install CLI” page: https://ionicframework.com/docs/intro/cli

### Express.js
* Install via npm in your Node project (part of Node.js)
* Official Express installation docs: https://expressjs.com/en/starter/installing.html

### Python 3
* For AI components + Fast API  
* Official Python download page: https://www.python.org/downloads/

### Fast API + ASGI server
* Install via pip in python environment
* VS Code FastAPI tutorial: https://code.visualstudio.com/docs/python/tutorial-fastapi

### Mobile SDKs / Emulators
* Android Studio (for Android builds), Xcode (for iOS, macOS): https://developer.android.com/studio
* See Ionic docs for "native build": https://ionicstart.com/modules/setting-up-environment/

***
## HOW TO RUN THE BACKEND
* Create a new terminal and navigate to the backend folder
* run 'npm start'
* This will create an express server using localhost:3000 (make sure nothing else is running on localhost:3000, like the 
docker labs)
* You will see all route calls in this terminal window
* Once the backend is finalized, it will be hosted on the server and you will not need to run npm start
##
* In misc/constants.ts, you will see a variable named BACKEND_URL, which should be set to localhost:3000
* Changing this to https://munchmatch.scottmattera.net will send all fetch requests in the frontend to the server.
* Note that currently the server is hosting an older pull of the repo, so this is mainly for when we deploy

## HOW TO ACCESS THE MYSQL DATABASE
* Download some sort of mySQL editor (I have been using mySQL Workbench, which works fine)
* Locate the connection.js file in the backend folder. This includes the credentials which will allow you to create a connection 
in the mySQL editor
* The database is constantly hosted on the server. If there is any problems accessing it, let me (Scott Mattera) know

## YELP API INFO
* Search Command Syntax:
* https://docs.developer.yelp.com/reference/v3_business_search
* Ensure that the .env file that is in the discord is in your backend folder and don't commit it- it has our api key.
* The documentation shows all of the possible keywords we can use in a search
* The api will return an object with the 20 best results. 




***
## Tutorials
### Ionic
* How to Install and Develop Your First Ionic App – Step-by-Step Guide (MoldStud)
* https://moldstud.com/articles/p-how-to-install-and-develop-your-first-ionic-app-step-by-step-guide
### Node.js
* How to Get Started with Node.js and Express (DigitalOcean)
* https://www.digitalocean.com/community/tutorials/nodejs-express-basics
### Express
* Setup Node.js Express Project: A Beginner’s Guide (daily.dev)
* https://daily.dev/blog/setup-nodejs-express-project-a-beginners-guide
### FastAPI
* First Steps — FastAPI Tutorial (official docs) - https://fastapi.tiangolo.com/tutorial/first-steps/
* Getting Started with Python and FastAPI: A Complete Beginner’s Guide (PyImageSearch) - https://pyimagesearch.com/2025/03/17/getting-started-with-python-and-fastapi-a-complete-beginners-guide/
* Real Python: FastAPI-Python Web APIs - https://realpython.com/fastapi-python-web-apis/
