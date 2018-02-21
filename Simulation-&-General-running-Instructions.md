1. In a new terminal, run `roscore`
2. In a new terminal, run `catkin build && roslaunch web_teleop backend.launch` for backend
3. In a new terminal, to run the simulator (gazebo), run `roslaunch fetch_gazebo playground.launch`
4. (Optional) To see ros logs, run `rostopic echo rosout`. This is emitted by the python command: `rospy.loginfo(...)`

-------------------
For specific services:

* Frontend: In a new terminal, run `cd /home/team4/catkin_ws/src/cse481wi18/web_teleop/frontend && polymer serve` to start the front end component. Only needs to be restarted when front end code is edited. It'll spit out a url that looks like: 'localhost:8081' or something similar; ctrl-click that link to open it in a browser.
* Karto SLAM node (Navigation): In a new terminal, run `cd /home/team4/catkin_ws/ && roslaunch fetch_navigation build_map.launch`
* Rviz (Visualization): In a new terminal, run `cd /home/team4/catkin_ws/ && rosrun rviz rviz`


OR for navigation stuff run:
`roslaunch applications build_map.launch`

-------------------
For running demos:
* First run roscore & rviz (see above for commands)
* In a new terminal: `roslaunch fetch_moveit_config move_group.launch` (specific for arm_obstacle_demo.py)
* In a new terminal: run `rosrun applications arm_obstacle_demo.py`

If it looks like running the application isn't getting a result (e.g. it's hanging), stop & rerun `roslaunch fetch_moveit_config move_group.launch`



---------------
build with debugger: (aliased as `cb` for just building or `ccb` to clean and build):
`catkin build --cmake-args -DCMAKE_BUILD_TYPE=RelWithDebInfo`

-------------------
For running perception (Using week 6's lab as example):
* First run roscore & rviz (see above for commands), gazebo not needed (verify plz)
* In a new terminal run: `rosrun applications repub_pointcloud_demo.py /home/team4/data/tags.bag`
* In a new terminal run: `rosrun perception point_cloud_demo cloud_in:=mock_point_cloud` (make sure everything is compiled via `catkin build`
* In rviz, need a PointCloud2 display in RViz with the table_cloud topic to see the segmented point cloud.

-------------------
For making labels and recognizing labels(Lab 34):
* Build and run command: `rosrun applications repub_pointcloud_demo.py /home/team4/data/<NAME_OF_LABEL>.bag` *NO NEED TO RUN THIS WHEN MAKING LABELS*.
* In a new terminal run: `roslaunch applications assignment6_2.launch`
* In a new terminal run: `cd ~/data/objects && rosrun perception extract_features <NAME_OF_LABEL>.bag <NAME_OF_LABEL>`
* In a new terminal run: `rostopic echo object_features`
* In a new terminal run: `rosbag play <NAME_OF_LABEL>.bag`
* **Finally**, to run the demo for labels: `rosparam set size_weight <some number greater than 0>` then run `./extract_features.sh`