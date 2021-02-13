# Install Dependencies
This guide assumes you have already followed [this](https://nxp.gitbook.io/8mmnavq/getting-started/quickstart) guide to setup your navq board. Make sure the navq is turned on, and on your network.  

If you are connecting from windows, make sure to enable x-server forwarding:
![](https://github.com/mcelhennyi/NXP-HoverGames-2/blob/master/wiki_assets/x11_forwarding.png)  
This will allow for the various GUI commands to open up a display via xming

## Docker
You will need to follow the install instructions [here](https://docs.docker.com/engine/install/ubuntu/) for the arm64 install of docker.

Then you will want to give the user sudo-less docker access:  
`sudo groupadd docker`  
`sudo usermod -aG docker $USER`  
Then log out and back in.

Then run the linux dev script:   
`cd ~/path/to/git/repo/`  
` ./run_dev_linux.sh ~/path/to/git/repo/`  


sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.6 1
sudo -E add-apt-repository -y ppa:george-edison55/cmake-3.14
sudo -E apt-get update
sudo apt-get install cmake


