<h1><picture><source media="(prefers-color-scheme: dark)" srcset="assets/name_dark.svg"><img src="assets/name_light.svg" height="58" alt="Sudarshan Sridhar"></picture></h1>

I'm doing my master's at the University of Michigan-Dearborn, where I'm also a research assistant. In January I start at Bosch. Most of what's on here is robots.

<img src="assets/marker.webp" width="100%" alt="A small robot arm on a table holds out a red marker, and I take it from the gripper">

<sub>That's me taking the marker. The arm is <a href="https://github.com/sudarshan-sridhar/Phantom-Claw">Phantom Claw</a>. I built it with <a href="https://github.com/Aditi1900">@Aditi1900</a> in November. Six AI characters share it, and each one moves it differently.</sub>

<br>

<h3><picture><source media="(prefers-color-scheme: dark)" srcset="assets/h_bugs_dark.svg"><img src="assets/h_bugs_light.svg" height="32" alt="Bugs I fixed"></picture></h3>

This fall I started fixing bugs in Gazebo, ROS 2 and Newton.

With one of Gazebo's physics engines, if a robot was holding a can and you deleted the robot, the can stayed up in the air. [Now it falls](https://github.com/gazebosim/gz-physics/pull/1201). Left is before, right is after. I remade the scene in MuJoCo so it's easier to see.

<img src="assets/can.gif" width="100%" alt="Two copies of the same scene. The robot disappears. On the left the can stays in the air, on the right it falls onto the table">

These are merged too:

- Wide lenses bend the picture, and Gazebo's newer graphics engine ignored that. This is the biggest fix I've done so far. [gz-rendering](https://github.com/gazebosim/gz-rendering/pull/1471)
- Two robots loaded from separate files went straight through each other in Newton. [newton](https://github.com/newton-physics/newton/pull/5542)
- A script for merging robot recordings could wipe one of the files you gave it. [Isaac Lab](https://github.com/isaac-sim/IsaacLab/pull/9976)
- A ROS 2 program wouldn't close. If you hit Ctrl+C before the simulated clock had started, it hung forever. [rclcpp](https://github.com/ros2/rclcpp/pull/3500)
- Very large negative times in ROS 2 could flip and come out positive. [rclcpp](https://github.com/ros2/rclcpp/pull/3520)
- A timer could go off once for every clock update if it fell behind. In my test that was 50 times instead of once. [rclpy](https://github.com/ros2/rclpy/pull/1800)
- You'd ask a Gazebo camera for BGR images and it would send RGB anyway, so red and blue came out swapped. [gz-sensors](https://github.com/gazebosim/gz-sensors/pull/717)
- Two ROS 2 Python packages each loaded their own copy of the same libraries, and the program crashed when it closed. [ros-central-registry](https://github.com/openrobotics/ros-central-registry/pull/299)

[More are waiting for review.](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3Asudarshan-sridhar+-user%3Asudarshan-sridhar)

<h3><picture><source media="(prefers-color-scheme: dark)" srcset="assets/h_robots_dark.svg"><img src="assets/h_robots_light.svg" height="32" alt="More robots"></picture></h3>

[Swapping a humanoid's hands](https://github.com/sudarshan-sridhar/g1-dex3-to-brainco-handover). I gave a simulated Unitree G1 a different pair of hands and it stopped being able to pass an object from one to the other. It went from 8 out of 50 tries to 0. Fine-tuning got it to 10, so it still fails most of the time.

[Humanoid digital twin](https://github.com/sudarshan-sridhar/Humanoid-Digital-Twin). A 16-joint humanoid and a software copy that moves with it. There's [an IEEE paper](https://doi.org/10.1109/ICE63309.2025.10983996) on it.

[Symbion](https://github.com/sudarshan-sridhar/Symbion). A wheeled robot with an arm and a six-legged one that work together. [Video](https://www.youtube.com/watch?v=Jj_WIXGqp1w)

[AURA](https://github.com/sudarshan-sridhar/aura) and [Frankie](https://github.com/sudarshan-sridhar/frankie). A phone app and the robot arm it runs. [Video](https://www.youtube.com/watch?v=Ysg0zD3YTA4)

[CleanSight](https://github.com/sudarshan-sridhar/cleansight). This one has no robot. It checks vision models for hidden backdoors. [Try it](https://cleansight-vit.netlify.app)

<br>

I graduate this spring and I'm looking for a full-time robotics job from May. [LinkedIn](https://www.linkedin.com/in/sudarshan-sridhar-uom) is the best place to reach me.
