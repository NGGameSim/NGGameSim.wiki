These are what I'm assuming in writing the code in API_Control.cs:

1. Tanks are 1 hit kill.
2. The UAV can instantaneously change direction, unlike the tank.
3. The tank turns 45 degrees in a single turn and does not cease to move when it is turning. 
4. If the user changes the tank direction, it will move its heading by 45 degrees and then will move itself. 
5. The missile travels and hits the other tank in a single turn, in other words if tank1 is at position xy and in the same turn the other algorithm fires his missle at position xy, the other tank is dead. 
6. When the UAV detects the tank in a given range, it only returns "true," if does not return the exact position.