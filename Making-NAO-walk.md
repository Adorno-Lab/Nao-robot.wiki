[Here](http://doc.aldebaran.com/2-1/naoqi/motion/control-walk.html#control-walk) is the Aldebaran documentation on locomotion control of the robot.

> :warning: **IMPORTANT NOTES**
> - Although the documentation says the robot is able to walk on carpets, give preference to smoothier floor surfaces. On carpets, sometimes the robot seems stucked and unable to move despite taking the footsteps to do it.
> - Call [`moveInit()`](http://doc.aldebaran.com/2-1/naoqi/motion/control-walk-api.html#ALMotionProxy::moveInit) before starting walk commands. This method executes an initialization movement to put the robot in a right posture, for example, with both its feet flat on the ground, so it can then walk.
> - Do **not** use [`killMove()`](http://doc.aldebaran.com/2-1/naoqi/motion/tools-motion-task-api.html#ALMotionProxy::killMove) to stop the robot walking unless it is an emergency. It will kill the task brutally and the robot could fall. Instead, use [`stopMove()`](http://doc.aldebaran.com/2-1/naoqi/motion/control-walk-api.html#ALMotionProxy::stopMove), which will end the task only after the robot has its two feet on the ground. The `stopMove()` method is slower than `killMove()`, but safer. A more graceful option, despite slower (~0.8s), is setting the robot target velocity to zero, using the `moveToward()` method. 


This tutorial will cover only the high level methods to control the robot's locomotion, _i.e._, `moveTo()`, `move()`, and `moveToward()`. To control the robot's footsteps, use the methods [`setFootSteps()`](http://doc.aldebaran.com/2-1/naoqi/motion/control-walk-api.html#ALMotionProxy::setFootSteps__std::vector:ss:CR.AL::ALValueCR.std::vector:float:CR.bCR) and [`setFootStepsWithSpeed()`](http://doc.aldebaran.com/2-1/naoqi/motion/control-walk-api.html#ALMotionProxy::setFootStepsWithSpeed__std::vector:ss:CR.AL::ALValueCR.std::vector:float:CR.bCR).


|Method|Properties and parameters|
|-----:|-----|
| `moveTo()` | blocking call<br>distances along x and y axes and angle around z |
| `move()` | non-blocking call<br>velocities along x and y axes and around z |
| `moveToward()` | non-blocking call<br>normalized velocities along x and y axes and around z |

The three methods can be used to configure the robot's gait, for example changing the height of its steps. You can find more about it [here](http://doc.aldebaran.com/2-1/naoqi/motion/control-walk.html#move-config).


### `moveTo()`
The [`moveTo()`](http://doc.aldebaran.com/2-1/naoqi/motion/control-walk-api.html#ALMotionProxy::moveTo__floatCR.floatCR.floatCR) method was briefly covered in the [First steps tutorial](https://github.com/Adorno-Lab/Nao-robot/wiki/First-steps-programming-NAO-(Python-and-Ubuntu)), and it sends the robot to a given pose in the ground plane relative to [FRAME_ROBOT](http://doc.aldebaran.com/2-1/naoqi/motion/control-cartesian.html#frames). 

The parameters are the translation along x-axis and y-axis (in meters) and the rotation around z-axis (in radians). The translations and rotations are with respect to the FRAME_ROBOT at the moment the command is given. The method is a blocking call.

```python
motion_proxy = ALProxy("ALMotion", ROBOT_IP, PORT)
motion_proxy.moveTo(x, y, theta)
```

### `move()`
The [`move()`](http://doc.aldebaran.com/2-1/naoqi/motion/control-walk-api.html#ALMotionProxy::move__floatCR.floatCR.floatCR) method sets the linear and angular velocities along the x and y axes and around the z axis of FRAME_ROBOT. The velocities are in meters per second and radians per second. To move in negative directions, use negative values. The method is a non-blocking call, so a new command overwrites the previous one.

```python
motion_proxy = ALProxy("ALMotion", ROBOT_IP, PORT)
motion_proxy.moveTo(v_x, v_y, w_z)
```