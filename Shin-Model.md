## [[Cassie Kinematic Model|Kinematic Model]]  

### Rigid Bodies on Cassie
 
--- [[Pelvis|Pelvis Model]] --- [[Yaw|Yaw Model]] --- [[Hip|Hip Model]] --- [[Thigh|Thigh Model]] --- [[Knee|Knee Model]] --- Shin --- [[Tarsus|Tarsus Model]] --- [[Toe|Toe Model]] ---  
--- [[Knee Spring|Knee Spring Model]] --- [[Heel Spring|Heel Spring Model]] --- [[Toe Output Crank|Toe Output Crank Model]] ---  [[Plantar Rod|Plantar Rod Model]] --- [[Achilles Rod|Achilles Rod Model]] ---  
  
### Motors in Cassie
  
--- [[Abduction/Yaw Motors|Abduction and Yaw Motors]] --- [[Hip/Knee Motors|Hip and Knee Motors]] --- [[Toe Motor|Toe Motor]] ---  
  
### [[STL Meshes|STL Meshes]]  

---   

## Shin

<img src="../wiki/Images/07-shin.png" alt="Shin" height="375">  

### Body Properties:
```
m = 0.577 kg

    | 360 |   334 |     0 |                   
J = | 334 | 34132 |     0 | kg.mm^2
    |   0 |     0 | 34111 |

COM = [ 183.4 | 1.2 | 0.2 ] mm
```
  
### Connects to --> [[Tarsus|Tarsus Model]]
```
     | 1 | 0 | 0 | 434.76 |                   
H1 = | 0 | 1 | 0 |     20 |
     | 0 | 0 | 1 |      0 |                  
     | 0 | 0 | 0 |      1 |
```  
  
### Connects to --> [[Plantar Rod|Plantar Rod Model]]
```
Offset = [ 132 | -12 | 0 ] mm
Spring link length = 42 mm
```  