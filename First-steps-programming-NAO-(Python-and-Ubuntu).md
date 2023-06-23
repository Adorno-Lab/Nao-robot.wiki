_Note: This tutorial was tested on a Ubuntu 20.04.6 LTS (64 bits) machine with the NAOqi 2.8.6 Python SDK._

---

First, [download](https://www.aldebaran.com/en/support/nao-6/downloads-softwares) the Python SDK and extract the tar.gz.

Set the environment variables PYTHONPATH and DYLD_LIBRARY_PATH to your /path/to/python-sdk. On Ubuntu, you can do it with the following commands on terminal:

```bash
$ export PYTHONPATH=${PYTHONPATH}:/path/to/python-sdk/lib/python2.7/site-packages
$ export DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}:/path/to/python-sdk/lib
```
To set them globally (so you do not have to set them in every new section), you can add the commands to your ~/.bashrc file.

You should now be able to import the library in your Python script using `import naoqi`.

The tutorials from Aldebaran documentation used as references can be found [here](http://doc.aldebaran.com/2-1/dev/python/tutorials.html#python-tutorials) and [here](http://doc.aldebaran.com/2-1/getting_started/helloworld_python.html). Check key concepts of the NAOqi framework [here](http://doc.aldebaran.com/2-1/dev/naoqi/index.html#naoqi-overview) and a complete example script [here](https://github.com/Adorno-Lab/Nao-robot/blob/main//examples/first-steps.py).

## Making NAO speak:

The ALProxy object lets you create a [proxy](http://doc.aldebaran.com/2-1/dev/naoqi/index.html#proxy) to a module, which means you will have access to all the methods of it. A list with all the modules, divided by category, can be found [here](http://doc.aldebaran.com/2-1/naoqi/index.html). To create the ALProxy object, you will need the name of the module, the IP address of your robot, and the port on which NAOqi listens (9559 by default): `ALProxy(name, ip, port)`.


The NAOqi module dedicated to robot speech is the [ALTextToSpeech](http://doc.aldebaran.com/2-1/naoqi/audio/altexttospeech.html#altexttospeech) and the `say()` method makes the robot pronounce the string given as parameter. So, to make NAO speak:
```python
tts = ALProxy("ALTextToSpeech", <robot ip>, 9559)
tts.say("Hello, world!")
```

## Making NAO move:
The module dedicated to robot motion is the [ALMotion](http://doc.aldebaran.com/2-1/naoqi/motion/almotion.html). First, the robot will not move unless you set the stiffness of the joints to something that is not 0:

```python
motion = ALProxy("ALMotion", <robot ip>, 9559)
motion.setStiffnesses("Body", 1.0)
```

Then, put the robot in a correct position, using
```python
motion.moveInit()
```
Finally, use the method `moveTo(x, y, theta)` to make the robot walk. This will make the robot move to the given pose in the ground plane, relative to the robot frame. The parameters are the distance along the X axis (meters), the distance along the Y axis (meters), and the rotation around the Z axis (radians), respectively.

<p align="center"> <img width="314" alt="Screenshot 2023-06-08 at 11 15 27" src="https://github.com/Adorno-Lab/Nao-robot/assets/50972618/4c8fe52d-9167-41c2-95c3-be0f5d7dc852"> </p>

This method is a [blocking call](http://doc.aldebaran.com/2-1/dev/naoqi/index.html#blocking-and-non-blocking-calls), which means that the next instruction will be executed only after the walk task is finished. With the following command, the robot should move 0.5m forward:
```python
motion.moveTo(0.5, 0, 0)
```



## Making NAO move and speak at the same time
Every proxy you create has an attribute named `post` that you can use to call long methods in the background. If instead of the `motion.moveTo` command used before, you use
```python
motion.post.moveTo(0.5, 0, 0)
```
you will be able to call another method simultaneously. The following commands should make the robot walk and talk at the same time:
```python
motion.post.moveTo(0.5, 0, 0)
tts.say("I'm walking and talking")
```

With `post`, you can also wait until a task is finished, using the `wait()` method. For that, create an id for the task and use it as parameter for the waiting:
```python
id_motion = motion.post.moveTo(0.5, 0, 0)
motion.wait(id_motion, 0)
```


 