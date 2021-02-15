# Welcome
Welcome to our project. This project is our 2020-2021 submission into the Hovergames 2 competition sponsored by NXP. In this project we were tasked in helping people during a pandemic. While most people took the approach to directly help with covid related issues such as social distancing, masking and interaction restriction enforcement, we instead, took the approach of protecting our source of food. 

## Motivation
As we have seen with COVID-19, food shortages are a real threat during a pandemic. This drone will help to autonomously guard crops/livestock from wild animals that can do extreme damage. When a pandemic hits the last thing people need to worry about is when famine will strike. In addition, the next pandemic could be an infection or bacteria carried by wild animals. In this case, it would be imperative that wild animals are kept a safe distance from human interaction. This solution will provide farmers peace of mind that their crops/livestock will be available for harvest, as well as give communities comfort that potentially infected wild animals are kept away from their neighborhood. All will be accomplished autonomously without the need to live in fear, constantly monitoring the status of many wild animals.

## Our Solution
Our solution consists of three parts: a base station, a controller and the herding drone. The base station will connect the controller to the drone. Controller will have a camera for sensing wild animal(s) in a field, and will control where the drone is told to go. The drone will also carry a camera and receive commands from the ground station. The controller via the base station will command the drone(s) to travel to certain areas in order to herd away wild animals. This solution will easily scale for multi-agent coordinated control of multiple drones to more effectively cover larger keep out zones.

### Novelty of Our Solution
Our solution applies reinforcement learning in the real world via drones. This implementation is not found very commonly in real world applications due to the complexity of a reinforcement learning problem. However we were able to reduce the complexity of our problem with constraints on our system. This means that we are able to train our RL model much faster than if it were more complex (more dimensions, input data, etc). Additionally, the use of drone to protect crops has not broke into the main stream just yet. Most farmers and ranchers use drone for crop fertilizing and photogrammetry. However our system adds one more capability to the current capabilities that drones have.

## Our Journey
We began this project back on July 30, 2020 with our Hardware submission. Once we were notified of winning the hardware idea submission we immediately purchased the drone kit and the navq board. Upon reception of the kit I was fast at work to get the drone built and the navq configured. Meanwhile Adam and I were conversing on the best Architecture choice for our project. Once we settled on one, we split the work up. Adam would be working on the RL and CNN for the drone movement and animal sensing, respectively.  

Once the drone was built I took it out in my back yard for a test flight. It was not very stable in position hold mode so I decided to add a OpticalFlow-Lidar combo for better relative positioning. This, unfortunately, was not good enough, the drone was still not positionally stable. At this point, we decided to work fully in simulation due to the danger of flying such an unstable drone in a tight space and since the competition says its not required to fly to compete.

Over the past few months we have been developing in parallel. Adam would develop the RL and CNN related python code, and I would build out the onboard C++ Agent code, the base station (router) code, and the python interface for Adam's controller code. Finally in the last few weeks we began integrating our two pieces. Since we were aligned from day one with the same architecture in mind, it has made the integration process very smooth. Additionally the use of docker for the development environment makes it a breeze (as you will see if you try and run this) to get the project up and running on each others systems.

Our goal in the near term would be to put this setup out in a field, on a ranch, and test the ability and effectiveness of the system. However a couple things would need to be modified/fixed/added before that can happen. 

## Future Goals

### Building a Base Station and Controller Stand
Deploying to the real world would mean creating a stand for our base station and controller to run on, with some sort of compute like a jetson Nano. It would need to be water tight, and have the ability to scan the field. Additionally we would either need to use stereo vision for depth estimates or use monocular depth via a calibration process. 

### Improve Position Hold Mode
As mentioned above, our drone is not as stable as it should be. With the new flow and lidar sensor it has the ability to hold position very accurately with little deviation. We need to investigate why the drone is unstable and either tune or fix any issues that we may find with the hardware configuration or software configuration.

### Hardware Improvements and Additions
In addition to the stability issues mentioned above, we would like to extend our system to have a different or additional suite of hardware. We would like to add IR cameras or thermal cameras for night time use. Another great addition would be a charging base for the drone, so when it returns to home from the mission it can land on the charger and begin to charge and prepare for its next mission.

### Better AI to Beat Human
Our current AI approach utilizes a Q-learning, tabular, approach. This means that the AI agent is using Bellman’s Equation to update a large state-action table. Due to memory constraints with this method, that state space needs to be limited to a set of discrete states. For this problem, the number of subjects (pigs) needed to be limited to 5, the “game board” needed to be limited to 5 rows x 5 columns. This is likely not enough information about the environment available for the agent to learn a good policy. The next step is to extend the current work with controllers that are function approximation (Deep Neural Network) based. This additional input information will likely benefit the AI agent in the learning process. Given that the human is able to perform pretty well with the single agent (1 UAV) problem, going to a multi-agent (multi-UAV) scenario is where the great benefit from Autonomy is likely to be gained. Scaling the AI agents for multi-agent control and/or Human-robot Teaming with a human controller is of great interest and further study is expected. Watch our repository for performance metric updates in the future. 

# Next Step
Now that you have learned what are making and why, checkout our [System Architecture](https://github.com/mcelhennyi/NXP-HoverGames-2/wiki/System-Architecture) next!