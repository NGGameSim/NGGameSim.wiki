You are writing an program to control a tank and a UAV on a simulated battlefield. The UAV will fly at a fixed altitude and detect the opposing tank's position if it is within its scanning radius of X meters. Tanks will be armed with five missiles, automatically re-loading after both tanks run out of missiles. Tanks are 1 hit kill and if either the tank or the UAV leaves the battlefield the result is an automatic loss.

The battlefield is a square 40,000 meters wide, centered on the point (0,0). You can get the tank and UAV's position in meters from the center of the battlefield. You can get and set the speed in meters per second and heading in angles.(With angle 0 corresponding to a tank going in the positive X direction and with angle values ranging from 0 to 360) The changing of the heading and speed will not be instantaneous, rather it is defined by the constants shown below. The game will last until one tank is destroyed or disqualified or X turns have passed. 

Each turn lasts X seconds. The algorithms will be called at the beginning of the turn, allowing the user to call functions. It does not matter which user algorithm is called first, as the _effects_ of calling them do not occur until after both are called. The following are the characteristics and limits of the tank and UAV.

Maximum tank speed: 13 meters per second.

Maximum tank acceleration and deceleration: X meters per second per second.

Maximum tank turning speed: X angles per second.

Maximum UAV speed: X meters per second.

Maximum UAV acceleration and deceleration: X meters per second per second.

Maximum UAV turning speed: X angles per second.

Number of missiles a tank can fire in one turn: X.

Tank Firing Range: X meters.

UAV Scanning Range: X meters. 

Missile Speed: X meters per second.

The full list of algorithm functions can be found [here](http://htmlpreview.github.io/?https://github.com/NGGameSim/NGGameSim/blob/autodoc/Documentation/html/class_n_g_a_p_i_1_1_a_p_i.html).