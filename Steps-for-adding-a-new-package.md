Run: 
`cd cse481c
catkin create pkg perception_msgs --catkin-deps message_generation message_runtime`
Then: 

1. Add perception_msgs in find_packages in CmakeList.txt
2. <build_depend>perception_msgs</..>
3. <exec_depend>perception_...

ALL in the package that's importing 'perception_msgs/ObjectFeatures.h'


and in the package that's being imported (e.g. perception_msgs)

1. do in Cmakelist
... other stuff