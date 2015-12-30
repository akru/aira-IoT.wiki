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