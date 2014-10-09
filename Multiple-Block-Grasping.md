![Multiple Block Gripper](https://github.com/semajrolyat/reveal-scenarios/wiki/images/multiblock.png "Multiple Block Gripper")

For the multiple block grasp scenario, we modeled a simple manipulator consisting of a fixed base and a pair of parallel grippers.  The grippers are modeled as boxes with dimensions of 200mm x 100mm x 200mm and a mass of 1 kg.  Each gripper is actuated toward closure with 100N of force per block.

The object to be grasped was modeled as a simple cube with equal dimensions of 100mm. The mass of the object to be grasped was set to 1 kg, and its inertial tensor was derived from a box with given dimensions and mass.  

In our experiments, we varied the number of grasping objects from one to eleven and compared the performance of ODE, Bullet, and DART using the [metric](https://github.com/semajrolyat/reveal-scenarios/wiki/Metric).