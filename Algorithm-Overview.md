**Writing an Algorithm**

In order to write your own algorithm, either download the latest source and build from scratch, or grab one of the release versions from Github. Grab the "NGAPI.dll" file, and add it as a reference to your own class library project in Visual Studio.

In your project, create a class that extends the `NGAPI.Algorithm` class. Override the `Update` function, and add your algorithm logic to this function. This function is called 10 times a second while the simulation is running. Other than overriding the Update function, the only other requirements for your algorithm class are:
* The class cannot be marked `abstract`
* The class cannot have a generic type argument
* The class must have a default no-args constructor

The algorithm class can have any additional member variables or functions that are required. They cannot reference any assemblies other than the default C# standard library, and the NGAPI library.

**Testing an Algorithm**

We currently test the system by running it directly through visual studio. If you modify StupidAlgorithm1.cs or StupidAlgorithm2.cs in SimManager you can test the algorithms by running the program. To do so you have to run SimManager and SimViewer. In Visual Studio you can do this by going to Solution Explorer and right clicking on the solution, then setting SimManager and SimViewer to Start. Once you start running/debugging you should see windows for both SimManager and SimViewer.  On one of the SimManager windows there are three options, one to show a game in depth, another to continually run games and print the result, and another to continually run 500 games and print the winning percentages. If you run 1 game in depth SimViewer will show the positions of the tanks and UAVs throughout the game.

**Rules of the Game**

You will write a algorithm to control a tank and a UAV on a simulated battlefield. The UAV will fly at a fixed altitude and detect the opposing tank's position if it's within its scanning radius. Tanks will be armed with five missiles, automatically re-loading after both tanks run out. Tanks are 1 hit kill and if either the tank or the UAV leaves the battlefield the result is an automatic loss. The game will last until one tank is destroyed or disqualified or 1000 turns have passed. 

At present the battlefield is a square 1,000 meters wide,(We plan to expand it to 40,000 meters) centered on the point (0,0). You can get and set the speed in meters per second and heading in angles.(With angle 0 corresponding to a tank going in the positive X direction and with angle values ranging from 0 to 360) The changing of the heading and speed are currently instantaneous but we plan to limit them later. Tanks can fire 1 missile per turn. Missiles will be in the air for 20 turns no matter how far the tank is from its target, we plan to change this later.

Each turn lasts 1 simulated second. The algorithms will be called at the beginning of the turn, allowing the user to call functions. It does not matter which user algorithm is called first, as the _effects_ of calling them do not occur until after both are called. The following are the characteristics and limits of the tank and UAV:

Tank speed range: 0-13 meters per second.

UAV speed range: 7-26 meters per second.

Tank firing range: 4000 meters.

Missile blast frange: 22 meters.

UAV Scanning Range: 100 meters. 

All the API functions that you can call are in API.cs.