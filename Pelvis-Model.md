## [[Cassie Kinematic Model|Kinematic Model]]  

### Rigid Bodies on Cassie
 
--- Pelvis --- [[Yaw|Yaw Model]] --- [[Hip|Hip Model]] --- [[Thigh|Thigh Model]] --- [[Knee|Knee Model]] --- [[Shin|Shin Model]] --- [[Tarsus|Tarsus Model]] --- [[Toe|Toe Model]] ---  
--- [[Knee Spring|Knee Spring Model]] --- [[Heel Spring|Heel Spring Model]] --- [[Toe Output Crank|Toe Output Crank Model]] ---  [[Plantar Rod|Plantar Rod Model]] --- [[Achilles Rod|Achilles Rod Model]] ---  
  
### Motors in Cassie
  
--- [[Abduction/Yaw Motors|Abduction and Yaw Motors]] --- [[Hip/Thigh Motors|Hip and Thigh Motors]] --- [[Toe Motor|Toe Motor]] ---  

---   

## Pelvis

<img src="../wiki/Images/01-pelvis.png" alt="Pelvis" height="375">  

### Body Properties:
```
m = 10.33 kg

    | 94158 |  169  | 15026  |                   
J = |  169  | 84066 |  516   | kg.mm^2
    | 15026 |  516  | 112770 |

COM = [ 50.7 | 0 | 28.4 ] mm
```

### Pelvis COM --> Abduction gimbal origin
```
     | 0  | 0 | 1 |  21 |                   
H1 = | 0  | 1 | 0 | 135 |
     | -1 | 0 | 0 |  0  |                  
     | 0  | 0 | 0 |  1  |
```

### Abduction gimbal origin --> [[Yaw gimbal|Yaw Model]] origin
```
     | 0 | 0 | -1 |  0  |                   
H2 = | 0 | 1 | 0  |  0  |
     | 1 | 0 | 0  | -70 |                  
     | 0 | 0 | 0  |  1  |
```

### Abduction Motor Specs

**ROM**                 =  -15 to 22.5 deg  
**Gear ratio**          =   25:1 speed reduction  
**Max motor torque**    =   4.5 N-m  
**Max motor speed**     =   2900 rpm  
**Motor shaft inertia** =   61 kg.mm^2  