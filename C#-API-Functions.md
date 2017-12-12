# C# API Functions V1.2
```csharp
Position Get{Tank,UAV}Position()
```
Int Get{Tank,UAV}Speed()  
Int Get{Tank,UAV}Heading()  
Int GetRemainingMissiles()  
  
Position GetLastKnownPosition()  
* Returns FriendlyUAV.LastKnownPosition. 
Bool DetectedThisTurn()  
* Returns FriendlyUAV.DetectedThisTurn. Indicates if the enemy tank was detected by the UAV this turn.
  
Void Set{Tank,UAV}Speed(Int TargetSpeed)  
Void Set{Tank,UAV}Heading(Int TargetHeading)  
  
Bool Fire(TargetPosition)  
* Attempts to fire at the TargetPosition. Returns 'true' on a hit. Returns 'false' on a miss or failure to fire.
Bool CanFire() 
* Returns 'true' if the tank has ammo and has not already fired this turn. Returns 'false' otherwise.

### Constants
ViewRadius  
* The radius at which the UAV can see around it for the enemy tank.

BoomRange  
* The range within which a tank can fire at another tank.