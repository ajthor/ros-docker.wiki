Welcome to the ros-docker wiki!

Here you will find tutorials and information to get you started using ROS + Docker.

---

## Why Docker?

ROS is a formidable ecosystem that requires a lot of running processes and configuration. Often, neglecting a single configuration step means that a project can stop working as expected, and the amount of orchestration necessary to get the system ready to work is immense.

ROS also supports only a handful of operating systems fully, and preferring one operating system to another means users will likely need to set up a virtual machine to run ROS, sacrificing performance and system resources just to get ROS up and running.

In some cases, it may even make sense to separate certain processes across several systems, such as running Gazebo Server and Gazebo Client on a machine that is separate from the ROS instance. Networking ROS across multiple machines can be a nightmare, and trying to ensure that all machines are running compatible versions of ROS and Gazebo can be cumbersome and time-consuming.

Docker is the solution to many of these problems.

Docker runs containers that can encapsulate the ROS instances, enabling them to run in virtually any environment and distribute them across multiple machines seamlessly.

---

## Lessons Learned

Getting ROS/Gazebo running in Docker and communicating properly has a huge amount of pitfalls. I've compiled a list of [[Lessons Learned]] from getting this working that I hope will be useful to others.
