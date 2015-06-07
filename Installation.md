The scripts are pretty easy to "install". The only requirement is to have your environment set for ROS (see [here](http://wiki.ros.org/indigo/Installation/Ubuntu#indigo.2BAC8-Installation.2BAC8-DebEnvironment.Environment_setup) for more information). Technically each scripts internally uses one or more of the tools provided by ROS so if these cannot be found the script will fail to run too.

Here is a list of steps you have to follow:

1. Set the environment for working with ROS
2. Download the scripts (either as a ZIP file or by running **git clone**)
3. For each script (or recursively) do

      ```shell
      $ chmod a+x <name-of-script>
      ```

4. Add the path to the scripts to your PATH (for example in **.bashrc**). This allows you to run each script from whatever folder you are currently in (that is if you have the required permissions to do so)