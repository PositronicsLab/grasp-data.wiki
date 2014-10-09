We present two scenarios to evaluate the performance of dynamics engines, an industrial arm grasping scenario and a multiple block grasping scenario.  Within each scenario, we formulated a number of experiments to compare the strengths and weaknesses of each dynamics engine and to determine where those engines break down.

==========================

### Table of Contents  

[Industrial Arm Grasping](#industrialarm)  
[Multiple Block Grasping](#multipleblock)  

==========================
<a name="industrialarm" href="#"></a>
### Industrial Arm Grasping

[![Industrial Arm](https://github.com/semajrolyat/reveal-scenarios/wiki/images/industrial_arm.png "UR10 Arm with Schunk MPG-80 hand")](https://github.com/semajrolyat/reveal-scenarios/wiki/Industrial-Arm-Grasping)

For the [Industrial Arm Grasping](https://github.com/semajrolyat/reveal-scenarios/wiki/Industrial-Arm-Grasping) scenario, we combined a model of the UR10 robotic arm with a model of the Schunk MPG-80 hand to produce a 6-DOF arm with parallel gripper and we modeled a cube for the grasped object.  We placed the object in the gripper such that the gripper was in contact with the object from the beginning of simulation and only simulated holding the object rather than the entire grasping process.  From the beginning of simulation, a force sufficient to maintain a hold on a dense object is applied to the gripper such that the object should be held fast in the gripper throughout the simulation.  During the simulation, the torques are applied to each joint based on sinusoidal functions such that the arm is driven through a wide variety of configurations so the force at the object is varied in both magnitude and direction.  When the metric was exceeded or if the simulation ran to completion (100s), the simulation was terminated.  Please refer to the [Industrial Arm Grasping](https://github.com/semajrolyat/reveal-scenarios/wiki/Industrial-Arm-Grasping) page for more information on the models, experiments and results for this scenario.

==========================
<a name="multipleblock" href="#"></a>
### Multiple Block Grasping

[![Multiple Block Grasping](https://github.com/semajrolyat/reveal-scenarios/wiki/images/multiblock.png "Multiple Block Grasping")](https://github.com/semajrolyat/reveal-scenarios/wiki/Multiple-Block-Grasping)

For the [Multiple Block Grasping](https://github.com/semajrolyat/reveal-scenarios/wiki/Multiple-Block-Grasping) scenario, we developed a fixed base parallel gripper composed of two primitive blocks.  Between the gripper blocks, we placed a set number of cubes ranging from one to eleven in such a way that the grasp objects were in contact with one another and the gripper blocks at the beginning of simulation.  Over the course of the simulation, the gripper blocks are actuated toward closure with a force relative to the number objects within the grasp.  When the metric was exceeded or if the simulation ran to completion (100s), the simulation was terminated.  Please refer to the [Multiple Block Grasping](https://github.com/semajrolyat/reveal-scenarios/wiki/Multiple-Block-Grasping) page for information on the models, experiments and results for this scenario.