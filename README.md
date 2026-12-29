# Hi, I'm Sudarshan

I work on robots and the AI that runs them. I'm finishing a master's in computer science at the University of Michigan-Dearborn, where I'm also a research assistant. In January I start an internship at Bosch.

The rest of the time I fix bugs in the open source software other people's robots run on. This is what some of them looked like:

<p align="center">
  <img src="assets/fixes.gif" width="820" alt="Six bugs before and after the fix: a camera lens that did not bend, a program that would not close, a can left hanging in mid-air, a timer that rang 50 times, swapped red and blue, and a crash on exit">
</p>
<p align="center"><sub>Scenes I recreated to show each bug, not simulator footage.</sub></p>

### Bugs I've fixed

| What went wrong | What happens now | Merged in |
|---|---|---|
| Two robots loaded from separate files passed straight through each other | They collide | [Newton](https://github.com/newton-physics/newton/pull/5542) |
| Delete a robot holding a can, and the can stayed in the air | It falls | [Gazebo Physics](https://github.com/gazebosim/gz-physics/pull/1201) |
| Wide camera lenses came out perfectly straight | The picture bends like a real lens | [Gazebo Rendering](https://github.com/gazebosim/gz-rendering/pull/1471) |
| Ask a camera for BGR and red and blue came back swapped | The colors are right | [Gazebo Sensors](https://github.com/gazebosim/gz-sensors/pull/717) |
| Ctrl+C did nothing until the simulated clock started | The program closes | [ROS 2 rclcpp](https://github.com/ros2/rclcpp/pull/3500) |
| A late timer fired 50 times to catch up | It fires once | [ROS 2 rclpy](https://github.com/ros2/rclpy/pull/1800) |
| A program crashed while it was closing | It exits cleanly | [ROS Central Registry](https://github.com/openrobotics/ros-central-registry/pull/299) |

[See everything I have open and merged](https://github.com/pulls?q=is%3Apr+author%3Asudarshan-sridhar+-user%3Asudarshan-sridhar+-user%3AGoogle-Developer-Student-Club-Dearborn)

### Robots I've built and broken

<table>
<tr>
<td width="34%"><img src="assets/phantom_claw.gif" alt="A small 3D printed robot arm on a table opening and closing its gripper"></td>
<td>
<b><a href="https://github.com/sudarshan-sridhar/Phantom-Claw">Phantom Claw</a></b><br>
One robot arm shared by six AI agents, built with Aditi Dharmadhikari at Hack The Nest 2026.
</td>
</tr>
<tr>
<td><img src="assets/g1_handover.gif" alt="A simulated humanoid passing a stick from one hand to the other, in three stages"></td>
<td>
<b><a href="https://github.com/sudarshan-sridhar/g1-dex3-to-brainco-handover">New hands for a humanoid</a></b><br>
I gave a simulated Unitree G1 different hands and it forgot how to pass an object from one to the other. It went from 8 good tries out of 50 to none. Fine-tuning got it back to 10.
</td>
</tr>
</table>

- [Humanoid digital twin](https://github.com/sudarshan-sridhar/Humanoid-Digital-Twin): a 16-joint humanoid and its live software copy. [Published at IEEE ICE 2025](https://doi.org/10.1109/ICE63309.2025.10983996).
- [Symbion](https://github.com/sudarshan-sridhar/Symbion): a wheeled arm and a six-legged robot that work together. [Video](https://www.youtube.com/watch?v=Jj_WIXGqp1w)
- [AURA](https://github.com/sudarshan-sridhar/aura) and [Frankie](https://github.com/sudarshan-sridhar/frankie): a phone app and the robot arm it runs. [Video](https://www.youtube.com/watch?v=Ysg0zD3YTA4)

And two without a robot:

- [CleanSight](https://github.com/sudarshan-sridhar/cleansight): finds hidden backdoors in vision models. [Try it](https://cleansight-vit.netlify.app)
- [TideUp](https://github.com/sudarshan-sridhar/TideUp): checks beach cleanups from before and after photos. Best Use of Solana at SpartaHack 11.

### Find me

[LinkedIn](https://www.linkedin.com/in/sudarshan-sridhar-uom) · [Devpost](https://devpost.com/sudarshansridhar18)

I graduate in spring 2027 and I'm looking for full-time robotics work from May.
