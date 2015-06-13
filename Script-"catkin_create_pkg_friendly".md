### Description:
**catkin_create_pkg_friendly** is intended a more user-friendly approach to creating ROS packages. It provides essential information to the user which helps him/her to learn more about **catkin_create_pkg** and ROS

### Design:
The script offers a multi-level task-oriented selection menu. The following list offers a short description for each more important (sub-)menu item:

1. **ROS Workspace** - this option offers the user to create a package no matter which working directory his terminal session is in. There two things to be considered here - automatic detection of workspaces based on the environment variable ROS_PACKAGE_PATH and automatic validation of a user-specified path. Currently the first works only for **/home**-based workspaces. It detects entries in ROS_PACKAGE_PATH, which contain **/home** and **/src** as substring. Next it checks (using validation) if the probably path is indeed a ROS workspace. This is the job of the second procedure - automatic workspace validation. What it does is basically check for two things - if the given path has **src** as sub-folder and if the **.catkin_workspace** file is present in the root of the workspace. This is not a perfect solution but if the user follows the ROS tutorial it should work without any issues. Detection of multiple workspaces is also included. The script offers a selection of all detected ROS workspaces and also allows the user to enter a custom path (which is of course validated!) if the result from the automatic detection was unsatisfactory. User is also able to override the validation process and still create a package in a directory that does not qualify as a valid workspace. In the future I plan to make this whole thing optional by simply adding the current path where the script was started from as package path if no other path has been selected. For now the script issues an error if no path has been given

2. **Name** - a package has to have a name. For now any name can be entered. In the future I plan to add name validation so that the user can enter only names that are conform with the ROS naming conventions

3. **Version**(optional) - package version. Currently the user can enter anything here (no restriction of the format). Defaults to 0.0.1 if no version is selected (only upon entering this menu that is)

4. **Author|Maintainer**(optional) - package can have one or multiple authors and maintainers. No removal of already entered authors and maintainers is supported for now

5. **TODO - License**(optional) - package can support one or multiple licenses.

6. **Languages** - the user can pick one or more programming languages that will be used in the package. Selected languages can also be further managed by offering the user an automatically generated list of those for removal

7. **Tasks**(optional) - based on the task(s) the package is supposed to fulfil the user can select one or multiple task each with a set of dependencies linked to it. These will be resolved during the creation stage! Based on the type of task (and its dependencies) one or more languages might be added to the package language support.

8. **View pkg**(optional) - view the current information about the package

9. **Create** - checks if the necessary information (package path, name and language support) has been entered, resolves the dependencies (for example: C++ becomes roscpp, Python becomes rospy, task "Image processing" becomes image_view, image_proc, image_rotate ... and so on).

***
## Features:
The script has an extensive set of features. More are added as the development progresses:
* IN PROGRESS: Extensive semi-automatic generation of a ROS package including information such package name, package path, set of supported languages (roscpp (C++), rospy (Python) etc.), task-based dependencies, one or multiple authors and maintainers etc.
* IN PROGRESS: Allows the user to create packages in batch based on a configuration files
* Automatic detection of any ROS workspace in the user's **home** directory. A valid workspace is considered to be a directory that contains the **.catkin_workspace** file in its root directory and a subdirectory **src** (where the packages are created). The detected workspaces will be displayed as a list so that the user can choose from those
