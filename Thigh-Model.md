## [[Cassie Kinematic Model|Kinematic Model]]  

### Rigid Bodies on Cassie
 
--- [[Pelvis|Pelvis Model]] --- [[Yaw|Yaw Model]] --- [[Hip|Hip Model]] --- Thigh --- [[Knee|Knee Model]] --- [[Shin|Shin Model]] --- [[Tarsus|Tarsus Model]] --- [[Toe|Toe Model]] ---  
--- [[Knee Spring|Knee Spring Model]] --- [[Heel Spring|Heel Spring Model]] --- [[Toe Output Crank|Toe Output Crank Model]] ---  [[Plantar Rod|Plantar Rod Model]] --- [[Achilles Rod|Achilles Rod Model]] ---  
  
### Motors in Cassie
  
--- [[Abduction/Yaw Motors|Abduction and Yaw Motors]] --- [[Hip/Thigh Motors|Hip and Thigh Motors]] --- [[Toe Motor|Toe Motor]] ---  

---  

## Thigh

<img src="../wiki/Images/04-thigh.png" alt="Thigh" height="375">  

### Body Properties:
```
m = 5.52 kg

    |  17969 |   284 | -11685 |                   
J = |    284 | 56284 |    -19 | kg.mm^2
    | -11685 |   -19 |  49756 |

COM = [ 59.5 | 0.1 | -35.8 ] mm
```

### Connects to --> [[Knee|Knee Model]]
```
     | 1 | 0 | 0 | 120 |                   
H1 = | 0 | 1 | 0 |   0 |
     | 0 | 0 | 1 | 4.5 |                  
     | 0 | 0 | 0 |   1 |
```  
### Knee Motor Specs  

**ROM**                 =  -164 to -37 deg  
**Gear ratio**          =   16:1 speed reduction  
**Max motor torque**    =   12.2 N-m  
**Max motor speed**     =   1300 rpm  
**Motor shaft inertia** =   365 kg.mm^2  

### Connects to --> [[Achilles Rod End|Achilles Rod Model]]  
```
Spherical Joint
P1 = [ 0 | 0 | 45 ] mm
```