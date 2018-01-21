1. In a new terminal, run `roscore`
2. In a new terminal, run `catkin build && roslaunch web_teleop backend.launch` for backend
3. In a new terminal, cd to '/home/team4/catkin_ws/src/cse481wi18/web_teleop/frontend' and run `polymer serve` to start the front end component. Only needs to be restarted when front end code is edited. It'll spit out a url that looks like: 'localhost:8081' or something similar; ctrl-click that link to open it in a browser.
4. In a new terminal, to run the simulator (gazebo), run `roslaunch fetch_gazebo playground.launch`
5. (Optional) To see ros logs, run `rostopic echo rosout`. This is emitted by the python command: `rospy.loginfo(...)`