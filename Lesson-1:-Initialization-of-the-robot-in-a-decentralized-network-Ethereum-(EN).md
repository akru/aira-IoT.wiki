This lesson helps you to prepare workspace for AIRA IoT based on Ethereum platform and ROS "Robot Operating System". Ubuntu 14.04 Trusty Tahr recommended.

At first, you need install ROS, visit the oficial wiki-page for more details <http://wiki.ros.org/indigo/Installation/Ubuntu>.
Setup your computer to accept software from packages.ros.org. ROS Indigo ONLY supports Saucy (13.10) and Trusty (14.04) for debian packages.
```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```
![](https://habrastorage.org/files/dbb/6d2/d6b/dbb6d2d6b7054687be3475dd27a46ae8.png)
Keys setup:
```bash
sudo apt-key adv --keyserver hkp://pool.sks-keyservers.net --recv-key 0xB01FA116
```
![](https://habrastorage.org/files/d45/2cc/b04/d452ccb04fd74adc80f5b4b634c6bb9a.png)
Make sure your Debian package index is up-to-date:
```bash
sudo apt-get update
```
![](https://habrastorage.org/files/887/ad1/ccc/887ad1cccebf4049b3e08e836069983a.png)
Install next packages, all dependencies will be installed automatically: 
```bash
sudo apt-get install ros-indigo-mavros ros-indigo-rosbridge-suite
```
![](https://habrastorage.org/files/b01/37d/4e2/b0137d4e24fd49ca9b6328b11ace249a.png)
It's convenient if the ROS environment variables are automatically added to your bash session every time a new shell is launched:
```bash
echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
![](https://habrastorage.org/files/966/2d6/237/9662d6237da44a1886a24680a6341e96.png)
The next step is Etereum geth installation (for more details visit <https://github.com/ethereum/go-ethereum/wiki/Installation-Instructions-for-Ubuntu>):
```bash
sudo add-apt-repository ppa:ethereum/ethereum
```
![](https://habrastorage.org/files/f3b/a0f/b92/f3ba0fb92c5b4f21bc82869d04b8cea0.png)
Refresh the information about repositories:
```bash
sudo apt-get update
```
Install geth and additional packages:
```bash
sudo apt-get install geth nodejs npm
```
![](https://habrastorage.org/files/8fa/bb8/5c2/8fabb85c29c9402fa25f30360001c6f0.png)
Create a symbolic link for nodejs:
```bash
sudo ln -s /usr/bin/nodejs /usr/bin/node
```
![](https://habrastorage.org/files/fd4/8ab/f79/fd48abf790a146308b0c18743dace7c6.png)
Install giflib-dbg, git and g++:
```bash
sudo apt-get install giflib-dbg git g++
```
Also, we need a mavproxy for python:
```bash
pip install --user mavproxy
```
![](https://habrastorage.org/files/ab9/122/5fc/ab91225fcdd343529642c7798b479c4d.png)
Make a directory for a project:
```bash
mkdir AIRA
```
![](https://habrastorage.org/files/a67/8c2/bd5/a678c2bd506e4e66ad017f9bd1b1ef7b.png)
Download the project in this directory:
```bash
git clone https://github.com/aira-dao/aira-IoT
```
![](https://habrastorage.org/files/7b7/22a/511/7b722a51179940509f71f4570de8dc06.png)
ROS workspace initialisation, folders structure and links:
```bash
mkdir -p row_ws/src
cd row_ws/src
ln -s ../../
ln -s ../../aira-IoT/ROS/dron_ros_tutorial/
ls
```
![](https://habrastorage.org/files/1b6/872/bdb/1b6872bdb1854cdeb0e463e244f74de7.png)
Workspace initialisation:
```bash
catkin_init_workspace
```
![](https://habrastorage.org/files/c99/36f/5a9/c9936f5a975649699376fa00b590f49d.png)
Package compilation:
```bash
cd ..
catkin_make
```
![](https://habrastorage.org/files/204/1f7/14e/2041f714e7614031a4abdbe12d51ab56.png)
Add automatic initialisation in the .bashrc file:
```bash
sudo echo "source ~/AIRA/ros_ws/devel/setup.bash" > ~/.bashrc
```
![](https://habrastorage.org/files/38c/7a8/e87/38c7a8e87c4a4efa8350dd272709fc43.png)
Create a folder for geth:
```bash
mkdir ~/AIRA/geth_node
```
And create special folder for Ethereum contracts:
```bash
cd ~/AIRA/geth_node
mkdir scripts
```
Create the script for work with geth
```bash
echo "#!/bin/bash geth --jspath='scripts' attach" > geth_attach.sh
```
and give rigths for execution:
```bash
chmod +x geth_attach.sh
```

