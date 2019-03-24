Aim of the project is to create a robot bluetooth control module for the InFun web app.
## Functionality description
* A player that wins the round is redirected by the main server to the robot control app.
* When a button is pressed, the app sends a corresponding message to the robot through a Bluetooth serial port.
    * Bluez, the official bluetooth stack for Linux, is used.
    * PC will pair with the robot when initialising the server, or before.
* When some time has passed, the player is redirected back to the main server.
## Issues
* Redirecting, communication with the main server
* Bluetooth - connection should be reliable
* Security - only one player should be allowed to control the robot at once, and for limited time