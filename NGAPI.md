# NGAPI Documentation

## Summary

This project holds all of the entity classes as well as the API, constants, and the base class for the algorithm. It is worth noting that most classes in this project are marked internal. The internals in this project are forwarded to the SimViewer and SimManager projects, allowing them to be accessed by the simulation engine itself, while still hiding them from the algorithms to prevent cheating.

## File Descriptions

Below is a comprehensive description of the function of all files.

### Algorithm.cs

Base class for algorithms. Only contains an abstract function for Update() which is to be overridden by algorithm developers.

### API.cs

Source code for the API. More information can be found in the C# API Functions section.

### Constants.cs

Contains all constants that effect the simulation. Constants are named to be self explanatory.

### Entity.cs

Base class for all entities in the simulation. Members are named to be self explanatory.

### EntityUtility.cs

Utility for determining the number of turns required to perform a movement. Not used.

### Enums.cs

File meant to hold any enums needed in the simulation. Not used.

### Missile.cs

Holds all relevant members for tracking missile information. Members are named to be self explanatory.

### Position.cs

Class used to represent the position of entities. It is constructed using X and Y positions which are defined as floats. Also, contains a useful "DistanceTo" function which can be used to calculate the distance between two positions. It is used in the SimManager update code.

### Simulation.cs

Base class for the simulation itself. Contains instances of two teams. The actual instance of the simulation referenced by the algorithms exists in the SimManager application.

### Tank.cs

Extends entity class with added information relevant to the Tanks themselves. Members are named to be self explanatory.

### Team.cs

Base class for teams. Contains an instance of one tank and one UAV as well as a list of which missiles were fired by that team.

### UAV.cs

Extends entity class with added information relevant to the UAVs themselves. Members are named to be self explanatory.