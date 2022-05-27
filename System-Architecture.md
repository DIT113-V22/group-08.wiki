IslandRush currently consists of three components which communicates through Mosquitto Broker on Local Host. The system uses MQTT Protocol and interaction occurs through the means of publishing and subscribing to the Broker.

## Components:
* IslandRush App
* SmartCar Sketch (integrated in SMCE)
* Finish-Line Sketch (integrated in SMCE)


## Connecting Interface: 
* Mosquitto Broker

## Design

### System Overview

![image](https://user-images.githubusercontent.com/91395562/170117168-38bb8330-cdb9-4f63-9207-d5e69586391b.png)

![image](https://user-images.githubusercontent.com/91395562/170123349-4aa88ede-7eca-400d-8c26-636bdeda88f8.png)

# The System Design in greater detail and clarity:
![image](https://user-images.githubusercontent.com/91395562/170125018-16b72b0e-d253-4307-a121-1bde8e452e18.png)

## Sequence diagram for publishing Control direction and Speed. 
* The same diagram for the ControlPad

Sequence diagram for the Control communication
 
![image](https://user-images.githubusercontent.com/90027419/170685578-f4e0527e-6bb7-48ff-a9e8-d57a89c89e68.png)

 Sequence diagram for the speed communication 

![image](https://user-images.githubusercontent.com/90027419/170685653-b6d100e4-21fc-40ee-961a-6679b5b11e59.png)

## How does communication work?

Using the Control Pad on our app publishes messages from 1-4 indicating different directions of the car which are executed in SMCE upon receival:
* 1 = Forward
* 2 = Right
* 3 = Reverse
* 4 = Left

On the other hand, the joystick supports the capability of manipulating the car beyond just four directions. It lets the player to control the car freely  in 360 degree. 

The app also publishes message for speed upon clicking speed-control buttons. This allows the car to accelerate or decelerate each time the message is received on broker and sync it with our speedometer. The Arduino car has a max speed that can be changed by changing the percentage of the speed and that's why the speedometer shows a speed between 0-100, representing the percentage of the speed of the car. Every time the speed buttons are pressed the speed changes increasing or decreasing with a value of 10.

The below image illustrates our finish line sketch which is a dummy car that marks the end of our race.
![image](https://user-images.githubusercontent.com/91395562/170126869-a91ab1b3-bb4e-4707-a54a-48b71ee17966.png)

Once our Smart-Car reaches the finish-line sketch, it publishes a message to the app to indicate the end of the race. Following the event, the running timer is stopped and the player gets a congratulation message. Lastly, the player will be able to see whether he earned a spot on the Leaderboard.

 


