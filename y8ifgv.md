Traceback (most recent call last):
  File "/home/team4/catkin_ws/src/cse481wi18/pathfinding/src/brain.py", line 139, in <module>
    main()
  File "/home/team4/catkin_ws/src/cse481wi18/pathfinding/src/brain.py", line 78, in main
    my_arm = arm_controller.ArmController()
  File "/home/team4/catkin_ws/src/cse481wi18/pathfinding/src/arm_controller.py", line 78, in __init__
    self._group = moveit_commander.MoveGroupCommander('arm')
  File "/opt/ros/indigo/lib/python2.7/dist-packages/moveit_commander/move_group.py", line 51, in __init__
    self._g = _moveit_move_group_interface.MoveGroup(name, robot_description)
RuntimeError: Unable to connect to move_group action server 'pickup' within allotted time (5s)
terminate called after throwing an instance of 'boost::exception_detail::clone_impl<boost::exception_detail::error_info_injector<boost::lock_error> >'
  what():  boost: mutex lock failed in pthread_mutex_lock: Invalid argument
Aborted (core dumped)
