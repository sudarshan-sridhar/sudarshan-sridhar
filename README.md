<img src="assets/banner.svg" width="100%" alt="Sudarshan Sridhar. Robots, and the AI that runs them.">

I'm a master's student and research assistant at the University of Michigan-Dearborn. In January I start an internship at Bosch.

I also fix bugs in open source robotics software. Someone reports a can floating in mid-air, I get it to float on my machine too, and then I work out why.

<p>
<img src="assets/tag_ros2.svg" height="28" alt="ROS 2">
<img src="assets/tag_gazebo.svg" height="28" alt="Gazebo">
<img src="assets/tag_newton.svg" height="28" alt="Newton">
<img src="assets/tag_isaaclab.svg" height="28" alt="Isaac Lab">
<img src="assets/tag_mujoco.svg" height="28" alt="MuJoCo">
<img src="assets/tag_pytorch.svg" height="28" alt="PyTorch">
<img src="assets/tag_cpp.svg" height="28" alt="C++">
<img src="assets/tag_python.svg" height="28" alt="Python">
</p>

<img src="assets/fixes.gif" width="100%" alt="Six bugs before and after the fix: a wide lens that did not bend, a program that would not close, a can left hanging in mid-air, an alarm that rang 50 times, swapped red and blue, and a crash on exit">

<sub>I recreated these scenes to show each bug. They aren't recordings from Gazebo.</sub>

## Bugs I've fixed

| Before | After | Merged in |
|---|---|---|
| <img src="assets/no.svg" width="16" alt=""> Two robots loaded from separate files went straight through each other | <img src="assets/yes.svg" width="16" alt=""> They collide | [Newton](https://github.com/newton-physics/newton/pull/5542) |
| <img src="assets/no.svg" width="16" alt=""> You delete a robot holding a can, and the can stays in the air | <img src="assets/yes.svg" width="16" alt=""> It falls | [Gazebo Physics](https://github.com/gazebosim/gz-physics/pull/1201) |
| <img src="assets/no.svg" width="16" alt=""> Wide camera lenses drew everything straight | <img src="assets/yes.svg" width="16" alt=""> The picture bends like a real lens | [Gazebo Rendering](https://github.com/gazebosim/gz-rendering/pull/1471) |
| <img src="assets/no.svg" width="16" alt=""> You ask a camera for BGR, and red and blue come back swapped | <img src="assets/yes.svg" width="16" alt=""> The colors are right | [Gazebo Sensors](https://github.com/gazebosim/gz-sensors/pull/717) |
| <img src="assets/no.svg" width="16" alt=""> Ctrl+C did nothing until the simulated clock started | <img src="assets/yes.svg" width="16" alt=""> The program closes | [ROS 2 rclcpp](https://github.com/ros2/rclcpp/pull/3500) |
| <img src="assets/no.svg" width="16" alt=""> A timer that fell behind went off 50 times | <img src="assets/yes.svg" width="16" alt=""> It goes off once | [ROS 2 rclpy](https://github.com/ros2/rclpy/pull/1800) |
| <img src="assets/no.svg" width="16" alt=""> A program crashed while it was closing | <img src="assets/yes.svg" width="16" alt=""> It closes normally | [ROS Central Registry](https://github.com/openrobotics/ros-central-registry/pull/299) |

[All my pull requests, open and merged](https://github.com/pulls?q=is%3Apr+author%3Asudarshan-sridhar+-user%3Asudarshan-sridhar+-user%3AGoogle-Developer-Student-Club-Dearborn)

## Robots I've worked on

<table>
<tr>
<td width="36%"><img src="assets/phantom_claw.gif" alt="A small 3D printed robot arm on a table opening and closing its gripper"></td>
<td><b><a href="https://github.com/sudarshan-sridhar/Phantom-Claw">Phantom Claw</a></b><br>Six AI characters share one robot arm, and you can tell who is driving by the way it moves. Built with Aditi Dharmadhikari at Hack The Nest 2026.</td>
</tr>
<tr>
<td><img src="assets/g1_handover.gif" alt="A simulated humanoid passing a stick from one hand to the other, in three stages"></td>
<td><b><a href="https://github.com/sudarshan-sridhar/g1-dex3-to-brainco-handover">New hands for a humanoid</a></b><br>I swapped the hands on a simulated Unitree G1, and it could no longer pass an object from one hand to the other. It used to manage 8 tries out of 50, then none. After fine-tuning it manages 10.</td>
</tr>
</table>

- [Humanoid digital twin](https://github.com/sudarshan-sridhar/Humanoid-Digital-Twin): a 16-joint humanoid and a software copy that moves with it. [IEEE paper, 2025](https://doi.org/10.1109/ICE63309.2025.10983996)
- [Symbion](https://github.com/sudarshan-sridhar/Symbion): a wheeled robot with an arm and a six-legged one, working as a team. [Video](https://www.youtube.com/watch?v=Jj_WIXGqp1w)
- [AURA](https://github.com/sudarshan-sridhar/aura) and [Frankie](https://github.com/sudarshan-sridhar/frankie): a phone app and the robot arm it runs. [Video](https://www.youtube.com/watch?v=Ysg0zD3YTA4)

Two that have no robot in them:

- [CleanSight](https://github.com/sudarshan-sridhar/cleansight): finds hidden backdoors in vision models. [Try it](https://cleansight-vit.netlify.app)
- [TideUp](https://github.com/sudarshan-sridhar/TideUp): checks beach cleanups from before and after photos. It won Best Use of Solana at SpartaHack 11.

## Say hi

I graduate in spring 2027 and I'm looking for a full-time robotics job from May. I'm on [LinkedIn](https://www.linkedin.com/in/sudarshan-sridhar-uom) and [Devpost](https://devpost.com/sudarshansridhar18).
