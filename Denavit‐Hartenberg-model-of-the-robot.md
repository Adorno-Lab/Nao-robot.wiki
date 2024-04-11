The robot NAO H25 V5 (our robot) has 24 joints, all revolute. The image below shows the robot in the zero posture, i.e., when all the joints have value zero, and a diagram illustrating the joints.

[image]

According to the Aldebaran documentation, in this zero posture, all the 




We divided the robot in five kinematic chains: head, left arm, right arm, left leg, and right leg. The table below lists the joints (in order) of each chain.

| Chain |       Joints      |
|:------|:-----------------|
|  Head  | HeadYaw<br>HeadPitch |
|  LArm / RArm | (L/R)ShoulderPitch<br>(L/R)ShoulderRoll<br>(L/R)ElbowYaw<br>(L/R)ElbowRoll<br>(L/R)WristYaw |
|  LLeg / RLeg | (L/R)HipYawPitch<br>(L/R)HipRoll<br>(L/R)HipPitch<br>(L/R)KneePitch<br>(L/R)AnklePitch<br>(L/R)AnkleRoll |