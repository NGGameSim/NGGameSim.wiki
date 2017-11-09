# C# API Functions V1.0

## UAV specific functions
* uav_move_x(x)
  * Moves reconnaissance UAV up **x** units
  * Returns nothing
* uav_move_y(y)
  * Moves reconnaissance UAV up **y** units
  * Returns nothing
* uav_scan()
  * Preforms a scan in (???) number of spaces.
  * Returns boolean on whether or not enemy tank was detected.
  * Limitations: can only be preformed once per turn.

## Tank specific functions
* tank_move_x(x)
  * Moves reconnaissance tank up **x** units
  * Returns nothing
* tank_move_y(y)
  * Moves reconnaissance tank up **y** units
  * Returns nothing
* tank_fire(x,y)
  * Fires shell at coordinates (x,y)
  * Returns nothing
* tank_check_ammo()
  * Returns an integer of the ammo capacity for the tank.

## Universal functions
* rotate_(object)(r)
  * Rotates object r degrees clockwise.
  * Returns nothing.
