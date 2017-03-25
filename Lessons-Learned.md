This document contains a list of lessons learned while trying to set up ROS/Gazebo with Docker.

## Table of Contents

- [[Networking]]
    - [[Docker Ports Are Tricky]]

---

### Networking

Lessons learned when setting up Networking.

#### ROS Needs Environment Variables

- __ROS__ ROS needs the environment variables to be passed to the images during creation in order to communicate. Specifically, it needs `"ROS_MASTER_URI=http://master:11311"`. Make sure the quotes are present in `docker-compose.yml`.

#### Docker Ports Are Tricky

- __GAZEBO__ Docker-compose needs the ports to be set up in a very particular way for `gzclient` to be able to connect to `gzserver`. Make sure the ports are set up using:

    ```
    ports:
      - "11345:11345"
    ```

    If you use just the single port, Docker will open up the port only in the created network for the containers. If you use double, it will map the port to the localhost in bridge mode.

    Also, YAML can incorrectly encode lower numbers, so make sure the ports are in quotes.

#### Gazebo Needs to Use the Container IP

- __GAZEBO__ Gazebo server running in a container has a private IP assigned by Docker. If you are connecting to it using a local machine, you need to use the commands from the tutorial exactly as they appear. Check the variables using `echo`. For example, `$ echo $GAZEBO_MASTER_IP`.

    ```Shell
    $ export GAZEBO_MASTER_IP=$(docker inspect --format '{{ .NetworkSettings.IPAddress }}' gazebo)
    $ export GAZEBO_MASTER_URI=$GAZEBO_MASTER_IP:11345
    ```

#### Docker for Mac Doesn't Create the `docker0` Network

- __GAZEBO__ Docker for Mac doesn't have a `docker0` network due to a way Mac sets up it's IPs. This means connecting to the bridge network can be a hassle.

$ gz log --record 1
$ gz log --record 0


$ gazebo --verbose --play ./gazebo_logs/log/*/gzserver/state.log
