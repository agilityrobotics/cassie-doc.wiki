## [[Cassie Kinematic Model|Kinematic Model]]  

### Rigid Bodies on Cassie
 
--- [[Pelvis|Pelvis Model]] --- [[Yaw|Yaw Model]] --- [[Hip|Hip Model]] --- [[Thigh|Thigh Model]] --- [[Knee|Knee Model]] --- [[Shin|Shin Model]] --- [[Tarsus|Tarsus Model]] --- [[Toe|Toe Model]] ---  
--- [[Knee Spring|Knee Spring Model]] --- Heel Spring --- [[Toe Output Crank|Toe Output Crank Model]] ---  [[Plantar Rod|Plantar Rod Model]] --- [[Achilles Rod|Achilles Rod Model]] ---  
  
### Motors in Cassie
  
--- [[Abduction/Yaw Motors|Abduction and Yaw Motors]] --- [[Hip/Knee Motors|Hip and Knee Motors]] --- [[Toe Motor|Toe Motor]] ---  
  
### [[STL Meshes|STL Meshes]]  

---   

## Heel Spring

<img src="../wiki/Images/13-heel-spring.png" alt="Heel Spring" height="375">  

### Body Properties:
```
m = 0.126 kg

    | 30.2 | 15.3 |  0.6 |                   
J = | 15.3 | 1049 | -0.1 | kg.mm^2
    |  0.6 | -0.1 | 1028 |

COM = [ 81 | 2.2 | 0 ] mm
k = 2000 N-m/rad
```

### Connects to --> [[Achilles Rod|Achilles Rod Model]]
```
Spherical Joint
P1 = [ 118.77 | -10 | 0 ] mm
```  