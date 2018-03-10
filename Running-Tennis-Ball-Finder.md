## To test perception: ##
`roscore`




`rosrun applications repub_pointcloud_demo.py /home/team4/catkin_ws/src/cse481wi18/tennis_ball_perception_data/reachable.bag`



` roslaunch applications hallucinate_tennis_balls.launch data_dir:=/home/team4/catkin_ws/src/cse481wi18/tennis_ball_perception_data/`


---

## astro ##



`roslaunch applications see_tennis_balls.launch` (launches rviz - pick a ?

---
## Both ## 

`roslaunch applications tennis_ball_map.launch`

`roslaunch fetch_api move_group.launch`


`roslaunch fetch_gazebo playground.launch`

`cd ~/catkin_ws/cse481c/.../pathfinding/src && rosrun pathfinding brain.py`