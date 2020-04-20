Welcome to the Home-Service-Robot wiki!

Summarizing this Project:
* Wrote shell scripts to launch the launch files of installed packages like **_gmapping_**, **_turtlebot_teleop_** etc.,
* Tested the built robot in localization and navigation
* Created **pick_objects** package and wrote a node to communicate with the ROS navigation stack and autonomously send successive goals for the robot to reach
* Created **add_markers** package and wrote a node which publishes a single shaped cube 
* Modified the **add_markers** node to:
   1. Initially shows the marker at the pickup zone 
   2. Hides the marker once the robot reaches the pickup zone
   3. Waits 5 seconds to simulate a pickup
   4. Shows the marker at the drop off zone once the robot reaches it
