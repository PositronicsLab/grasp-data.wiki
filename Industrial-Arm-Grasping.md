### Table of Contents  

[Scenario](#scenario)  
[Experiments](#experiments)  
-[Control](#control)  
-[Tuned](#tuned)  
-['Infinite' μ](#infinitemu)  
-[Primitive/Tessellation](#tessellation)  
-[Inertial Modification](#inertialmod)  

==========================
<a name="scenario" href="#"></a>
### Scenario

![Industrial Arm](https://github.com/semajrolyat/reveal-scenarios/wiki/images/industrial_arm.png "UR10 Arm with Schunk MPG-80 hand")

For the industrial arm scenario, we acquired a model of the UR10 robotic arm from the ROS Industrial repository and converted it to GAZEBO’s SDF format.  We combined this with a model that we composed of the Schunk MPG-80 hand, using CAD files from the manufacturer (and its technical schematics).  We mated the Schunk hand to the UR10 arm to produce a 6-DOF arm with parallel gripper.  The inertial properties for the UR10 arm came from the UR10’s URDF (and are presumably accurate).  The inertial properties for the Schunk hand were set by approximating the bounding volume of the palm assembly and the individual fingers with boxes and apportioning the mass of the palm to be 80% of the total mass (described in the hand schematics); each of the two fingers were assigned the remaining 20% of the total mass.  The box approximations were used for collision geometries in the geometric primitive experiments and the CAD meshes were used for collision geometries in the tessellated mesh experiments.  The gripper prismatic joints were constrained by joint limits derived from the stroke per finger (defined in the schematics).  Each gripper is actuated toward closure with 100N of force, which should be sufficient to maintain force closure on even dense objects.

The object to be grasped was modeled as a simple cube with equal dimensions of 100mm. This provided us with a primitive/primitive representation, which we hypothesized would yield more robust grasping than using primitive/mesh or mesh/mesh-based experiments.  For the geometric primitive experiments a collision box was used; for the tessellated mesh experiments, a mesh was generated in BLENDER using the same dimensions as the cube.  The mass of the object to be grasped was set to 1 kg, and its inertial tensor was derived from a box with given dimensions and mass.

The arm controller was designed to move the arm through randomized sinusoidal trajectories for all joints using PD-control.  The amplitude of each sinusoid was tuned to be as large as possible without the arm colliding with either itself or the ground plane.  The prismatic joints controlling the grippers applied 100N of constant force.

==========================
<a name="experiments" href="#"></a>
### Experiments

==========================

<a name="control" href="#"></a>
#### Control

![Primitive Block/Primitive Hand Collision Geometry (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-primitiveall.png "Primitive Block/Primitive Hand Collision Geometry (High Friction)")

![Primitive Block/Primitive Hand Collision Geometry ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-primitiveall.png "Primitive Block/Primitive Hand Collision Geometry ('Infinite' Friction)")

==========================

<a name="tuned" href="#"></a>
#### Tuned

==========================

<a name="infinitemu" href="#"></a>
#### 'Infinite' μ

==========================

<a name="tessellation" href="#"></a>
#### Primitive\Tessellation

![Polygonal Block/Primitive Hand Collision Geometry (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-polygonalblock.png "Polygonal Block/Primitive Hand Collision Geometry (High Friction)")

![Polygonal Block/Primitive Hand Collision Geometry ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-polygonalblock.png "Polygonal Block/Primitive Hand Collision Geometry ('Infinite' Friction)")

![Primitive Block/Polygonal Hand Collision Geometry (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-polygonalhand.png "Primitive Block/Polygonal Hand Collision Geometry (High Friction)")

![Primitive Block/Polygonal Hand Collision Geometry ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-polygonalhand.png "Primitive Block/Polygonal Hand Collision Geometry ('Infinite' Friction)")

![Polygonal Block/Polygonal Hand Collision Geometry (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-polygonalall.png "Polygonal Block/Polygonal Hand Collision Geometry (High Friction)")

![Polygonal Block/Polygonal Hand Collision Geometry ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-polygonalall.png "Polygonal Block/Polygonal Hand Collision Geometry ('Infinite' Friction)")

==========================

<a name="inertialmod" href="#"></a>
#### Inertial Modification

![Inertial 1/1 Modification (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-inertialmod_1x.png "Inertial 1/1 Modification (High Friction)")

![Inertial 1/1 Modification ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-inertialmod_1x.png "Inertial 1/1 Modification ('Infinite' Friction)")

![Inertial 1/2 Modification (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-inertialmod_2x.png "Inertial 1/2 Modification (High Friction)")

![Inertial 1/2 Modification ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-inertialmod_2x.png "Inertial 1/2 Modification ('Infinite' Friction)")

![Inertial 1/3 Modification (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-inertialmod_3x.png "Inertial 1/3 Modification (High Friction)")

![Inertial 1/3 Modification ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-inertialmod_3x.png "Inertial 1/3 Modification ('Infinite' Friction)")

![Inertial 1/4 Modification (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-inertialmod_4x.png "Inertial 1/4 Modification (High Friction)")

![Inertial 1/4 Modification ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-inertialmod_4x.png "Inertial 1/4 Modification ('Infinite' Friction)")

![Inertial 1/10 Modification (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-inertialmod_10x.png "Inertial 1/10 Modification (High Friction)")

![Inertial 1/10 Modification ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-inertialmod_10x.png "Inertial 1/10 Modification ('Infinite' Friction)")

==========================