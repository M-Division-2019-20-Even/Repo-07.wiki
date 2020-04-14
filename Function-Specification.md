# FUNCTION SPECIFICATIONS
|FUNCTIONS|SPECIFICATIONS|
|-|-|
|1.Linear movement of the bot|Here,the bot moves on either side of  the board as per the input.|
|2.Angular movement of the bot|The bot adjusts its direction such that coin and striker is collinear with the pocket.|
|3.Striking of the coins|After adjusting the direction the striking part of the bot hits the striker so that coin reaches the pocket|

## SUBSYSTEMS
1.Movement Unit.

2.Rotating Unit.

3.Striking Unit.
### INTERFACE PERFORMANCE SPECIFICATIONS
|Movement Unit|Rotating Unit|Striking Unit|
|-|-|-|
|Material interaction|Material:Rotating part of the bot is attached to the movement unit.|-------|              
|Data interaction|----------|---------|
|spatial interaction|Degrees of freedom is 1 w.r.t to movement part(Rotation is along x-axis i.e. clockwise and anti clockwise)|-----------|

|Rotating Unit|Movement Unit|Striking Unit|
|-|-|-|
|Material interaction|Material:Movement part is attached to the rotating unit.|Material:Striking part is attached to the Rotating Unit.|
|Data interaction|---------|---------|
Spatial interaction|Degrees of freedom is 1 w.r.t rotating unit(left and right(linear motion) along x-axis)|Degrees of freedom is 1 w.r.t. to rotating unit(1.along y-axis for striking the coin.)|

|Striking Unit|Movement Unit |Rotating Unit|
|-|-|-|
|Material interaction|--------|Material:Rotating part attached to striking unit.| 
|Data interaction|---------|-----------|
|Spatial interaction|----------|Degrees of freedom is 1(clockwise and anti clockwise)|
