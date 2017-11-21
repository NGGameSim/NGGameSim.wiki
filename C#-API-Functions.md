# C# API Functions V1.1.1

### UAV specific functions
* uav_set_direction(Heading, Direction)
  * Sends asynchronous (non-blocking) command that sets the new heading with respective direction. (Left/right)
  * Upon successful return, returns newly set heading
  * Upon unsuccessful return, returns previous heading.
* uav_set_speed(Speed)
  * Sends asynchronous command to set the new speed.
    * Speeds: Slow, Medium, Fast.
  * Returns nothing
* uav_scan()
  * Preforms a scan in (???) number of spaces/units.
  * Returns boolean on whether or not enemy tank was detected.
  * Limitations: can only be preformed once per turn.

### Tank specific functions
* tank_set_direction(Heading, Direction)
  * Sends asynchronous (non-blocking) command that sets the new heading with respective direction. (Left/right)
  * Upon successful return, returns newly set heading
  * Upon unsuccessful return, returns previous heading.
* tank_set_speed(Speed)
  * Sends asynchronous command to set the new speed.
    * Speeds: Slow, Medium, Fast.
  * Returns nothing
* tank_fire(Heading, Power)
  * Fires shell at Heading with Power
  * Returns Boolean whether successfully fired.
* tank_get_ammo()
  * Returns an integer of the remaining ammo in the tank.

