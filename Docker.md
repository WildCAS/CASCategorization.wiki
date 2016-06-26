# Docker

## What is Docker?

Docker is an application wrapper that will isolate the application's file system, configuration, libraries, etc from the host system. This level of isolation will allow for an quicker and easier setup by creating a container for the application. See the [official Docker website](https://www.docker.com) for more details. This project will employ Docker's Compose whichwill allow for configuring Docker Contains with greater abstraction. Most importantly, it will remove most operating system dependent environments, thus providing a more consistent development environment for all.

## Getting started with Docker

Please see [Docker Compose Installation Guide](https://docs.docker.com/compose/install/) for instructions. Please note that for Windows developers may have to install Docker Toolbox, **not** Docker for Windows (which is currently under limited Windows editions support).

(Feel free to play around with the Django Docker Composer tutorial, it will provide some intuition) ☺

## Running Docker
1. Verify that Docker is installed by running `docker-compose --version`. Ensure that the version is at least 1.7.1.
  - For Windows users only: Start the Docker Quickstart Terminal.
2. Navigate to the repo folder in terminal.
3. Type in `docker-compose up` to start the setup process. During this time, Docker will be downloading a Python 3.5 Docker image and Postgres onto that image. After downloading the necessary files, Docker will be configuring that image to use Postgres and install the required pip packages. For Windows developers, Docker will have to employ Virtualbox to setup the Python image and will be asking for more permissions to set up networking between the Docker Virtualbox image and Windows. After completing, it'll display the address which the app can be reached (for Windows, the address will not suffice, you will have to find local IP address of the Docker image, which can be done with `docker-machine ip`).
4. Ctrl + c the Docker instance as migrations will have to be run so to execute, the command is `docker-compose run web python manage.py migrate`, Windows users will have to add a `-d` flag.
5. Execute `docker-compose up` again to run the instance. 

(And no need to modify and db settings 😊!)

Questions or comments or suggestions?
Feel free to file an issue and/or create a PR!