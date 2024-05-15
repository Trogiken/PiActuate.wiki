# Overview
After configuring the _webenv_ file and running setup_script.sh with sudo, 4 servers will have been created. These will start at boot so no need to worry about reconfiguring anything.
* **Nginx:** Web server that routes HTTP and WS (Websocket) traffic.
* **Gunicorn** WSGI server handling HTTP requests.
* **Daphne** ASGI server to handling websocket connections.
* **Uvicorn** ASGI server that hosts the API for the engine.

# Requirements
* Python 3.8+
* Root access

# Installation
**The running of setup_script.sh will close any port it doesn't explicitly specify. Review the script and add ports that you need open before running**

1. Clone the repository in its entirety into a folder within a folder _"/home/projects/PiActuate_Storage/PiActuate"_  
The reason for this organization is because a sock file will be created in the directory above PiActuate
2. Open a CLI in the PiActuate directory
3. Configure the [webenv](#webEnv-guide) file
4. In the CLI run `sudo chmod +x ./setup_script.sh && sudo ./setup_script.sh` **This will restart your system**
5. For updates to work properly run `sudo chmod a+w PATH` on the following. Modify the paths so they match your system.
* .../PiActuate
* .../PiActuate/pythonenv/lib/pythonX.X/site-packages/pyupgrader
* .../PiActuate/pythonenv/lib/pythonX.X/site-packages/pyupgrader/utilities

That's it! Nginx, Gunicorn, Uvicorn, and Daphne should all be set up and start on boot. You can now enter the IP address of the device running the web server and access the site for configuration.

Username: "admin"  
Password: "doorcontrol123"  

It is recommended that you change this default user and password. You can do this by logging in on a desktop.  
1. Move your cursor over the sidebar, and click AdminUI at the top. 
2. Go to Users > admin
3. Under password click on the _"this form"_ link, change the password
4. Change the username, save at the bottom

# Configuration
Before continuing any further, be sure to have an idea of how your physical hardware and circuits will look.  
There will be predefined values made for the hardware listed on the home page. Reference the [System Config](#system-config-guide) Guide  
for more information.

# WebEnv Guide
Required fields are marked with "*"
| Environment Var | Explanation                               | Example
|-----------------|-------------------------------------------|-------------------------------------------|
| USER*           | The user the services will run under      | USER="rpi-user"                           |
| SERVER_NAME*    | IPv4 address or Domain used for gateway   | SERVER_NAME="192.168.1.10"                |
| SECRET_KEY      | Used for Cryptographic signing. _Random one will be used if none is given_ | SECRET_KEY="not-secure-key-)*j23891A0239("  |
| IS_DEVELOPMENT  | Determines if Django runs in debug mode   | IS_DEVELOPMENT="False"                    |
| ALLOWED_HOSTS   | Valid host names Django can serve. _Set to wildcard if none given_         | ALLOWED_HOSTS="192.168.1.10,172.200.20.1,hostname.com" |

# System Config Guide
The pin numbers are relative to the selected board mode
| Variable        | Purpose                                   | Explanation   |
|-----------------|-------------------------------------------|---------------|
| board_mode      | BCM or BOARD layout                       |
| off_state       | Power setting of relay **off** state      | Whether or not to send power to the relay to turn it off |
| relay1          | Extending Motion                          |
| relay2          | Retracting Motion                         |
| switch1         | Extend Limit                              | 
| switch2         | Retract Limit                             | Stops and updates the doors known position during the retraction action |
| switch3         | Path of door is blocked                   | If activated during an extension and _travel_time_ is exceeded, motor retracts |
| switch4         | Physical switch for relay1                |
| switch5         | Physical switch for relay2                |
| timezone        | Time zone                                 |
| longitude       | Longitudinal location                     |
| latitude        | Latitudinal location                      |
| travel_time     | Allowed time for the door to be in motion | When a limit switch isn't activated in this time, motor is stopped |