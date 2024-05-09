# Overview
After configuring the _webenv_ file and running setup_script.sh with sudo, 4 servers will have been created. These will start at boot so no need to worry about reconfiguring anything.
* **Nginx:** Web server that routes HTTP and WS (Websocket)) traffic.
* **Gunicorn** WSGI server handling HTTP requests.
* **Daphne** ASGI server to handling websocket connections.
* **Uvicorn** ASGI server that hosts the API for the engine.

# Requirements
* Python 3.8+
* Root access

# Installation
1. Clone the repository in its entirety into a folder within a folder. _"/home/projects/PiActuate_Storage/PiActuate"_  
The reason for this organization is because a sock file will be created in the directory above PiActuate.
2. Open a CLI in the PiActuate directory.
3. Configure the [webenv](#webEnv-guide) file.
4. In the CLI run `sudo chmod +x ./setup_script.sh && sudo ./setup_script.sh`

x. Give perms to x folders after setupscript running

# WebEnv Guide
| Environment Var | Explanation                               |
|-----------------|-------------------------------------------|
| USER            | The user the services will run under      |
