**Writing an Algorithm**

In order to write your own algorithm, either download the latest source and build from scratch, or grab one of the release versions from Github. Create a project to write your algorithm in by going to "new project," then select the .NET Standard node followed by the Class Library (.NET Standard) project template. Then, right click on "dependencies" in the solution explorer and go to add reference, browse, and then find the dll file, either from the release or generated on your machine. If you are adding it from your machine, note that the project must have been built once, and that it will be found in the bin of NGGameSim.NGAPI. 

In your project, create a class that extends the `NGAPI.Algorithm` class. Override the `Update` function, and add your algorithm logic to this function. This function is called 10 times a second while the simulation is running. Other than overriding the Update function, the only other requirements for your algorithm class are:
* The class cannot be marked `abstract`
* The class cannot have a generic type argument
* The class must have a default no-args constructor

The algorithm class can have any additional member variables or functions that are required. They cannot reference any assemblies other than the default C# standard library, and the NGAPI library.

**Testing an Algorithm**

In order to test an algorithm, you will need the SimViewer and SimManager applications provided as a release, or to buildi them yourself from scratch.

First, run the SimManager app, and you will see the window where you can select the ".dll" file that contains your compiled algorithm. You can either select a single algorithm to load, or load two algorithms at once. If the path box is left empty, that algorithm will be replaced by our dummy algorithm that is built into the application.

Next, launch the SimViewer app. It will automatically connect to the localhost server that the manager application started, and will wait for state packets to come in from the server. There is a legend on the viewer as to what the symbols on the field mean. The viewer will automatically show the simulation state as the server runs without any additional input from the user.

Once the viewer is connected to the server and some algorithms have been loaded, you can press one of the three game type buttons on the manager to start a game. The options are as follows:
* Run Single Game - Runs a single game at the normal rate.
* Run Games Continuously - *Currently Disabled*
* Run 500 Games Continuously - *Currently Disabled*

**Rules of the Game**

You will write a algorithm to control a tank and a UAV on a simulated battlefield. The UAV will fly at a fixed altitude and detect the opposing tank's position if it's within its scanning radius. Tanks will be armed with five missiles, automatically re-loading after both tanks run out. Tanks are 1 hit kill and if either the tank or the UAV leaves the battlefield the result is an automatic loss. Tanks can fire 1 missile per turn. The game will last until one tank is destroyed or disqualified or 1000 turns have passed. Each turn lasts 1 simulated second. The algorithms will be called at the beginning of the turn, allowing the user to call functions. It does not matter which user algorithm is called first, as the _effects_ of calling them do not occur until after both are called.

The functions you can call are found in the API class:

[API Functions Documentation Page ](https://nggamesim.github.io/NGGamSimDocumentation/class_n_g_a_p_i_1_1_a_p_i.html) 

Characteristics of the tank and UAV(speed, firing range, ect) can be found in the counstants page:

[Constants Documentation page](https://nggamesim.github.io/NGGamSimDocumentation/class_n_g_a_p_i_1_1_constants.html)