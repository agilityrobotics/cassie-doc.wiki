## [[Cassie Kinematic Model|Kinematic Model]]  

### Rigid Bodies on Cassie
 
--- [[Pelvis|Pelvis Model]] --- [[Yaw|Yaw Model]] --- [[Hip|Hip Model]] --- [[Thigh|Thigh Model]] --- [[Knee|Knee Model]] --- [[Shin|Shin Model]] --- [[Tarsus|Tarsus Model]] --- [[Toe|Toe Model]] ---  
--- [[Knee Spring|Knee Spring Model]] --- [[Heel Spring|Heel Spring Model]] --- [[Toe Output Crank|Toe Output Crank Model]] ---  Plantar Rod --- [[Achilles Rod|Achilles Rod Model]] ---  
  
### Motors in Cassie
  
--- [[Abduction/Yaw Motors|Abduction and Yaw Motors]] --- [[Hip/Knee Motors|Hip and Knee Motors]] --- [[Toe Motor|Toe Motor]] ---  
  
### [[STL Meshes|STL Meshes]]  

---   

## Plantar Rod

<img src="../wiki/Images/11-plantar-rod.png" alt="Tarsus" height="375">  

### Body Properties:
```
m = 0.119 kg

    |  2.8 |    0 |    0 |                   
J = |    0 | 5530 |    0 | kg.mm^2
    |    0 |    0 | 5530 |

COM = [ 177.9 | 0 | 0 ] mm
Eye-to-eye length = 350.12 mm
```
Connects the [[toe output crank|Toe Output Crank Model]] to the [[toe|Toe Model]].  
Both ends are spherical joints.