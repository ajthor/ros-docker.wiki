Once you have Docker installed on your system, it's time to set up ROS on your system.

The team at OSRF have created a number of images that are available on Docker Hub, the free image repository for Docker.

## Environment Variables

The Git repo contains several environment variables which you can set to alter the behavior of the default docker-compose script.

Many of these are set in the `.env` file that is part of the Git repo. You can edit the file directly, or you can change the environment variables using the export command. For example:

```Shell
$ export ROS_VERSION=kinetic
```

- ROS_VERSION: Change this value to specify which version of ROS you are using in your containers. The docker-compose script will pull the image associated with the image you specify. ROS Indigo is the default image for the setup. Currently, only 'kinetic' and 'indigo' are supported.
- GAZEBO_MASTER_URI: Change this value only if you aren't running Gazebo in a container on your local machine.
