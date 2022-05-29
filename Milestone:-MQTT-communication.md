## Description
Establish a connectionn between the system components. 
Enabling the communication between the android application and the SMCE emulator so the the user can control the car from the application. 

Go to the Milestone:  [MQTT communication](https://github.com/DIT113-V22/group-08/milestone/2)
***
### Functional requirements
* The components shall be able to publish and subcribe messages from each other. 
  - The app shall publish messages for speed and direction to the SmartCar.
  - The Smartcar shall subscribe to messages for speed and direction from the app.
  - The SmartCar shall publish messages for speed and distance to the app.
  - The app shall subscribe to messages for speed and distance from SmartCar.

### Non-Functional requirements
* The MQTT messages should have short and concise topics.