## [[Cassie Kinematic Model|Kinematic Model]]  

### Rigid Bodies on Cassie
 
--- [[Pelvis|Pelvis Model]] --- [[Yaw|Yaw Model]] --- [[Hip|Hip Model]] --- [[Thigh|Thigh Model]] --- [[Knee|Knee Model]] --- [[Shin|Shin Model]] --- [[Tarsus|Tarsus Model]] --- [[Toe|Toe Model]] ---  
--- [[Knee Spring|Knee Spring Model]] --- [[Heel Spring|Heel Spring Model]] --- Toe Output Crank ---  [[Plantar Rod|Plantar Rod Model]] --- [[Achilles Rod|Achilles Rod Model]] ---  
  
---  

## Toe Output Crank

<img src="../wiki/Images/09-toe-output-crank.png" alt="Tarsus" height="375">  

### Body Properties:
```
m = 0.129 kg

    | 30.7 |    0 |  2.6 |                   
J = |    0 | 57.1 |    0 | kg.mm^2
    |  2.6 |    0 | 66.4 |

COM = [ 4.8 | 0 | -2.9 ] mm
```

### Connects to --> [[Plantar Rod|Plantar Rod Model]]
```
Spherical Joint
P1 = [ 55 | 0 | -7.91 ] mm
```  