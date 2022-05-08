***
IslandRush consists of four components which communicate through Mosquitto Broker on Local Host. The system uses MQTT Protocol and interaction occurs through the means of publishing and subscribing to the Broker.

## Components:
* IslandRush App
* SmartCar Sketch(integrated in SMCE)
* GameServer
* GODOT Engine

## Connecting Interface: 
* Mosquitto Broker

## Design
For clarity, the System design is separated into two diagrams that show two aspects of communication that occurs.
* MQTT Communication to control the Car
* MQTT Communication to view the Leaderboard

## MQTT Communication to control the Car
![image](https://user-images.githubusercontent.com/91395562/167299497-05631db1-fc26-45ff-a449-aab011792b90.png)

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
![image](https://user-images.githubusercontent.com/91395562/167299692-cc881040-1c4c-4c0c-b7a6-899c7c423a8e.png)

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



 
 