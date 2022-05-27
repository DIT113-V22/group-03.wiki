## Description 
Establish communication between system components.

## Functional requirements
* The app shall inform all commands to its tank (speed, direction, shoot).
* Tanks shall publish their camera feed.
* Each app instance shall display the camera feed of only one tank.
* Each app instance shall control only one tank.
* Tanks shall inform detected impacts.
* Each tank object’s health points shall be updated on impact detection.
* Updated health points shall be published to the broker.
* The app shall subscribe to the health points update.
* The server shall publish a message when a tank does not have any health points left.
* The emulated tank shall not be able to move and shoot once its respective tank object is out of health points.

## Non-functional requirements
* The MQTT posts should be well defined.
