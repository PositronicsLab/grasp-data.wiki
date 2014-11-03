## Table of Contents  

[Scenario](#scenario)  
[Experiments](#experiments)  
-[Control (1-Block)](#control)  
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
## Scenario

![Multiple Block Gripper](https://github.com/semajrolyat/reveal-scenarios/wiki/images/multiblock.png "Multiple Block Gripper")

For the multiple block grasp scenario, we modeled a simple manipulator consisting of a fixed base and a pair of parallel grippers.  The grippers are modeled as boxes with dimensions of 200mm x 100mm x 200mm and a mass of 1 kg.  Each gripper is actuated toward closure with 100N of force per block.

The object to be grasped was modeled as a simple cube with equal dimensions of 100mm. The mass of the object to be grasped was set to 1 kg, and its inertial tensor was derived from a box with given dimensions and mass.  

In our experiments, we varied the number of grasping objects from one to eleven and compared the performance of ODE, Bullet, and DART using the [metric](https://github.com/semajrolyat/reveal-scenarios/wiki/Overview#metric).

==========================
<a name="experiments" href="#"></a>
## Experimental Results

**Note**: Videos of the results are available on the [Videos](https://github.com/semajrolyat/reveal-scenarios/wiki/Videos) page.

<a name="control" href="#"></a>
### Control (1-Block)
##### High Friction
![1-Block Grasp (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-01-block.png "1-Block Grasp (High Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 100 | 100.404 |
| ODE (tuned) | 100 | 114.886 |
| DART (default) | 100 | 100.613 |
| Bullet (default) | 1.015 | 1.01901 |

##### 'Infinite' Friction
![1-Block Grasp ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-01-block.png "1-Block Grasp ('Infinite' Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 100 | 100.424 |
| ODE (tuned) | 100 | 115.704 |
| DART (default) | 100 | 100.423 |
| Bullet (default) | 0.973 | 0.989739 |

==========================

<a name="2block" href="#"></a>
### 2-Block
##### High Friction
![2-Block Grasp (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-02-block.png "2-Block Grasp (High Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 100 | 100.51 |
| ODE (tuned) | 100 | 151.965 |
| DART (default) | 100 | 100.75 |
| Bullet (default) | 3.249 | 3.26113 |

##### 'Infinite' Friction
![2-Block Grasp ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-02-block.png "2-Block Grasp ('Infinite' Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 100 | 100.447 |
| ODE (tuned) | 100 | 152.805 |
| DART (default) | 100 | 100.473 |
| Bullet (default) | 38.476 | 38.6392 |

==========================

<a name="3block" href="#"></a>
### 3-Block
##### High Friction
![3-Block Grasp (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-03-block.png "3-Block Grasp (High Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 2.501 | 2.51091 |
| ODE (tuned) | 100 | 196.734 |
| DART (default) | 100 | 101.11 |
| Bullet (default) | 2.273 | 2.27915 |

##### 'Infinite' Friction
![3-Block Grasp ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-03-block.png "3-Block Grasp ('Infinite' Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 2.055 | 2.06012 |
| ODE (tuned) | 100 | 200.52 |
| DART (default) | 100 | 100.946 |
| Bullet (default) | 2.464 | 2.47432 |

==========================

<a name="4block" href="#"></a>
### 4-Block
##### High Friction
![4-Block Grasp (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-04-block.png "4-Block Grasp (High Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 1.358 | 1.36158 |
| ODE (tuned) | 100 | 305.8 |
| DART (default) | 100 | 115.863 |
| Bullet (default) | 3.169 | 3.18532 |

##### 'Infinite' Friction
![4-Block Grasp ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-04-block.png "4-Block Grasp ('Infinite' Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 1.005 | 1.00754 |
| ODE (tuned) | 100 | 235.629 |
| DART (default) | 100 | 129.469 |
| Bullet (default) | 2.724 | 2.73829 |

==========================

<a name="5block" href="#"></a>
### 5-Block
##### High Friction
![5-Block Grasp (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-05-block.png "5-Block Grasp (High Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.919 | 0.923275 |
| ODE (tuned) | 100 | 329.378 |
| DART (default) | 100 | 156.848 |
| Bullet (default) | 4.549 | 4.47068 |

##### 'Infinite' Friction
![5-Block Grasp ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-05-block.png "5-Block Grasp ('Infinite' Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.908 | 0.910284 |
| ODE (tuned) | 100 | 359.607 |
| DART (default) | 100 | 163.195 |
| Bullet (default) | 5.634 | 5.65103 |

==========================

<a name="6block" href="#"></a>
### 6-Block
##### High Friction
![6-Block Grasp (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-06-block.png "6-Block Grasp (High Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.916 | 0.92073 |
| ODE (tuned) | 100 | 337.85 |
| DART (default) | 100 | 226.561 |
| Bullet (default) | 4.422 | 4.45291 |

##### 'Infinite' Friction
![6-Block Grasp ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-06-block.png "6-Block Grasp ('Infinite' Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.799 | 0.803641 |
| ODE (tuned) | 100 | 356.729 |
| DART (default) | 100 | 230.552 |
| Bullet (default) | 5.735 | 5.75944 |

==========================

<a name="7block" href="#"></a>
### 7-Block
##### High Friction
![7-Block Grasp (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-07-block.png "7-Block Grasp (High Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.734 | 0.741244 |
| ODE (tuned) | 100 | 397.721 |
| DART (default) | 100 | 285.053 |
| Bullet (default) | 5.872 | 5.90848 |

##### 'Infinite' Friction
![7-Block Grasp ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-07-block.png "7-Block Grasp ('Infinite' Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.626 | 0.626578 |
| ODE (tuned) | 100 | 401.329 |
| DART (default) | 100 | 274.039 |
| Bullet (default) | 6.073 | 6.09188 |

==========================

<a name="8block" href="#"></a>
### 8-Block
##### High Friction
![8-Block Grasp (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-08-block.png "8-Block Grasp (High Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.647 | 0.651666 |
| ODE (tuned) | 100 | 445.104 |
| DART (default) | 100 | 356.06 |
| Bullet (default) | 6.396 | 6.44961 |

##### 'Infinite' Friction
![8-Block Grasp ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-08-block.png "8-Block Grasp ('Infinite' Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.834 | 0.836745 |
| ODE (tuned) | 100 | 445.985 |
| DART (default) | 100 | 350.75 |
| Bullet (default) | 6.596 | 6.61606 |

==========================

<a name="9block" href="#"></a>
### 9-Block
##### High Friction
![9-Block Grasp (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-09-block.png "9Block Grasp (High Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.675 | 0.678956 |
| ODE (tuned) | 100 | 481.781 |
| DART (default) | 75.983 | 329.325 |
| Bullet (default) | 6.684 | 6.73102 |

##### 'Infinite' Friction
![9-Block Grasp ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-09-block.png "9-Block Grasp ('Infinite' Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.733 | 0.735447 |
| ODE (tuned) | 100 | 467.009 |
| DART (default) | 40.542 | 191.55 |
| Bullet (default) | 7.549 | 7.57925 |

==========================

<a name="10block" href="#"></a>
### 10-Block
##### High Friction
![10-Block Grasp (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-10-block.png "10-Block Grasp (High Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.615 | 0.616905 |
| ODE (tuned) | 100 | 579.845 |
| DART (default) | 31.548 | 177.749 |
| Bullet (default) | 7.226 | 7.28226 |

##### 'Infinite' Friction
![10-Block Grasp ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-10-block.png "10-Block Grasp ('Infinite' Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.695 | 0.696719 |
| ODE (tuned) | 100 | 551.915 |
| DART (default) | 38.674 | 206.146 |
| Bullet (default) | 7.584 | 7.60878 |

==========================

<a name="11block" href="#"></a>
### 11-Block
##### High Friction
![11-Block Grasp (High Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/highfriction-11-block.png "11-Block Grasp (High Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.638 | 0.64347 |
| ODE (tuned) | 100 | 619.25 |
| DART (default) | 30.096 | 198.967 |
| Bullet (default) | 7.031 | 7.09887 |

##### 'Infinite' Friction
![11-Block Grasp ('Infinite' Friction)](https://github.com/semajrolyat/reveal-scenarios/wiki/images/veryhighfriction-11-block.png "11-Block Grasp ('Infinite' Friction)")

| Dynamics | Total Sim Time (s) | Total Real Time (s) |
|------------|------------|-------------|
| ODE (default) | 0.492 | 0.495125 |
| ODE (tuned) | 100 | 628.098 |
| DART (default) | 59.807 | 398.344 |
| Bullet (default) | 8.896 | 8.93778 |

==========================

[Metric](https://github.com/semajrolyat/reveal-scenarios/wiki/Overview#metric)  
[Industrial Arm Grasping](https://github.com/semajrolyat/reveal-scenarios/wiki/Industrial-Arm-Grasping)  
[Anaylsis](https://github.com/semajrolyat/reveal-scenarios/wiki/Analysis)  
[Videos](https://github.com/semajrolyat/reveal-scenarios/wiki/Videos)  