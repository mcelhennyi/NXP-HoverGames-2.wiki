# About
This page will help direct a user, who is new to the project, on how to get their environment setup for testing and development. If you would like to see a video that summarizes the below text, please visit this link <TODO>.  
  
Note that this install guide is primarily setup to work on windows. We developed all code in a windows environment, but of course this could be developed in a mac/linux host, however this will need to be some modifications to the process. As I go, I will try and highlight any potential changes that *may* be needed for other host OS's.

# Installs and Dependencies
The following list will need to be downloaded/installed on the host OS.
1. XMing - x server for windows
2. Clion - or some sort of IDE for C++. (more information below)
3. Docker for windows
4. QGround Control
5. Git bash for windows  
  
For Clion, I have a bashrc entry that allows for the user to download the tarball for clion, place it in the docker directory in this project, and then untar the the file within the container once built (below) and begin to use it by simply launching the alias `clion&` in the git bash window that opens when the development script is executed.

# Downloading and Preparing the Project
This section will show how to utilize the aforementioned tools to get the project running.

## Clone Our Repo
1. Navigate to a directory where you would like to store our project on your system, for this write-up's use we will call that the `project-root` directory.
2. In the `project-root` open a git bash 
![](https://github.com/mcelhennyi/NXP-HoverGames-2/blob/master/wiki_assets/gitbash.png)
3. Then run the following command: `git clone https://github.com/mcelhennyi/NXP-HoverGames-2.git`
4. TODO: Submodules????

## Run the Dev Container
Here we will execute the docker commands to run the developement container found in the `docker` directory of the project. Docker is a great tool for creating a OS level configuration (packages, software, etc) in a reproduceable way. This means that (barring any docker or host specific restrictions) your system should be able to run our project with relative ease.  

Note that when the final command is ran, it will take a good bit (30 mins) to build the docker file. This is due to several items being built in the container build process. The good thing is, this is only true on the first execution (or any execution after a change to the dockerfile).  

First we need to open a powershell and navigate to our docker directory. Note that if you chose a drive other than your C:// drive you will need to change powershell to the correct drive first before navigating. Below will include this step, simply skip if this does not apply to your situation.

Below is a screenshot of the required commands:
![](https://github.com/mcelhennyi/NXP-HoverGames-2/blob/master/wiki_assets/powershell_commands.png)

1. First we need to open a powershell.
2. Then navigate to the correct disk with the `<disk letter>:` command.
3. Then we need to navigate to the project we cloned above: `cd <disk letter>:\absolute\path\to\project\docker`
4. Finally we can run the command to launch the container: `.\run_dev.sh <disk letter>:\absolute\path\to\project`

## Clion Setup
Before we can actually execute the code, you may first want to setup Clion so you can develope/build/debug in the IDE.

Once you have executed the run command in the previous section, you should have a git-bash window open up similar to this:
![](https://github.com/mcelhennyi/NXP-HoverGames-2/blob/master/wiki_assets/development-bash.png)

At this point we can Un-tar the clion, setup the bashrc for our alias, and launch Clion. All commands below are to be ran within the git-bash (aka the container).

### Untar CLion
1. Change to the hovergames2/docker directory: `cd hovergames2/docker`
2. Untar the clion: `tar -xf CLion-<version number>.tar.gz` 

### Edit the Alias
1. vi ~/.bashrc
2. Navigate to the bottom (page-down)  
3. Modify the line `alias clion="/home/user/hovergames2/docker/clion-2020.2.3/bin/clion.sh"` to match what ever version your clion was that you downloaded.
4. Exit vi and same the update `:wq <press enter>`
5. Lastly `source ~/.bashrc` to make the changes take effect. Note that any time the  container is re-built this modification will need to be made to use the alias. Alternatively you can update the dockerfile directly, which will cause a long rebuild.

## Run the System Requirements
This setup relies on a few things, due to the docker networking constraints on windows we need to setup a `mavlink-router` to help route the mavlink messages to and from the drone to the ground station and the agent code. Additionally we are going to setup for SITL mode, so this means launching a PX4 SITL. Lastly we will need to have the base station running standalone (or the agent) depending on which one is to be debugged in Clion. These steps are shown below. Order does matter.

### Spin up mavlink-router
Back in the powershell we need to open a dedicated window for the mavlink-router executable. This will not create a new container, but rather will give you a new bash-prompt into the already created container.

1. In powershell, run `.\run_dev.sh <path to repo-root>`.
2. In the new git-bash window execute the rest of the commands.
3. Find the docker host IP address: `getent hosts host.docker.internal | awk '{ print $1 }'`
4. Execute `mavlink-routerd -e  <docker host ip address>:14550 127.0.0.1:14550`

At this point the mavlink router is running. QGround control and the agent (once the sitl is turned on below) will be able to connect to the autopilot. Note that the router can some times crash when disconnects occur, just simply run the 4th command above again.

### Spin up PX4 Sitl
Like the container, the first time this command is ran it can take a while. However subsequent executions should be quick.

1. Open a new bash window. See the mavlink-router setup for instructions on opening a new bash prompt.
2. Navigate to the PX4 repo, which is downloaded by default in the docker build process, via: `cd ~/px4`
3. Next execute the sitl, this can be ran in headless mode as well: `make px4_sitl gazebo_iris_opt_flow` or `HEADLESS=1 make px4_sitl gazebo_iris_opt_flow`

Now we have the mavlink-router and the sitl running. Next we can begin to setup our code base and get it connected to this system as well!

## Build and Run Our Project Components
Our system is made up of 3 component types: Agent(s), a Base Station, and Controller(s). We must first turn on the base station before any other components can be started. Below shows one option: run the base station, debug the agent. Of course these can be flipped around or you can choose to just run both (external to clion after building each component).

### The Base Staion
This section will describe building a base station node. 

1. Open a new bash window. See the mavlink-router setup for instructions on opening a new bash prompt.
2. Open clion `clion&`.

Now we can modify the project source to prepare for a Base station build. 

At the top of the `main.cpp` we have a #define called `BASE_MODE` this, when set to 1, will configure the project to build a base station executable. See below:  
![](https://github.com/mcelhennyi/NXP-HoverGames-2/blob/master/wiki_assets/clion-main.png)

As you can see this is configured with `0` so it will actually build an Agent node. Change to 1 and build, you may also need to reset/reload the cmake first. These a re shown below:  

#### Reload Cmake
![](https://github.com/mcelhennyi/NXP-HoverGames-2/blob/master/wiki_assets/clion-cmake-reset.png)

#### Build the Project
![](https://github.com/mcelhennyi/NXP-HoverGames-2/blob/master/wiki_assets/clion_build.png)

Once the build completes, we can copy out the executable for manual execution. 
1. In the bash prompt execute the following: `cd ~/ && cp ~/hovergames2/code/bin/HoverGames2 ./`.
2. Now we can execute the base station with the following command: `cd ~/ && ./HoverGames2`.

### The Agent
Now we can setup clion to build the agent. 

1. Simply change the #define from `#define BASE_MODE 1` to `#define BASE_MODE 0`.
2. Build the project, like we did above.

Now that we have a built project, either copy out the executable (with a name change so it doesnt override the base station executable) or simply press the debug/run icon in the upper right hand corner. 

### The Controller
Lastly 

