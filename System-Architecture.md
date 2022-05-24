IslandRush currently consists of three components which communicates through Mosquitto Broker on Local Host. The system uses MQTT Protocol and interaction occurs through the means of publishing and subscribing to the Broker.

## Components:
* IslandRush App
* SmartCar Sketch(integrated in SMCE)
* Finish-Line Sketch(integrated in SMCE)


## Connecting Interface: 
* Mosquitto Broker

## Design

### System Overview
![image](https://user-images.githubusercontent.com/91395562/167540595-130d5d76-0b58-43e0-b49b-2ea8c59734af.png)

![image](https://user-images.githubusercontent.com/91395562/167541568-7ab96e7e-542f-4f26-9244-2c24bbe422b5.png)

For clarity, the System design can be broken-down into two diagrams that show two aspects of communication that occurs.
* MQTT Communication to control the Car
* MQTT Communication to view the Leaderboard

## MQTT Communication to control the Car
![image](https://user-images.githubusercontent.com/91395562/167541071-0c5ffb45-73e2-4b17-a6ea-e090c98fa28c.png)

## How does it work?
App Publishes:
* Direction of Car
* Speed of Car

App Subscription:
* Camera Stream of Car
* Odometer Speed and Distance

Sketch Publishes:
* Camera Stream of the Car
* Odometer Distance and average Speed

Sketch Subscriptions:
* Direction of the car
* Speed of the car

The app publishes message from 1-10 which indicate different directions of the car which are executed in SMCE upon receival:
* 1 = UP
* 2 = UP-RIGHT
* 3 = Right
* 4 = DOWN-RIGHT
* 5 = DOWN
* 6 = DOWN-LEFT
* 7 = LEFT
* 8 = UP-LEFT

On the other hand, the app also publishes message for speed. This allows the car to accelerate or decelerate by 10 m/s each time the message is received on broker.

The app receives Camera stream from SMCE and the Odometer speed of the car which are shown to the end-user while playing the game.

***
## MQTT Communication to view the Leaderboard
![image](https://user-images.githubusercontent.com/91395562/167541240-cea35110-40a7-49e4-8250-73778b836e82.png)

## How does it work?
App Publishes: 
* The name of the player to the server
* The time of the race

App Subscriptions:
* Finish Line message once the car reaches the finish line
* Odometer Speed 
* Player names, time and average speed for top 5 players

Godot Publishes:
* Message to indicate the end of Race

Sketch Publishes:
* Odometer Speed

Game-Server publishes:
* Name, Time and average speed for top 5 players

Game-Server Subscriptions:
* Player name and Score from app 
* Odometer speed of the car 

Once the car reaches the finish line, GODOT sends a message to the app to indicate the end of the race. Following the event, the app publishes the player's name, and time to the server. The server receives the data from the app and the average speed of the player from the sketch. Then, the server processes and renews the Leaderboard accordingly and sends back the top 5 players to the app.



 
 