To begin, you'll need to make sure you have Docker installed on your system. Follow the instructions on [Docker's website](https://docs.docker.com/engine/installation/) to install Docker on your system.

## Docker Compose

To simplify the use of Docker with ROS, we will use a package called `docker-compose`, a standard package that comes with Docker on some machines.

1. If you need to install docker-compose manually, you can install it using `pip`, or by following the instructions in the [docs](https://docs.docker.com/compose/install/).

2. Next, we need to take a look at the [`docker-compose.yml`](https://github.com/ajthor/ros-docker/blob/master/docker-compose.yml) file in the Git repo for more information on what it is doing.

    In the first section under "services", we can see that the file is creating a container named `master` which runs `roscore`. When we start docker-compose, we are telling Docker to download the ROS image and start an instance of it on our system with the command `roscore`. This is just like opening up a terminal window and typing `roscore`, but instead of opening up a terminal in a virtual machine, we have a fully-encapsulated Docker container.

    __NOTE:__ Every ROS system needs roscore to be running, and we need to connect to it in every subsequent ROS container. Setting `"ROS_MASTER_URI=http://master:11311"` in the environment variables of every container means we will be able to connect to the master node and publish all of our topics on the same network.

    All of the following entries under "services" describe more instances of ROS that we are running on our system.

    You will likely need to modify the `docker-compose.yml` file to suit your needs. More information on how to edit the file can be found in the [docker-compose file reference](https://docs.docker.com/compose/compose-file/#build).

3. Starting docker-compose is a simple, one-line command that takes the form:

    ```Shell
    $ docker-compose up -d
    ```

    The `-d` at the end tells docker-compose that we want to run in daemon mode, which means we don't want to interact with the boxes directly as they start, and would like to run them in the background.

4. You can stop all images created by docker-compose using the commands:

    ```Shell
    $ docker-compose stop
    $ docker-compose rm
    ```

    This will leave the images on your computer, so that you can start them again using `docker-compose up -d`. This can be useful if you just want to stop and restart the images again to update the files being used in each container, but if you need to free up disk space, you can remove the images entirely by running the command `docker images` to display a list of each image, and then `docker rmi <image_id>` to delete the image.

## Next Steps

Now that you have Docker installed and set up on your system, it is time to begin [setting up ROS](https://github.com/ajthor/ros-docker/wiki/Setting-Up-ROS).
