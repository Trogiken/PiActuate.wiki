**It is recommended to find a RPI with a 40-pin layout, such as the "model 4 B" or "model Zero 2 W"**  
**In the docs folder in the root directory, analyze the example diagram for a better visual.**

# Motor Explanation
There a numerous videos that explain how two relays can reverse the polarity of a motor, here's a simple and short explanation by [Mik Master](https://www.youtube.com/watch?v=7sQaS6jM3V4&ab_channel=INTION)

The idea is that to reverse the direction of a motor using two relays, you would typically wire the motor's power supply through both relays. Each relay would control one side of the motor's power supply, effectively allowing you to switch the polarity of the current flowing through the motor.

# Input Explanation
There are seven pin input/outputs used by PiActuate. All of the following pin numbers can be altered in the software configuration section. This is to be used as a loose guide unless buying the exact hardware listed in the home page of the documentation.

### Pin numbers using the BCM pin layout
The following assumes you're using Relay 1 (Pin 26) as the extending motion and Relay 2 (Pin 20) as the retracting motion.  
**Output** labeled pins mean that the RPI is sending a current to that pin.  
**Input** labeled pins mean that when the RPI detects a current, a action is executed.  

* **Relay1 [26] (Output)**: Relay 1 trigger
* **Relay2 [20] (Output)** Relay 2 trigger
* **Switch1 [6] (Input)** The extension motion is stopped
* **Switch2 [13] (Input)** The retraction motion is stopped
* **Switch3 [19] (Input)** Stop the retraction motion. This is optionally used as a light sensor to prevent crushing hazards.  
The reason that this isn't tied directly into pin 13 is that it has a different behavior when triggered.
* **Switch4 [23] (Input)** Fire relay 1
* **Switch5 [24] (Input)** Fire relay 2

# Wiring
For better understanding, look at the diagrams in the docs folder in the root directory.  
Every input pin can be tied to any **normally open** switch/sensor. This means that under normal conditions (when the button is not pressed), the circuit remains open, and when the button is pressed, it closes the circuit, allowing current to flow through.

## Inputs
1. **Identify the GPIO Pin:** First, identify which GPIO pin on the Raspberry Pi you want to use to read the button's state. You can refer to the GPIO pinout diagram for your specific Raspberry Pi model.
2. **Connect the Button:** Wire one side of the button to a 3.3V power source (3.3V pin on the Raspberry Pi) and the other side to the GPIO pin you identified earlier.
3. **Pull-Down Resistor:** To ensure stable readings, it's common to use a pull-down resistor connected between the GPIO pin and ground (GND pin on the Raspberry Pi). This resistor ensures that the GPIO pin is pulled to a known state (low) when the button is not pressed.

## Relays
1. **Relay Selection:** Choose two relays capable of handling the voltage and current requirements of your motor. Make sure they are double-pole double-throw (DPDT) relays, as these can switch the polarity of the motor.
2. **Identify Relay Pins:** Each relay will have multiple pins. Identify the common (COM), normally open (NO), and normally closed (NC) pins for each relay.
3. **Wire Config:** The COM (common) pin of each relay is connected to one terminal of the motor. The NC (normally closed) pin of each relay is connected to ground. The NO (normally open) pin of each relay is connected to the positive terminal of the power supply.

## Operation
By alternating the relays throw states, the direction of the motor spin changes. Assuming the relays in use are NC relays, When Relay 1 is fired, (NC is opened and NO is closed) Relay 2 is at its default state. (NC is closed and NO is opened)

This allows current to only flow in one direction.
