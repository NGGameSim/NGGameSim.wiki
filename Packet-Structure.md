This page details the memory layout of the packets used by the networking system for the simulator.

Every packet starts with an unsigned integer one byte long (values 0-255 inclusive), called the opcode, which is used to identify the packet type. The layouts below are given in terms of bytes.

### Game Object Update Packet
* Description: Used to send the positions and headings for all of the game objects.
* Opcode: 1
* Frequency: Sent at the end of every server frame to update the clients.
* Layout:
  * `0 - 1`   - Opcode (1)
  * `1 - 5`   - Team 1 Tank Position X (float)
  * `5 - 9`   - Team 1 Tank Position Y (float)
  * `9 - 13`  - Team 1 Tank Heading (float)
  * `13 - 17` - Team 1 UAV Position X (float)
  * `17 - 21` - Team 1 UAV Position Y (float)
  * `21 - 25` - Team 1 UAV Heading (float)
  * `25 - 29` - Team 2 Tank Position X (float)
  * `29 - 33` - Team 2 Tank Position Y (float)
  * `33 - 37` - Team 2 Tank Heading (float)
  * `37 - 41` - Team 2 UAV Position X (float)
  * `41 - 45` - Team 2 UAV Position Y (float)
  * `45 - 49` - Team 2 UAV Heading (float)
  * `49 - 50` - Team 1 Remaining Missiles (UInt8)
  * `50 - 51` - Team 2 Remaining Missiles (UInt8)

### Missile Update Packet
* Description: Contains a list of information about all of the active missiles.
* Opcode: 2
* Frequency: Sent at the end of every server frame where there are active missiles.
* Layout:
  * `0 - 1`   - Opcode (2)
  * `1 - 2`   - Missile Count (UInt8)
  * `2 - end` - Missile Blocks, count of which is equal to the missile count in bytes `1 - 2`
* Missile Block Layout:
  * `0 - 4`   - Missile Position X (float)
  * `4 - 8`   - Missile Position Y (float)
  * `8 - 12`  - Missile Heading (float)
  * `12 - 13` - Missile Team (UInt8)  -  Either `1` for team 1 or `2` for team 2

### Simulation End Packet
* Description: Marks the end of a simulation and encodes information about the result.
* Opcode: 3
* Frequency: Whenever a simulation ends.
* Layout:
  * `0 - 1`  - Opcode (3)
  * `1 - 2`  - Result (UInt8)  -  The game result
    * `0` for draw
    * `1` for team 1 win, by destroying team 2
    * `2` for team 2 win, by destroying team 1
    * `3` for team 1 win, by team 2 going out of bounds
    * `4` for team 2 win, by team 1 going out of bounds
  * `2 - 6`  - Total Frame Count (UInt32)  -  The number of frames the simulation ran for
  * `6 - 10` - Total Time (float)  -  The number of seconds that the simulation ran for