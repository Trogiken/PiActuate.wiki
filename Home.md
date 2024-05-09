# What is PiActuate?
Initially developed to serve the simple purpose of securing our hen house door. This project has evolved into one that can be applied anywhere a Raspberry Pi goes. With a simple configuration and setup, one is able utilize this program to drive a motor/actuator via a Raspberry Pi. Deploying with a easy to use UI and update system, there's a infinite amount of applications this program can serve.

# What does PiActuate offer?
* Django Framework
* Automated operations using the day/night cycle
* Physical button controls
* Online configuration and controls
* Built-in update system
* Sensor inputs such as emergency stop and limits switches

# How does it work?
PiActuate operates by controlling a motor using the Raspberry Pi's GPIO pins and two relays. By manipulating the polarity of the current sent to the motor, PiActuate can drive the motor in both directions, allowing for precise control over the actuator's movement.

## Components:
The following part links are just examples of what I've used during this project.

* [Raspberry Pi:](https://www.raspberrypi.com/products/raspberry-pi-4-model-b) Acts as the central controller for the system.  
* [Motor/Actuator:](https://www.amazon.com/PROGRESSIVE-AUTOMATIONS-Actuator-Automation-PA-11-D30-12-33/dp/B00AAIHQTK) The physical device that PiActuate controls.  
* [Relays:](https://thepihut.com/products/raspberry-pi-relay-board) Two relays are used to switch the direction of the current flowing through the motor.  

## Operation:
* **GPIO Control:** PiActuate interfaces with the Raspberry Pi's GPIO pins to send signals to the relays.  
* **Relay Switching:** Depending on the desired direction of movement, PiActuate triggers the appropriate relay to switch the polarity of the current flowing through the motor.  
* **Motor Control:** Depending on the polarity, the motor rotates in the desired direction, allowing for precise control over the actuator's movement.  
* **Feedback:** PiActuate can receive feedback from sensors or switches to verify the actuator's position or trigger automated operations based on time of day conditions.  

## Benefits:
* **Precision Control:** By reversing the polarity of the current, PiActuate enables smooth and precise movement of the actuator.  
* **Versatility:** The system can be applied to various projects beyond securing hen house doors, thanks to its use of sensors.  
* **Ease of Use:** With a straightforward setup process and an intuitive user interface, PiActuate offers a user-friendly experience for configuring and controlling motors.  