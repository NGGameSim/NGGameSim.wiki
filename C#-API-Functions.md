# C# API Functions V1.2
Position Get{Tank,UAV}Position()  
Int Get{Tank,UAV}Speed()  
Int Get{Tank,UAV}Heading()  
Int GetRemainingMissiles()  
  
Position GetLastKnownPosition()  
Bool DetectedThisTurn()  
  
Void Set{Tank,UAV}Speed(Int TargetSpeed)  
Void Set{Tank,UAV}Heading(Int TargetHeading)  
  
Bool Fire(TargetPosition)  
Bool CanFire() 

### Constants
ViewRadius  
BoomRange