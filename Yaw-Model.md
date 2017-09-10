## [[Cassie Kinematic Model|Kinematic Model]]  

### Rigid Bodies on Cassie
 
--- [[Pelvis|Pelvis Model]] --- Yaw --- [[Hip|Hip Model]] --- [[Thigh|Thigh Model]] --- [[Knee|Knee Model]] --- [[Shin|Shin Model]] --- [[Tarsus|Tarsus Model]] --- [[Toe|Toe Model]] ---  
--- [[Knee Spring|Knee Spring Model]] --- [[Heel Spring|Heel Spring Model]] --- [[Toe Output Crank|Toe Output Crank Model]] ---  [[Plantar Rod|Plantar Rod Model]] --- [[Achilles Rod|Achilles Rod Model]] ---  
  
### Motors in Cassie
  
--- [[Abduction/Yaw Motors|Abduction and Yaw Motors]] --- [[Hip/Thigh Motors|Hip and Thigh Motors]] --- [[Toe Motor|Toe Motor]] ---  

---  

## Yaw

<img src="../wiki/Images/02-yaw.png" alt="Yaw" height="375">  

### Body Properties:
```
m = 1.82 kg

    | 2722 |  0.7 |  1.5 |                   
J = |  0.7 | 5586 |  2.6 | kg.mm^2
    |  1.5 |  2.6 | 4638 |

COM = [ 25.7 | 0.1 | 17.9 ] mm
```

### Connects to --> [[Hip|Hip Model]]
```
     |  0 | 1 |  0 |   0 |                   
H1 = |  0 | 0 | -1 |   0 |
     | -1 | 0 |  0 | -90 |                  
     |  0 | 0 |  0 |   1 |
```  
### Yaw Motor Specs

**ROM**                 =  -22.5 to 22.5 deg  
**Gear ratio**          =   25:1 speed reduction  
**Max motor torque**    =   4.5 N-m  
**Max motor speed**     =   2900 rpm  
**Motor shaft inertia** =   61 kg.mm^2  