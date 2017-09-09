--- [[Pelvis|Kinematic Model: Pelvis]] --- [[Yaw|Kinematic Model: Yaw]] --- [[Hip|Kinematic Model: Hip]] --- [[Thigh|Kinematic Model:Thigh]] --- [[Knee|Kinematic Model: Knee]] --- [[Shin|Kinematic Model: Shin]] --- [[Tarsus|Kinematic Model: Tarsus]] --- [[Toe|Kinematic Model: Toe]] ---  
--- [[Knee Spring|Kinematic Model: Knee Spring]] --- [[Heel Spring|Kinematic Model: Heel Spring]] --- [[Toe Output Crank|Kinematic Model: Toe Output Crank]] ---  [[Plantar Rod|Kinematic Model: Plantar Rod]] --- [[Achilles Rod|Kinematic Model: Achilles Rod]] ---  
  
---  

# Yaw

<img src="../wiki/Images/02-yaw.png" alt="Pelvis" height="375">  

### Body Properties:
```
m = 1.82 kg

    | 2722 |  0.7 |  1.5 |                   
J = |  0.7 | 5586 |  2.6 | kg.mm^2
    |  1.5 |  2.6 | 4638 |

COM = [ 25.7 | 0.1 | 17.9 ] mm
```

### Connects to --> [[Hip|Kinematic Model: Hip]]
```
     |  0 | 1 |  0 |   0 |                   
T  = |  0 | 0 | -1 |   0 |
     | -1 | 0 |  0 | -90 |                  
     |  0 | 0 |  0 |   1 |
```  
### Yaw Motor Specs

**ROM**                 =  -22.5 to 22.5 deg  
**Gear ratio**          =   25:1 speed reduction  
**Max motor torque**    =   4.5 N-m  
**Max motor speed**     =   2900 rpm  
**Motor shaft inertia** =   61 kg.mm^2  