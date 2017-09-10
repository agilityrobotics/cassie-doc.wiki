## [[Cassie Kinematic Model|Kinematic Model]]  

### Rigid Bodies on Cassie
 
--- [[Pelvis|Pelvis Model]] --- [[Yaw|Yaw Model]] --- Hip --- [[Thigh|Thigh Model]] --- [[Knee|Knee Model]] --- [[Shin|Shin Model]] --- [[Tarsus|Tarsus Model]] --- [[Toe|Toe Model]] ---  
--- [[Knee Spring|Knee Spring Model]] --- [[Heel Spring|Heel Spring Model]] --- [[Toe Output Crank|Toe Output Crank Model]] ---  [[Plantar Rod|Plantar Rod Model]] --- [[Achilles Rod|Achilles Rod Model]] ---  
  
### Motors in Cassie
  
--- [[Abduction/Yaw Motors|Abduction and Yaw Motors]] --- [[Hip/Thigh Motors|Hip and Thigh Motors]] --- [[Toe Motor|Toe Motor]] ---  

---  

## Hip

<img src="../wiki/Images/03-hip.png" alt="Hip" height="375">  

### Body Properties:
```
m = 1.17 kg

    |  842 |  0.2 | -0.6 |                   
J = |  0.2 | 6076 |    0 | kg.mm^2
    | -0.6 |    0 | 6436 |

COM = [ -55.7 | 0 | 0 ] mm
```

### Connects to --> [[Thigh|Thigh Model]]
```
     | 1 | 0 | 0 | 0 |                   
H1 = | 0 | 1 | 0 | 0 |
     | 0 | 0 | 1 | 0 |                  
     | 0 | 0 | 0 | 1 |
```  
### Hip Motor Specs  

**ROM**                 =  -50 to 80 deg  
**Gear ratio**          =   16:1 speed reduction  
**Max motor torque**    =   12.2 N-m  
**Max motor speed**     =   1300 rpm  
**Motor shaft inertia** =   365 kg.mm^2  