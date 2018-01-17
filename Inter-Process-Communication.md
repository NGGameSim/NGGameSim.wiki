This page details the network and packet structure of the application, including Lidgren tutorials.

## Network Overview
This simulator uses a decentralized network structure of a server and multiple clients, communicating over TCP/IP protocol (even locally). As mentioned above, there are two major components to the network, which are detailed below.

* **Server** - Runs the master simulation and algorithms, manages communication with all of the clients, and allows admin control over all aspects of the simulation and clients.
* **Client** - Very lightweight application that renders the simulation information, based on data received from the server.

The packet structure can be found [[Here|Packet Structure]].

#### Tutorials

https://github.com/lidgren/lidgren-network-gen3/wiki/Basics

http://genericgamedev.com/tutorials/lidgren-network-an-introduction-to-networking-in-csharp-games/


#### Server
To include Lidgren in your code:

    using Lidgren.Network;

To start the server:

    NetServer server;
    NetPeerConfiguration config = new NetPeerConfiguration("NGGameSim");
    config.Port = 8100;
    config.LocalAddress = new System.Net.IPAddress(new byte[] { 127, 0, 0, 1 });
    config.MaximumConnections = 5;
    server = new NetServer(config);
    server.Start();

To receive a message from client:

    while ((msg = server.ReadMessage()) != null)
    {
         Console.WriteLine("Message Type: " + msg.MessageType);
         switch (msg.MessageType)
         {
             case NetIncomingMessageType.Data:
             int dataInt = msg.ReadInt32();
             string dataStr = msg.ReadString();
                
             break;
             default: break;
         }
         server.Recycle(msg);
    }

It is important to not that msg.ReadInt32(); will delete the Int and msg.ReadString() will delete the string so they can only be run once.

To send a message to client you must have the NetConnection to that specific client. This can be aquired in inmsg.SenderConnection when the client sends the server a message:

     NetOutgoingMessage outmsg = server.CreateMessage();
     outmsg.Write("Your message");
     outmsg.Write(1);
     server.SendMessage(outmsg, inmsg.SenderConnection, NetDeliveryMethod.ReliableOrdered);

outmsg.Write("Your message") will send a message that will be processed as a string. In contrast, 1 will be sent as an integer, and these will be processed individually. 

#### Client

To start the client and connect to the server:

    NetPeerConfiguration config = new NetPeerConfiguration("NGGameSim");
    NetClient _client;
    _client = new NetClient(config);
    _client.Start();
    _client.Connect("127.0.0.1", 8100);

Sending a message to the server is the same as the server sending a message to the client, however without inmsg.SenderConnection:
 
    _client.SendMessage(outmsg, NetDeliveryMethod.ReliableOrdered);

Recieving messages from the server works in the same way as it does in the server.