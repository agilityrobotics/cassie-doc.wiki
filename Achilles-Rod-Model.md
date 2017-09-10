## [[Cassie Kinematic Model|Kinematic Model]]  

### Rigid Bodies on Cassie
 
--- [[Pelvis|Pelvis Model]] --- [[Yaw|Yaw Model]] --- [[Hip|Hip Model]] --- [[Thigh|Thigh Model]] --- [[Knee|Knee Model]] --- [[Shin|Shin Model]] --- [[Tarsus|Tarsus Model]] --- [[Toe|Toe Model]] ---  
--- [[Knee Spring|Knee Spring Model]] --- [[Heel Spring|Heel Spring Model]] --- [[Toe Output Crank|Toe Output Crank Model]] ---  [[Plantar Rod|Plantar Rod Model]] --- Achilles Rod ---  
  
### Motors in Cassie
  
--- [[Abduction/Yaw Motors|Abduction and Yaw Motors]] --- [[Hip/Knee Motors|Hip and Knee Motors]] --- [[Toe Motor|Toe Motor]] ---  
  
### [[STL Meshes|STL Meshes]]  

---   

## Achilles Rod

<img src="../wiki/Images/12-achilles-rod.png" alt="Achilles Rod" height="375">  

### Body Properties:
```
m = 0.157 kg

    | 4 |     0 |     0 |                   
J = | 0 | 14061 |     0 | kg.mm^2
    | 0 |     0 | 14061 |

COM = [ 247.2 | 0 | 0 ] mm
Eye-to-eye length = 501.2 mm
```
Connects the [[thigh|Thigh Model]] to the [[heel spring|Heel Spring Model]].  
Both ends are spherical joints.