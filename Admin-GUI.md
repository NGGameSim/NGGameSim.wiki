# Admin GUI Documentation

## Summary

The admin GUI runs through SimulationManager and will allow the administrators to select algorithms to match by typing in a path to the algorithms or using the browse feature. The text boxes should be left blank in order to run the stupid (test) algorithms. 

## Game Mode Options

There are two options to run the algorithms:

* Single Game: This will run one single game at normal speed. The simulation will halt at the conclusion of the game.

* N Games: This will run N-Number of games at an  and keep track of the resulting winners and win percentages. Note, that this feature has not been fully debugged and is still prone to bugs and/or crashes.

## State Information

The GUI also textually displays the following state information:

* UAV/Tank Position: X and Y coordinates of both team's entities. Updated live.

* Missiles Left: Amount of missiles left for each team.

* Enemy Last Seen: Last known position of the enemy team's tank.

* N Games Information: Only updated when running N-Games. Game number and win percentage are displayed.

## Network Information

The following information will be relevant if the simulation is being shared across the network:

* BitRate: Data being sent across the network

* Server IP: This is the IP the server is running on and the IP that the SimViewer (client) needs to connect to.

## How to run a game

The following are step by step instructions to run a game:

1. Use the file browser to load the algorithms. Leave one (or both) lines blank if you intend to use the stupid (test) algorithms

2. Select either single game or N-Games. If N-Games is selected, enter the number of games to be run.

3. Click "LAUNCH".

4. At the conclusion of the simulation, either launch again or exit out.







