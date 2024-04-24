> :memo: Note: The reader is assumed to be familiar with the Denavit-Hartenberg parameters convention and its usual nomenclature. For more information, please refer to Spong et al. (2006) and Siciliano et al. (2009).
> - Spong, M. W.; Hutchinson, S.; and Vidyasagar, M. 2006. _Robot Modeling and Control_. New York, NY: Wiley.
> - Siciliano, B.; Sciavicco, L.; Villani, L.; and Oriolo, G. 2009. _Robotics_. London: Springer London. 

The image below shows the robot NAO H25 V5 (our robot) in the zero posture (i.e., when all the joints have value zero). The diagram on the right shows the position of the joints, all revolute and named following the Aldebaran documentation, and the five kinematic chains in which we divided the robot: head, left arm, right arm, left leg, and right leg.

<p align="center"> <img src="https://github.com/Adorno-Lab/Nao-robot/assets/50972618/a4fa915e-e95b-46f5-9b2d-5ef84ab27a68" width="100%"> </p>

The joints names given by Aldebaran will be needed to monitor and control the robot. However, we found some of the names, which include the words _roll_, _pitch_, and _yaw_, somewhat confusing, even with the documentation explicitly saying that the convention is XYZ-RPY. So, our suggestion is that you do not get too attached to the name of the joint, and follow the diagrams from the documentation and the frames of the DH models shown here to understand the movement of each one. Check the diagrams in the documentation about the [links](http://doc.aldebaran.com/2-1/family/nao_h25/links_h25.html) and [joints](http://doc.aldebaran.com/2-1/family/nao_h25/joints_h25.html#h25-joints) of the robot.

The torso frame is the reference of all five chains. After we obtain the Denavit-Hartenberg (DH) parameters of each chain, we obtain the transformations from torso to the first joint and from the last joint to the end-effector. A translation is represented by
$$T_\mathrm{axis}(\mathrm{distance}).$$
For example, $T_x(1)$ represents a translation of $1$ meter along the $x$-axis. Similarly, a rotation is represented by 
$$R_\mathrm{axis}(\mathrm{angle}),$$
which means that $R_z(\pi)$ represents a rotation of $\pi$ radians around the $z$-axis. A sequence of movements, for example a rotation followed by a translation, is represented by 
$$R_z(\pi)T_x(1),$$
respecting the order of transformations.

If you are using [DQ Robotics](https://dqrobotics.github.io/) and Python, the robot is implemented [here](https://github.com/Adorno-Lab/Nao-robot/blob/main/robot-model/NaoRobot.py).

### Head chain

This chain is composed of two joints, HeadYaw and HeadPitch, located at the same position in the robot. There are two end-effectors of interest: the two cameras, located on the top and bottom of the head. You can find more information about them [here](http://doc.aldebaran.com/2-1/family/robots/video_robot.html#robot-video). Below is the chain diagram, followed by the table with the DH parameters.

<p align="center"> <img src="https://github.com/Adorno-Lab/Nao-robot/assets/50972618/65b4962a-73bd-47b1-99ce-5502ae65b978" width="100%"> </p>


<div align="center">

|   |   | $\theta$ | $d$ | $a$ | $\alpha$ <tr></tr> | 
|:--|---|:-:|:-:|:-:|:-:|
| HeadYaw    | 1 | $\theta_1$ | $0$ | $0$ | $-\pi/2$ <tr></tr> |
| HeadPitch  | 2 | $\theta_2$ | $0$ | $0$ |   $0$    <tr></tr> |

</div>

Considering the torso as the reference frame, the transformation from torso to the beginning of the chain is a translation of $\mathrm{NeckOffsetZ}$ along the $z$-axis, i.e., 
$$T_z(\mathrm{NeckOffsetZ}).$$

You can use the same chain and DH parameters for both cameras, just choose the correct transformation from the last joint frame to the end-effector. If using the top camera as the end-effector, the transformation from the last joint frame to it is
$$R_x(\pi/2)T_z(\mathrm{TopCameraZ})T_x(\mathrm{TopCameraX})R_y(\mathrm{TopCameraWY}).$$
And if the end-effector of interest is the bottom camera, the transformation is 
$$R_x(\pi/2)T_z(\mathrm{BottomCameraZ})T_x(\mathrm{BottomCameraX})R_y(\mathrm{BottomCameraWY}).$$

### Left arm chain
This chain is composed of five joints, from shoulder to wrist. The diagram of the left arm chain and the table with its DH parameters are shown below.

<p align="center"> <img src="https://github.com/Adorno-Lab/Nao-robot/assets/50972618/802e1452-2b1f-4d25-b6bd-688d7a6506b9" width="100%"> </p>

<div align="center">

|   |   | $\theta$ | $d$ | $a$ | $\alpha$ <tr></tr> | 
|:--|---|:-:|:-:|:-:|:-:|
| LShoulderPitch | 1 | $\theta_1$       | $0$                       | $0$                     | $\pi/2$ <tr></tr>  |
| LShoulderRoll  | 2 | $\theta_2+\pi/2$ | $0$                       | $\mathrm{ElbowOffsetY}$ | $\pi/2$ <tr></tr>  |
| LElbowYaw      | 3 | $\theta_3$       | $\mathrm{UpperArmLength}$ | $0$                     | $-\pi/2$ <tr></tr> |
| LElbowRoll     | 4 | $\theta_4$       | $0$                       | $0$                     | $\pi/2$ <tr></tr>  |
| LWristYaw      | 5 | $\theta_5$       | $\mathrm{LowerArmLength}$ | $0$                     | $0$ <tr></tr>      |

</div>

The transformation from torso to the first joint frame is
$$T_z(\mathrm{ShoulderOffsetZ})T_y(\mathrm{ShoulderOffsetY})R_x(-\pi/2).$$
The end-effector of the left arm chain is the left hand, and the transformation from the last joint frame to it is
$$R_x(-\pi/2)R_z(-\pi/2)T_x(\mathrm{HandOffsetX})T_z(-\mathrm{HandOffsetZ}).$$

### Right arm chain
Similar to the left arm, this chain has also five joints, and is symmetric to the left arm, resulting in a similar set of DH parameters.

<p align="center"> <img src="https://github.com/Adorno-Lab/Nao-robot/assets/50972618/ac724609-ecf2-4e29-a66d-263f4b52bb60" width="100%"> </p>

<div align="center">

|   |   | $\theta$ | $d$ | $a$ | $\alpha$ <tr></tr> | 
|:--|---|:-:|:-:|:-:|:-:|
| RShoulderPitch | 1 | $\theta_1$       | $0$                       | $0$                      | $\pi/2$ <tr></tr>  |
| RShoulderRoll  | 2 | $\theta_2+\pi/2$ | $0$                       | $-\mathrm{ElbowOffsetY}$ | $\pi/2$ <tr></tr>  |
| RElbowYaw      | 3 | $\theta_3$       | $\mathrm{UpperArmLength}$ | $0$                      | $-\pi/2$ <tr></tr> |
| RElbowRoll     | 4 | $\theta_4$       | $0$                       | $0$                      | $\pi/2$ <tr></tr>  |
| RWristYaw      | 5 | $\theta_5$       | $\mathrm{LowerArmLength}$ | $0$                      | $0$ <tr></tr>      |

</div>

The transformation from torso to the start of the chain is
$$T_z(\mathrm{ShoulderOffsetZ})T_y(-\mathrm{ShoulderOffsetY})R_x(-\pi/2).$$
The transformation from the last joint frame to the right hand is
$$R_x(-\pi/2)R_z(-\pi/2)T_x(\mathrm{HandOffsetX})T_z(-\mathrm{HandOffsetZ}).$$

### Left leg chain
The legs have the longest chains, with six joints each. However, as said in the robot [documentation](http://doc.aldebaran.com/2-1/family/nao_h25/joints_h25.html#pelvis-joints), _"LHipYawPitch and RHipYawPitch are physically just one motor so they cannot be controlled independently. In case of conflicting orders, LHipYawPitch always takes the priority"_. So remember that when controlling these chains. The diagram and the DH parameters of the left leg are below.

<p align="center"> <img src="https://github.com/Adorno-Lab/Nao-robot/assets/50972618/b1a9af2e-4573-4c5e-a3f9-151ae1578efa" width="100%"> </p>

<div align="center">

|   |   | $\theta$ | $d$ | $a$ | $\alpha$ <tr></tr> | 
|:--|---|:-:|:-:|:-:|:-:|
| LHipYawPitch | 1 | $\theta_1+\pi/2$  | $0$ | $0$                     | $\pi/2$ <tr></tr>  |
| LHipRoll     | 2 | $\theta_2+3\pi/4$ | $0$ | $0$                     | $\pi/2$ <tr></tr>  |
| LHipPitch    | 3 | $\theta_3$        | $0$ | $-\mathrm{ThighLength}$ | $0$ <tr></tr>      |
| LKneePitch   | 4 | $\theta_4$        | $0$ | $-\mathrm{TibiaLength}$ | $0$ <tr></tr>      |
| LAnklePitch  | 5 | $\theta_5$        | $0$ | $0$                     | $-\pi/2$ <tr></tr> |
| LAnkleRoll   | 6 | $\theta_6$        | $0$ | $0$                     | $0$ <tr></tr>      |

</div>

The transformation from torso to the pelvis joint frame, the first of the chain, is
$$T_y(\mathrm{HipOffsetY})T_z(-\mathrm{HipOffsetZ})R_x(-\pi/4).$$
From the last joint frame to the end-effector, the left foot, the transformation is
$$R_y(\pi/2)R_z(\pi)T_z(-\mathrm{FootHeight}).$$

### Right leg chain
As expected, the right leg is also symmetric to the left leg, with the following DH parameters.

<p align="center"> <img src="https://github.com/Adorno-Lab/Nao-robot/assets/50972618/054457e2-0efc-4fba-a750-120c29711d3f" width="100%"> </p>

<div align="center">

|   |   | $\theta$ | $d$ | $a$ | $\alpha$ <tr></tr> | 
|:--|---|:-:|:-:|:-:|:-:|
| RHipYawPitch | 1 | $\theta_1+\pi/2$ | $0$ | $0$                     | $\pi/2$ <tr></tr>  |
| RHipRoll     | 2 | $\theta_2+\pi/4$ | $0$ | $0$                     | $\pi/2$ <tr></tr>  |
| RHipPitch    | 3 | $\theta_3$       | $0$ | $-\mathrm{ThighLength}$ | $0$ <tr></tr>      |
| RKneePitch   | 4 | $\theta_4$       | $0$ | $-\mathrm{TibiaLength}$ | $0$ <tr></tr>      |
| RAnklePitch  | 5 | $\theta_5$       | $0$ | $0$                     | $-\pi/2$ <tr></tr> |
| RAnkleRoll   | 6 | $\theta_6$       | $0$ | $0$                     | $0$ <tr></tr>      |

</div>

The transformation from torso to the first joint frame is
$$T_y(-\mathrm{HipOffsetY})T_z(-\mathrm{HipOffsetZ})R_x(\pi/4).$$
And, finally, the transformation from the last joint frame to the right foot is
$$R_y(\pi/2)R_z(\pi)T_z(-\mathrm{FootHeight}).$$