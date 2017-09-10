## [[Cassie Kinematic Model|Kinematic Model]]  

### Rigid Bodies on Cassie
 
--- [[Pelvis|Pelvis Model]] --- [[Yaw|Yaw Model]] --- [[Hip|Hip Model]] --- [[Thigh|Thigh Model]] --- Knee --- [[Shin|Shin Model]] --- [[Tarsus|Tarsus Model]] --- [[Toe|Toe Model]] ---  
--- [[Knee Spring|Knee Spring Model]] --- [[Heel Spring|Heel Spring Model]] --- [[Toe Output Crank|Toe Output Crank Model]] ---  [[Plantar Rod|Plantar Rod Model]] --- [[Achilles Rod|Achilles Rod Model]] ---  
  
### Motors in Cassie
  
--- [[Abduction/Yaw Motors|Abduction and Yaw Motors]] --- [[Hip/Knee Motors|Hip and Knee Motors]] --- [[Toe Motor|Toe Motor]] ---  
  
### [[STL Meshes|STL Meshes]]  

---   

## Knee

<img src="../wiki/Images/05-knee.png" alt="Knee" height="375">  

### Body Properties:
```
m = 0.758 kg

    | 2159 |  956 |  2.8 |                   
J = |  956 | 1438 |  0.7 | kg.mm^2
    |  2.8 |  0.7 | 3344 |

COM = [ 23.0 | 32.1 | -2.2 ] mm
```

### Connects to --> [[Shin|Shin Model]]
```
     | 1 | 0 | 0 | 60.68 |                   
H1 = | 0 | 1 | 0 | 47.41 |
     | 0 | 0 | 1 |     0 |                  
     | 0 | 0 | 0 |     1 |
```  
  
### Connects to --> [[Knee Spring Base|Knee Spring Model]]  
```
     | 1 | 0 | 0 | 60.68 |                   
H2 = | 0 | 1 | 0 | 82.41 |
     | 0 | 0 | 1 |     0 |                  
     | 0 | 0 | 0 |     1 |
  
k = 2300 N-m/rad
```  