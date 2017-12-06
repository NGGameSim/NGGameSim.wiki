Call Algorithm Updates  
Interpolate current->target speeds/headings  
  -Catmull-Rom  
Position Updates  
Check for Out-Of-Bounds  
Fire New Missiles  
Handle Existing Missiles  
  -Source, Target, Countdown  
  -If countdown == 0  
    -Where did we hit?  
    -Mark if someone dead  
Check who is dead->win, lose, draw  
Repeat  