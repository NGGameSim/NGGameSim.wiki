To start writing a user algorithm you must clone the directory and build the project in order to generate the file NGAPI.dll in NGAPI/bin.(See the README for this repo for more information on how to build the project.) In the future we will release versions of only the dll file, which is all that is needed to write user algorithms. You need to add a reference to the dll file, if you are working in Visual Studio this can be done by going to the solution explorer and then references -> add reference, then select the dll file. You will have access to all the classes and functions within NGPAI which are made public to you. You can use the dummy algorithm(StupidAlgorithm1.cs in SimManager) as a template. 

You will write an program to control a tank and a UAV on a simulated battlefield. The UAV will fly at a fixed altitude and detect the opposing tank's position if it is within its scanning radius of X meters. Tanks will be armed with five missiles, automatically re-loading after both tanks run out. Tanks are 1 hit kill and if either the tank or the UAV leaves the battlefield the result is an automatic loss. The game will last until one tank is destroyed or disqualified or 1000 turns have passed. 

The battlefield is a square 1,000 meters wide,(We plan to expand it to 40,000 meters) centered on the point (0,0). You can get the tank and UAV's position in meters from the center of the battlefield. You can get and set the speed in meters per second and heading in angles.(With angle 0 corresponding to a tank going in the positive X direction and with angle values ranging from 0 to 360) The changing of the heading and speed is currently instantaneous but we plan to limit them later. Tanks can fire 1 missile per turn. Missiles will be in the air for 20 turns no matter how far the tank is from its target, we plan to change this later.

Each turn lasts 1 simulated second. The algorithms will be called at the beginning of the turn, allowing the user to call functions. It does not matter which user algorithm is called first, as the _effects_ of calling them do not occur until after both are called. The following are the characteristics and limits of the tank and UAV.

Tank speed range: 0-13 meters per second.

UAV speed range: 7-26 meters per second.

Tank firing range: 4000 meters.

Missile blast frange: 22 meters.

UAV Scanning Range: 100 meters. 

The full list of algorithm functions you can call can be found here(Where will be put the documentation?)