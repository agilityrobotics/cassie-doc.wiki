## Cassie Kinematic Model 

### Rigid Bodies on Cassie
 
--- [[Pelvis|Pelvis Model]] --- [[Yaw|Yaw Model]] --- [[Hip|Hip Model]] --- [[Thigh|Thigh Model]] --- [[Knee|Knee Model]] --- [[Shin|Shin Model]] --- [[Tarsus|Tarsus Model]] --- [[Toe|Toe Model]] ---  
--- [[Knee Spring|Knee Spring Model]] --- [[Heel Spring|Heel Spring Model]] --- [[Toe Output Crank|Toe Output Crank Model]] ---  [[Plantar Rod|Plantar Rod Model]] --- [[Achilles Rod|Achilles Rod Model]] ---  
  
### Motors in Cassie
  
--- [[Abduction/Yaw Motors|Abduction and Yaw Motors]] --- [[Hip/Knee Motors|Hip and Knee Motors]] --- [[Toe Motor|Toe Motor]] ---  
  
### [[STL Meshes|STL Meshes]]  

---
  
### General Information

Inertia matrices represent the inertia tensor at the mass-center of a body and aligned with body coordinates.
Since the inertia tensor is symmetric, we use a length-6 vector of its independent components in the form `[Ixx Iyy Izz Ixy Ixz Iyz]`, which is indexed into its matrix form in the order:
```
Ic = [1 4 5
      . 2 6
      . . 3]
```
Center of Mass position is in the form `[x y z]` in body coordinates.

Position and orientation of each body is relative to the parent's coordinate system.

Robot-forward along the X axis (red).
Robot-up along the Z axis (blue).
Robot-left along the Y axis (green).

All joints rotate around their local Z axis and obey the right-hand rule for positive rotations.

Toe and Toe Crank are parallel to eachother.

Thigh and tarsus remain 13 degrees from parallel for undeflected springs.

Neutral pose aligns all leg coordinate frames, straightening the leg.

The following pages detail the left leg's links. The right leg has identical orientations, and negates all offsets in the global Y dimension.

<img src="../wiki/Images/00-cassie.PNG" alt="Cassie" height="395" width="187" />