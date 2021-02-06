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