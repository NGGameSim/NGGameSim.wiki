# SimManager Documentation

## Summary

The SimManager file and solution contains, for all intents and purposes, the server for the entire project. This executable and source code handles the following tasks:

* Loading in the user-created ISR Algorithms

* Executing and building the simulation backend for those algorithms

* sending out packets of entity positions to attached clients (SimViewer's).

* Tracking performance and match characteristics during the simulation.

## File Descriptions

### AlgorithmLoader.cs

Controls the loading of algorithm in the algorithm path lines of the Admin GUI.

### NetworkInfoTextArea.cs

Controls the extracting and printing of information in the Network Info box of the Admin GUI.

### Program.cs

Loads main windows for SimManager.

### Server.cs

Self-explanatory. Runs the server side of the simulation. Communicates with clients (SimViewer).

### SimManagerWindow.cs

Controls the layout and functionality of the Admin GUI.

### SimulationManager.cs

The main workhorse behind the simulation, below is a comprehensive list of all relevant methods that control the simulation.

* SetInitialRandomPositions() : Sets the starting positions of both team's tanks and entities. It enforces a minimum starting distance between the two teams.

* UpdateGameState() : Calls all methods that update the state of the simulation. Also sends packets with state information across the network.

* SendNetworkPackets() : Fills packets with state information to be sent across the network.

* checkMissileImpacts() : Checks to see if missiles have hit their set target and if they have successfully hit an enemy tank. Has the potential to end the simulation if a tank impact is detected.

* UpdateMissiles() : Ticks down the counter on number of turns left until missile impact.

* FireNewMissiles() : Fires all new missiles and sets all relevant members of the missile class.

* CheckBounds() : Runs a check to see if any entities are out of bounds.

* UpdateEntityPostions() : Updates positions of the entities based on API calls.

* UAVScan() : Checks if a UAV has detected an enemy tank. If it has, it updates the last known position.






