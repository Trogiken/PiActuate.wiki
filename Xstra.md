# Hardware
* [Actuator](https://www.amazon.com/PROGRESSIVE-AUTOMATIONS-Actuator-Automation-PA-11-D30-12-33/dp/B00AAIHQTK)
* [Relay Hat](https://thepihut.com/products/raspberry-pi-relay-board)
* [Raspberry Pi 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/)

# Logging
See the [official python documentation](https://docs.python.org/3/library/logging.config.html) before altering.  
The engine has logging throughout its codebase. This is configured through the _loggingConfig.conf_ file in the root directory.  
If something isn't working quite right you may change handlers -> file -> level from INFO to DEBUG. This will show more detailed logs to make it easier to troubleshoot.

# Reporting Issues
Go to the issues tab on github or start a discussion to get help with a specific problem you might be having.

# Forking Information
With a project like this, it's natural to tailor the experience to a specific application. The only modifications necessary to keep the update system working is to change the `PYUPGRADER_URL` variable in "/webui/controls/api_comms.py" to match your forks url path. See the [PyUpgrader](https://github.com/Trogiken/PyUpgrader/wiki/Getting-Started) getting started page for more information. When wanting to push a update:

1. run `pyupgrader -p absolute\path\to\PiActuate -no_hidden -no_env -e absolute\path\to\PiActuate\webenv`
2. Edit the config.yaml file in .pyupgrader folder
3. Push the commit to github