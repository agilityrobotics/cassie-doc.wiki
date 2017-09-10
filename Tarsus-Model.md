## [[Cassie Kinematic Model|Kinematic Model]]  

### Rigid Bodies on Cassie
 
--- [[Pelvis|Pelvis Model]] --- [[Yaw|Yaw Model]] --- [[Hip|Hip Model]] --- [[Thigh|Thigh Model]] --- [[Knee|Knee Model]] --- [[Shin|Shin Model]] --- Tarsus --- [[Toe|Toe Model]] ---  
--- [[Knee Spring|Knee Spring Model]] --- [[Heel Spring|Heel Spring Model]] --- [[Toe Output Crank|Toe Output Crank Model]] ---  [[Plantar Rod|Plantar Rod Model]] --- [[Achilles Rod|Achilles Rod Model]] ---  
  
### Motors in Cassie
  
--- [[Abduction/Yaw Motors|Abduction and Yaw Motors]] --- [[Hip/Knee Motors|Hip and Knee Motors]] --- [[Toe Motor|Toe Motor]] ---  
  
### [[STL Meshes|STL Meshes]]  

---   

## Tarsus

<img src="../wiki/Images/08-tarsus.png" alt="Tarsus" height="375">  

### Body Properties:
```
m = 0.782 kg

    |  1125 | -2878 |   -63 |                   
J = | -2878 | 23138 |    36 | kg.mm^2
    |   -63 |    36 | 23947 |

COM = [ 110.5 | -30.6 | -1.3 ] mm
```

### Connects to --> [[Toe Crank|Toe Output Crank Model]]
```
     | 1 | 0 | 0 |    58 |                   
H1 = | 0 | 1 | 0 |   -34 |
     | 0 | 0 | 1 | 22.75 |                  
     | 0 | 0 | 0 |     1 |
```  
  
### Connects to --> [[Heel Spring Base|Heel Spring Model]]  
```
H2 Euler Angles = [ 155.8 | 0.315 | 4.47 ] deg, ZYX
H2 Offset = [ -12.69 | -30.59 | 0.92 ] mm
k = 2000 N-m/rad
```  

### Connects to --> [[Toe|Toe Model]]
```
     | 1 | 0 | 0 | 408 |                   
H3 = | 0 | 1 | 0 | -40 |
     | 0 | 0 | 1 |   0 |                  
     | 0 | 0 | 0 |   1 |
```  
  
Tarsus is 13 degrees from parallel to the [[thigh|Thigh Model]] for an undeflected heel spring. Spring deflection adds to this constant offset.  
### R1 is driven by [[Toe Motor|Toe Motor]].