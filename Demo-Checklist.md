NOTE: next time on astro, pull down files
* `setrobot astro && rosrun rviz rviz -d [...]/navigation.rviz` ON LAPTOP - probably need to copy over - it will be ~/Desktop/team4navigation.rviz on laptop if it is there
* `roslaunch applications astro_launch_everything.launch` SSHED INTO ASTRO
* Localize the robot on rviz!!!
* wait, then run: `roslaunch applications brain.launch` (ON ASTRO)'

--

when switching to web app, 
polymer, main, 

## frontend branch testing ##

* `setrobot astro && rosrun rviz rviz -d [...]/navigation.rviz` ON LAPTOP - probably need to copy over - it will be ~/Desktop/team4navigation.rviz on laptop if it is there
* `roslaunch applications astro_launch_everything.launch` SSHED INTO ASTRO
* wait, then run: `roslaunch applications main.launch` (ON ASTRO)'
* wait, then cd into frontend dir and `polymer serve` 


if frontends not working, echo topic in main.py