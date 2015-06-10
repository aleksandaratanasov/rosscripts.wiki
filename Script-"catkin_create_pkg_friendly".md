**catkin_create_pkg_friendly** is intended a more user-friendly approach to creating ROS packages. It provides essential information to the user which helps him/her to learn more about **catkin_create_pkg** and ROS


***
## Features:
The script has an extensive set of features. More are added as the development progresses:
* IN PROGRESS: Extensive semi-automatic generation of a ROS package including information such package name, package path, set of supported languages (roscpp (C++), rospy (Python) etc.), task-based dependencies, one or multiple authors and maintainers etc.
* IN PROGRESS: Allows the user to create packages in batch based on a configuration files
* Automatic detection of any ROS workspace in the user's **home** directory. A valid workspace is considered to be a directory that contains the **.catkin_workspace** file in its root directory and a subdirectory **src** (where the packages are created). The detected workspaces will be displayed as a list so that the user can choose from those
