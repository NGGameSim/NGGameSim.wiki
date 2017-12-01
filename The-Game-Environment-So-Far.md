-Each "turn" simulates 1 second occurring in the simulation. Each unit of length in our simulation represents 1 meter. 

-In each turn the user's algorithm is run first. Then the program changes the direction and speed and then moves the tank. Thus, if the user runs SetUAVSpeed(Speed.High) and it is currently medium, it will change the speed to high and then move it. 

-Since the tank has a firing range of 4000 meters, the bounds of field should be a square measuring 40000 meters, centered on 0,0.

-The UAV and Tank will be set to the same random position at the start of each round. Since the firing range is limited, the UAV will not be very useful if it is outside the tank's firing range. 

-The maximum number of turns in a game is 100,000. If it runs over this time limit the result of the game is a draw. 

-The tank turns 45 degrees in 1 second, and is restricted to the cardinal directions. 

-The tank has a firing range of 4000 meters.(Real life firing range of m1 Abrams.)

-The tank's gun has a blast radius of 22 meters.(Real life blast radius of m1 Abrams.) Tanks are 1 hit kill

-The tank has a maximum speed of 13.4 meters per second.(Real life off road speed of m1 Abrams.) This gives it a decent probability of escaping the blast radius in a single turn. The Medium speed is 8 meters per second, and the low speed is 4 meters per second. It takes 2 seconds to accelerate from low to high, but only 1 to decelerate from high to low. We should consider allowing it to remain at rest but currently the only speeds are Low, Med, and High. 

-The missile travels and hits the enemy tank in a single turn, thus if the algorithm fires its missile and the enemy tank is in range, it's dead. 

-The UAV turns 45 degrees in 1 second, and is restricted to the cardinal directions. 

-The UAV has a maximum speed of 45 meters per second.(approximately 100 mph) Its medium speed is 30 meters per second and its low speed is 15 meters per second. It requires 1 second to move between speeds.

-When the UAV detects the tank in a given range, it only returns "true," if does not return the exact position.

-When the Tank and UAV are changing direction they can move either left or right. I changed the code in API_Control to allow this to happen. If you want to change the heading by 180 degrees and are turning right it will end up in a different place then if you are turning left. 