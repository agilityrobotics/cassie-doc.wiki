## [[Cassie Kinematic Model|Kinematic Model]]  

### Rigid Bodies on Cassie
 
--- [[Pelvis|Pelvis Model]] --- [[Yaw|Yaw Model]] --- [[Hip|Hip Model]] --- [[Thigh|Thigh Model]] --- [[Knee|Knee Model]] --- [[Shin|Shin Model]] --- [[Tarsus|Tarsus Model]] --- [[Toe|Toe Model]] ---  
--- Knee Spring --- [[Heel Spring|Heel Spring Model]] --- [[Toe Output Crank|Toe Output Crank Model]] ---  [[Plantar Rod|Plantar Rod Model]] --- [[Achilles Rod|Achilles Rod Model]] ---  
  
### Motors in Cassie
  
--- [[Abduction/Yaw Motors|Abduction and Yaw Motors]] --- [[Hip/Knee Motors|Hip and Knee Motors]] --- [[Toe Motor|Toe Motor]] ---  
  
### [[STL Meshes|STL Meshes]]  

---   

## Knee Spring

<img src="../wiki/Images/06-knee-spring.png" alt="Knee Spring" height="375">  

### Body Properties:
```
m = 0.186 kg

    | 54.3 | 46.0 |    0 |                   
J = | 46.0 | 1712 |    0 | kg.mm^2
    |    0 |    0 | 1669 |

COM = [ 83.6 | 3.4 | 0 ] mm
k = 2300 N-m/rad
```

### Connects to --> [[Knee|Knee Model]]
```
L1 = [ 132 | -5 | 0 ] mm
```  
