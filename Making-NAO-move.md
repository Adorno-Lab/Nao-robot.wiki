> :bulb: If this is your first time controlling NAO, follow this tutorial in the order it is presented, instead of jumping directly to the section you think it is the right one for you. It will be easier to follow and to understand the methods and the example scripts.

There are a few options to control NAO's movements. First, you can send the robot to one of the [predefined postures](http://doc.aldebaran.com/2-1/family/robots/postures_robot.html) using the [ALRobotPosture](http://doc.aldebaran.com/2-1/naoqi/motion/alrobotposture.html#alrobotposture) module:

```python
posture_proxy = ALProxy("ALRobotPosture", ROBOT_IP, PORT)
posture_proxy.goToPosture("Stand", 0.5)
```

With **cartesian control**, you can control the robot's effectors. An [_effector_](http://doc.aldebaran.com/2-1/glossary.html#term-effector) in the Aldebaran Documentation is a predefined 3D point in the robot and it's generally the end of a [_chain_](http://doc.aldebaran.com/2-1/glossary.html#term-chain). You can find more information about effectors and chains [here](http://doc.aldebaran.com/2-1/family/robots/bodyparts.html#effector-chain). The effectors available in NAO H25 are for controlling
* head ("Head"),
* left and right arms ("LArm", "RArm"),
* left and right legs ("LLeg", "RLeg"), and
* torso ("Torso").

With **joint control**, you control directly the poses of the robot's joints or a chain of joints. To get the list of available joints in the robot, you can use the [getBodyNames()](http://doc.aldebaran.com/2-1/naoqi/motion/tools-general-api.html#ALMotionProxy::getBodyNames__ssCR) method. For NAO H25 they are listed in the following table

<div align="center">

| Chains |       Joints      |
|:------|:-----------------|
|  Head  | HeadYaw<br>HeadPitch |
|  LArm / RArm | (L/R)ShoulderPitch<br>(L/R)ShoulderRoll<br>(L/R)ElbowYaw<br>(L/R)ElbowRoll<br>(L/R)WristYaw |
|  LLeg / RLeg | (L/R)HipYawPitch<br>(L/R)HipRoll<br>(L/R)HipPitch<br>(L/R)KneePitch<br>(L/R)AnklePitch<br>(L/R)AnkleRoll |

</div>

The convention used for Roll Pitch Yaw is the XYZ, as shown below

<p align="center"> <img width="214" alt="Screenshot 2023-06-08 at 11 15 27" src="https://github.com/Adorno-Lab/Nao-robot/assets/50972618/b08b2b04-c5f0-4e6b-8d5a-3c933da6e679"> </p>

You can find more information about the robot joints, including their range of movement, [here](http://doc.aldebaran.com/2-1/family/nao_h25/joints_h25.html). 

For complete examples, check the scripts listed below:
* [examples/wbb_cartesian_control.py](https://github.com/Adorno-Lab/Nao-robot/blob/main/examples/wbb_cartesian_control.py) for cartesian control with Whole Body Balancer
* [examples/cartesian_control.py](https://github.com/Adorno-Lab/Nao-robot/blob/main/examples/cartesian_control.py) for cartesian control
* [examples/joint_control.py](https://github.com/Adorno-Lab/Nao-robot/blob/main/examples/joint_control.py) for joint control

## Cartesian control with Whole Body Balancer

[Whole Body Balancer](http://doc.aldebaran.com/2-1/naoqi/motion/control-wholebody.html) is a tool to generate safe and natural motion, taking into account all joints of the robot and not only the ones that are being directly controlled. During the movement, [the following conditions are followed](http://doc.aldebaran.com/2-1/naoqi/motion/control-wholebody.html#case-3-safe-cartesian-control):
* Keep the two feet fixed and on the ground,
* Keep balance,
* Redundancy (reach the target by keeping the pose as similar as possible to the init pose).

You can use the method [wbEnableEffectorControl()](http://doc.aldebaran.com/2-1/naoqi/motion/control-wholebody-api.html#ALMotionProxy::wbEnableEffectorControl__ssCR.bCR) to control head orientation and arms positions. Other points can not be controlled using this method. If the desired position/orientation is unfeasible, the target is updated to the nearest possible.

### Left and right arms

First, activate arm tracking using its name ("LArm" or "RArm"). The method `wbEnableEffectorControl()` implicitly activates the Whole Body Balancer.

```python
motion_proxy = ALProxy("ALMotion", ROBOT_IP, PORT)
motion_proxy.wbEnableEffectorControl("LArm", True)
```

The points related to "LArm" and "RArm" are inside the respective hand. To set the target position of the arm, the parameters are the x, y, and z-axis absolute coordinates in meters relative to the [FRAME_ROBOT](http://doc.aldebaran.com/2-1/naoqi/motion/control-cartesian.html#frames). 

The method `wbSetEffectorControl()` is non blocking, so you might want to use `time.sleep()` to allow the arm to arrive at the target position. The recommended minimum period between two successive commands is 0.2 seconds.


```python
target = [x, y, z]
motion_proxy.wbSetEffectorControl("LArm", target)
time.sleep(1)
```

Finally, deactivate arm tracking:

```python
motion_proxy.wbEnableEffectorControl("LArm", False)
```

According to the [example script](http://doc.aldebaran.com/2-1/dev/python/examples/motion/whole_body.html#arms) from the Aldebaran documentation, the feasible arms positions are:

* x-axis: [0.0, 0.12] meters
* y-axis LArm: [-0.05, 0.10] meters
* y-axis RArm: [-0.10, 0.05] meters
* z-axis: [-0.10, 0.10] meters

### Head

The steps are as the ones used to control an arm, but for the head we control its orientation. The effector is called "Head" and the point associated to it is at the neck joint. The target is the rotation around x, y, and z-axis in radians relative to FRAME_ROBOT.

```python
motion_proxy = ALProxy("ALMotion", ROBOT_IP, PORT)
motion_proxy.wbEnableEffectorControl("Head", True)

target = [wx, wy, wz]
motion_proxy.wbSetEffectorControl("Head", target)
time.sleep(1)

motion_proxy.wbEnableEffectorControl("Head", False)
```

According to the [example script](http://doc.aldebaran.com/2-1/dev/python/examples/motion/whole_body.html#head) from the Aldebaran documentation, the feasible head orientations are:

* x-axis: [-20.0, +20.0] degrees
* y-axis: [-75.0, +70.0] degrees
* z-axis: [-30.0, +30.0] degrees

## Cartesian control
> :warning: **WARNING** If the desired motion is unfeasible, the robot can lose balance and fall, so be careful when trying cartesian control on the real robot.

There are four different methods available for [cartesian control](http://doc.aldebaran.com/2-1/naoqi/motion/control-cartesian.html#control-cartesian) of the robot. They differ in being blocking calls or not and having pose vectors or homogeneous transformation matrices (HTM) and relative times or maximum speed fraction as parameters. The following table summarizes the options:

<div align="center">

|Method|Properties and parameters|
|--------------------------------:|---------------------------------------------------------------------|
|  `positionInterpolations()` | blocking<br>pose vector<br>vector of relative times for the path points |
| `transformInterpolations()` | blocking<br>HTM<br>vector of relative times for the path points         |
|            `setPositions()` | non-blocking<br>pose vector<br>fraction of maximum speed                |
|           `setTransforms()` | non-blocking<br>HTM<br>fraction of maximum speed                        |

</div>

The blocking methods provide smoother movements and you can control more than one effector with a single call of the method, which is not possible with `setPositions()` and `setTranforms()`. The blocking methods accept the attribute `post`, which makes them be executed in the background so you will be able to call another method simultaneously (check an example of using the `post` attribute [here](https://github.com/Adorno-Lab/Nao-robot/wiki/First-steps-programming-NAO-(Python-and-Ubuntu)#making-nao-walk-and-speak-at-the-same-time)). Aldebaran examples of cartesian control can be found [here](http://doc.aldebaran.com/2-1/naoqi/motion/control-cartesian.html#use-cases).

### `positionInterpolations()`

The parameters of the [positionInterpolations()](http://doc.aldebaran.com/2-1/naoqi/motion/control-cartesian-api.html#ALMotionProxy::positionInterpolations__AL::ALValueCR.AL::ALValueCR.AL::ALValueCR.AL::ALValueCR.AL::ALValueCR) method are:
* vector with effector names to be controlled ("Head", "LArm", "Torso", etc.)
* vector of frames (FRAME_TORSO = 0, FRAME_WORLD = 1, FRAME_ROBOT = 2)
* vector with absolute poses (x, y, z, wx, wy, wz) in meters and radians
* vector of axis masks to determine what you want to control
* vector with relative times in seconds corresponding to each point in the chosen path

The [axis mask](http://doc.aldebaran.com/2-1/naoqi/motion/control-cartesian.html#axis-masks) is an integer parameter stating what you want to control. When controlling the robot's arms, for example, there are not enough degrees of freedom to enable position and orientation control, so you will need to choose what will be controlled. The axis mask is calculated as the sum of numbers associated to each one of the translation and rotation axes:
```
translation x: 1
translation y: 2
translation z: 4
rotation x: 8
rotation y: 16
rotation z: 32
```
For example, if you want to control only position (x, y, z), the parameter should be `1+2+4=7`; for orientation only, `8+16+32=56`; for position and orientation, `1+2+4+8+16+32=63`. For torso and legs (Torso, LLeg, and RLeg), if a translation or rotation axis is not included in the mask, then there is no movement along or around this axis. However, for head and arms (Head, LArm, and RArm), movement along/around axes not included in the mask can still happen in order to perform the task.

To control the position of the left arm, you could use something like this:
```python
target1 = [x1, y1, z1, wx1, wy1, wz1]
target2 = [x2, y2, z2, wx2, wy2, wz2]

FRAME_ROBOT = 2

motion_proxy = ALProxy("ALMotion", ROBOT_IP, PORT)
motion_proxy.positionInterpolations("LArm", FRAME_ROBOT, [target1, target2], 7, [time1, time2])
```

You can also control multiple points using a single call of the method. For example, to control left arm and head, you could use:

```python

target_arm1 = [x1, y1, z1, wx1, wy1, wz1]
target_arm2 = [x2, y2, z2, wx2, wy2, wz2]
target_arm = [target_arm1, target_arm2]

target_head1 = [x3, y3, z3, wx3, wy3, wz3]
target_head2 = [x4, y4, z4, wx4, wy4, wz4]
target_head = [target_head1, target_head2]

motion_proxy.positionInterpolations(["LArm", "Head"], FRAME_ROBOT, [target_arm, target_head], [7, 56], [[3, 6], [3, 6]])
```

### `transformInterpolations()`

The only difference between the `positionInterpolations()` and the [transformInterpolations()](http://doc.aldebaran.com/2-1/naoqi/motion/control-cartesian-api.html#ALMotionProxy::transformInterpolations__AL::ALValueCR.AL::ALValueCR.AL::ALValueCR.AL::ALValueCR.AL::ALValueCR) methods is that the last one receives a HTM instead of a pose vector as parameter. To control the orientation of the head, for example, the method usage should be something like this:

```python
target = [r11, r12, r13, x,
          r21, r22, r23, y,
          r31, r32, r33, z,
          0,   0,   0,   1]

motion_proxy.positionInterpolations("Head", FRAME_ROBOT, target, 56, time)
```
With `transformInterpolations()` you can also send a list of target HTMs and control multiple effectors with a single method call.

### `setPositions()`

The parameters of the [setPositions()](http://doc.aldebaran.com/2-1/naoqi/motion/control-cartesian-api.html#ALMotionProxy::setPositions__AL::ALValueCR.AL::ALValueCR.AL::ALValueCR.floatCR.AL::ALValueCR) method are:
* vector with effector names to be controlled ("Head", "LArm", "Torso", etc.)
* vector of frames (FRAME_TORSO = 0, FRAME_WORLD = 1, FRAME_ROBOT = 2)
* vector with absolute poses (x, y, z, wx, wy, wz) in meters and radians
* the fraction of the maximum speed that should be used
* vector of axis masks to determine what you want to control

Since it is a non-blocking call, you might want to use `time.sleep()` to allow some time for the execution of the movement. The method call should be similar to this:

```python
target = [x, y, z, wx, wy, wz]

motion_proxy.setPositions("LArm", FRAME_ROBOT, target, 0.5, 7)
time.sleep(1)
```
You can pass one target pose vector or a list of them to the method, but since it is a non-blocking one, you can not control multiple effectors with a single method call, which means you would need to call `setPositions()` again if you want to control not only the left arm, but the head too, for example.

### `setTransforms()`

Finally, [setTransforms()](http://doc.aldebaran.com/2-1/naoqi/motion/control-cartesian-api.html#ALMotionProxy::setTransforms__ssCR.iCR.std::vector:float:CR.floatCR.iCR) is a non-blocking method and receives as parameters a single effector to control, one or a list of target HTMs and a fraction of the maximum speed to be used.

```python
target = [r11, r12, r13, x,
          r21, r22, r23, y,
          r31, r32, r33, z,
          0,   0,   0,   1]

motion_proxy.setTransforms("Head", FRAME_ROBOT, target, 0.5, 7)
time.sleep(1)
```

## Joint control
There are also four methods to control the robot joints (or chains/groups of joints). As in the cartesian control, they differ in being blocking or non-blocking and the parameters they receive. The four methods are listed in the table below

<div align="center">

|Method|Properties and parameters|
|--------------------------------:|------------------------------------------------------------------------------------------------------|
|          `angleInterpolation()` | blocking<br>vector of relative times for the path points as parameter<br>absolute or relative angles |
| `angleInterpolationWithSpeed()` | blocking<br>fraction of maximum speed as parameter<br>absolute angles                                |
|                   `setAngles()` | non-blocking<br>fraction of maximum speed as parameter<br>absolute angles                            |
|                `changeAngles()` | non-blocking<br>fraction of maximum speed as parameter<br>relative angles                            |

</div>

### `angleInterpolation()`
To control a single joint, the HeadYaw for example, you can define a vector with target absolute angles or a target relative angle and call the [angleInterpolation()](http://doc.aldebaran.com/2-1/naoqi/motion/control-joint-api.html#ALMotionProxy::angleInterpolation__AL::ALValueCR.AL::ALValueCR.AL::ALValueCR.bCR) method specifying the relative time in seconds of each target. The last parameter specifies if the angles are absolute (True) or not (False):

```python
target = [theta1, theta2]
motion_proxy.angleInterpolation("HeadYaw", target, [1, 2], True)
```

When using relative angles, use only one target per method call (instead of a vector of targets) to achieve the correct movement:
```python
targets = [theta1, theta2]

for target in targets:
    motion_proxy.angleInterpolation("HeadYaw", target, 1, False)
```

You can control a chain or a group of joints together in a single method call. The joints names parameter can be the chain name or the list of joints names. For example, to control all six joints of the left arm, you could use:

```python
target_j1 = [theta_j11, theta_j12]
target_j2 = [theta_j21, theta_j22]
target_j3 = [theta_j31, theta_j32]
target_j4 = [theta_j41, theta_j42]
target_j5 = [theta_j51, theta_j52]
target_j6 = [theta_j61, theta_j62]
target = [target_j1, target_j2, target_j3, target_j4, target_j5, target_j6]

relative_times = [[1, 2], [1, 2], [1, 2], [1, 2], [1, 2], [1, 2]]

motion_proxy.angleInterpolation("LArm", target, relative_times, True)
```

### `angleInterpolationWithSpeed()`

The [angleInterpolationWithSpeed()](http://doc.aldebaran.com/2-1/naoqi/motion/control-joint-api.html#ALMotionProxy::angleInterpolationWithSpeed__AL::ALValueCR.AL::ALValueCR.floatCR) method receives the fraction of the maximum speed to be used instead of the relative times of each joint's target angle. You can control multiple joints with one single method call, but the method accepts only one target angle for each joint per call. However, since it is a blocking method, two commands are executed consecutively, with the second starting only when the first one is finished. The method's usage should be something like this:

```python
targets = [theta1, theta2]

for target in targets:
    motion_proxy.angleInterpolationWithSpeed("HeadYaw", target, 0.1)
```

### `setAngles()`
As a non-blocking method, [setAngles()](http://doc.aldebaran.com/2-1/naoqi/motion/control-joint-api.html#ALMotionProxy::setAngles__AL::ALValueCR.AL::ALValueCR.floatCR) receives only one target angle per joint in each call, so you might need to use `time.sleep()` to wait for the movement to finish. It should be similar to this:

```python
target = theta1

motion_proxy.setAngles("HeadYaw", target, 0.1)
time.sleep(1)
```

### `changeAngles()`
The [changeAngles()](http://doc.aldebaran.com/2-1/naoqi/motion/control-joint-api.html#ALMotionProxy::changeAngles__AL::ALValueCR.AL::ALValueCR.floatCR) method also accepts only one target per joint in each call, and the angles change relative to the current orientation of each joint. For the left arm chain, you could use something like this:

```python
target = [target_j1, target_j2, target_j3, target_j4, target_j5, target_j6]

motion_proxy.changeAngles("LArm", target, 0.1)
time.sleep(1)
```
