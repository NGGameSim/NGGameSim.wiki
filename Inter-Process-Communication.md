This page details the network and packet structure of the application, including Lidgren tutorials.

## Network Overview
This simulator uses a decentralized network structure of a server and multiple clients, communicating over TCP/IP protocol (even locally). As mentioned above, there are two major components to the network, which are detailed below.

* **Server** - Runs the master simulation and algorithms, manages communication with all of the clients, and allows admin control over all aspects of the simulation and clients.
* **Client** - Very lightweight application that renders the simulation information, based on data received from the server.

### Tutorials

https://github.com/lidgren/lidgren-network-gen3/wiki/Basics

http://genericgamedev.com/tutorials/lidgren-network-an-introduction-to-networking-in-csharp-games/


#### Server
To include Lidgren in your code:

    using Lidgren.Network;

To start the server:

    NetPeerConfiguration config = new NetPeerConfiguration("NGGameSim");


#### Client
*TODO*