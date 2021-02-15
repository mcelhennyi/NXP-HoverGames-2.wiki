# About
This page will help direct a user, who is new to the project, on how to get their environment setup for testing and development. If you would like to see a video that summarizes the below text, please visit this link <TODO>.  
  
Note that this install guide is primarily setup to work on windows. We developed all code in a windows environment, but of course this could be developed in a mac/linux host, however this will need to be some modifications to the process. As I go, I will try and highlight any potential changes that *may* be needed for other host OS's.

# Installs and Dependencies
The following list will need to be downloaded/installed on the host OS.
1. XMing - x server for windows [Click to Download](https://sourceforge.net/projects/xming/files/latest/download)
2. Clion - or some sort of IDE for C++. (more information below) [Click to Download](https://www.jetbrains.com/clion/download/download-thanks.html?platform=linux)
3. Docker for windows [Click to Download](https://desktop.docker.com/win/stable/Docker%20Desktop%20Installer.exe)
4. QGround Control [Click to Download](https://s3-us-west-2.amazonaws.com/qgroundcontrol/latest/QGroundControl-installer.exe)
5. Git bash for windows  [Click to Download](https://github.com/git-for-windows/git/releases/download/v2.30.0.windows.2/Git-2.30.0.2-64-bit.exe)
  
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

# SCAREcrow Gym Environment

### Install gym-scarecrow
`pip install -e /home/user/hovergames2/code/src/system/controller/gym_scarecrow/`

# Next Step
Now that you're done here, check out our next page [Run the Project](https://github.com/mcelhennyi/NXP-HoverGames-2/wiki/Run-the-Project)