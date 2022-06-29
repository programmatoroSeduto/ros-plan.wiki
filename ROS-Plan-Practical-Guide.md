# ROS Plan -- a practical short guide

🔗 the main doc page of [ROS Plan](https://kcl-planning.github.io/ROSPlan/documentation/)

🔗 the gitHub page of [ROS Plan](https://github.com/KCL-Planning/ROSPlan)

# ⚙️ HOW TO Install ROS Plan

🔗 in particular see the [README, Installation](https://github.com/KCL-Planning/ROSPlan)

```bash
sudo apt install flex bison freeglut3-dev libbdd-dev python-catkin-tools ros-$ROS_DISTRO-tf2-bullet

--- ISSUE ---
Reading package lists... Done
Building dependency tree       
Reading state information... Done
freeglut3-dev is already the newest version (2.8.1-3).
freeglut3-dev set to manually installed.
Some packages could not be installed. This may mean that you have
requested an impossible situation or if you are using the unstable
distribution that some required packages have not yet been created
or been moved out of Incoming.
The following information may help to resolve the situation:

The following packages have unmet dependencies:
 python-catkin-tools : Depends: python-catkin-pkg (>= 0.2.9) but it is not installable
                       Depends: python-osrf-pycommon but it is not installable
E: Unable to correct problems, you have held broken packages.

-- UNABLE TO SOLVE THE ISSUE --
(base) root@35ff54b0625c:~/test_ws/src# sudo apt-get install python-osrf-pycommon
Reading package lists... Done
Building dependency tree       
Reading state information... Done
Package python-osrf-pycommon is not available, but is referred to by another package.
This may mean that the package is missing, has been obsoleted, or
is only available from another source

E: Package 'python-osrf-pycommon' has no installation candidate
(base) root@35ff54b0625c:~/test_ws/src# sudo apt-get install python-osrf-pycommon^C
(base) root@35ff54b0625c:~/test_ws/src# sudo apt-get install python-catkin-pkg
Reading package lists... Done
Building dependency tree       
Reading state information... Done
Package python-catkin-pkg is not available, but is referred to by another package.
This may mean that the package is missing, has been obsoleted, or
is only available from another source
However the following packages replace it:
  python3-catkin-pkg

E: Package 'python-catkin-pkg' has no installation candidate
```

🔗 About this issue [Can I still use catkin init and catkin build when I can't install python-catkin-tools?](https://answers.ros.org/question/356355/can-i-still-use-catkin-init-and-catkin-build-when-i-cant-install-python-catkin-tools/), see the log message: it's pretty much the same. 

It seems to be a common issue of `python-catkin-tools`. 

🔗 the post above suggests [this page](https://github.com/catkin/catkin_tools/issues/594), which however is not so helpful. 