The software is written C and uses the Arduino IDE. Each gate or dust collector in the system has its own Wemos D1 mini microcontroller. 
There is a main sketch where the WiFi network is set up using the painlessMesh code library. It sets a network that does not connect to the internet and does not require a WiFi router.
To this sketch one gets to chose which type of gate you will be using. These files include the code needed to that style of gate and the mechanism used to open the gate (or dust collector)
Next there is a choice code for buttons to open the gates or no button.
Next there is a choice of current sensors that can detect if a power tool is being used.

The setup allows for a mix and match approach. In a single shop there can be multiple different gate styles and different mechanisms for opening the gates.
As prototypes are documented a separate page will be added for each one. These pages will include how to change the code for this option, wiring diagrams (Fritzing Breadboards), Parts lists with links and costs, pictures of the prototype and/or videos. Pictures of the gate installed in a shop when available. As time permits will will also list out what we tried that didn't work.