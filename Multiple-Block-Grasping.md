### Table of Contents  

[Scenario](#scenario)  
[Experiments](#experiments)  
-[Control (1-Block)](#control)  
-[Tuned](#tuned)  
-['Infinite' μ](#infinitemu)  
-[2-Block](#2block)  
-[3-Block](#3block)  
-[4-Block](#4block)  
-[5-Block](#5block)  
-[6-Block](#6block)  
-[7-Block](#7block)  
-[8-Block](#8block)  
-[9-Block](#9block)  
-[10-Block](#10block)  
-[11-Block](#11block)  

==========================
<a name="scenario" href="#"></a>
### Scenario

![Multiple Block Gripper](https://github.com/semajrolyat/reveal-scenarios/wiki/images/multiblock.png "Multiple Block Gripper")

For the multiple block grasp scenario, we modeled a simple manipulator consisting of a fixed base and a pair of parallel grippers.  The grippers are modeled as boxes with dimensions of 200mm x 100mm x 200mm and a mass of 1 kg.  Each gripper is actuated toward closure with 100N of force per block.

The object to be grasped was modeled as a simple cube with equal dimensions of 100mm. The mass of the object to be grasped was set to 1 kg, and its inertial tensor was derived from a box with given dimensions and mass.  

In our experiments, we varied the number of grasping objects from one to eleven and compared the performance of ODE, Bullet, and DART using the [metric](https://github.com/semajrolyat/reveal-scenarios/wiki/Overview#metric).

==========================
<a name="experiments" href="#"></a>
### Experiments

==========================

<a name="control" href="#"></a>
#### Control (1-Block)

![1-Block Grasp (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-01-block.png "1-Block Grasp (High Friction)")

![1-Block Grasp ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-01-block.png "1-Block Grasp ('Infinite' Friction)")

==========================

<a name="tuned" href="#"></a>
#### Tuned

==========================

<a name="infinitemu" href="#"></a>
#### 'Infinite' μ

==========================

<a name="2block" href="#"></a>
#### 2-Block

==========================

<a name="3block" href="#"></a>
#### 3-Block

==========================

<a name="4block" href="#"></a>
#### 4-Block

==========================

<a name="5block" href="#"></a>
#### 5-Block

==========================

<a name="6block" href="#"></a>
#### 6-Block

==========================

<a name="7block" href="#"></a>
#### 7-Block

==========================

<a name="8block" href="#"></a>
#### 8-Block

==========================

<a name="9block" href="#"></a>
#### 9-Block

==========================

<a name="10block" href="#"></a>
#### 10-Block

==========================

<a name="11block" href="#"></a>
#### 11-Block

==========================