## [[Cassie Kinematic Model|Kinematic Model]]  

### Rigid Bodies on Cassie
 
--- [[Pelvis|Pelvis Model]] --- [[Yaw|Yaw Model]] --- [[Hip|Hip Model]] --- [[Thigh|Thigh Model]] --- [[Knee|Knee Model]] --- [[Shin|Shin Model]] --- [[Tarsus|Tarsus Model]] --- [[Toe|Toe Model]] ---  
--- [[Knee Spring|Knee Spring Model]] --- [[Heel Spring|Heel Spring Model]] --- [[Toe Output Crank|Toe Output Crank Model]] ---  [[Plantar Rod|Plantar Rod Model]] --- [[Achilles Rod|Achilles Rod Model]] ---  
  
### Motors in Cassie
  
--- [[Abduction/Yaw Motors|Abduction and Yaw Motors]] --- [[Hip/Knee Motors|Hip and Knee Motors]] --- [[Toe Motor|Toe Motor]] ---  
  
### [[STL Meshes|STL Meshes]]  

---   

## Toe

<img src="../wiki/Images/10-toe.PNG" alt="Toe" height="375">  

### Body Properties:
```
m = 0.150 kg

    |   287 | -98.6 | -1.5 |                   
J = | -98.6 |   171 |  0.2 | kg.mm^2
    |  -1.5 |   0.2 |  449 |

COM = [ 4.7 | 27.5 | -0.1 ] mm
```

### Origin --> Midfoot
```
H1 Euler Angles = [ 0 | -140 | -90 ] deg, ZYX
H1 Offset = [17.62 | 52.19 | 0 ] mm
End-to-end Toe Length = 180 mm
```  
### Connects to --> [[Plantar Rod|Plantar Rod Model]]  
```
Spherical Joint
P1 = [ 55 | 0 | 7.76 ] mm
```  
Kinematically constrained to remain parallel to [[toe output crank|Toe Output Crank Model]]