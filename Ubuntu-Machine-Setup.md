# Installing Ubuntu

There are many sources online that will guide you on the easiest way to install Ubuntu. As it is quite common for most PCs to come with windows already installed, the usual course of action is to have a dual boot machine i.e. where a choice of operating system is provided at boot time. The general procedure is to first download the Ubuntu ISO from the Ubuntu website and then use a Windows program such as Rufus to convert a memory stick into a bootable device. Then it's a matter of modifying the boot sequence in the BIOS.

## Software Installation List

After Ubuntu has been installed, the following list of programs should also be installed. The program list is geared towards a Node and Blockchain oriented development machine. Most of the programs should be installed as a matter of course as they are integral to any program development on a Linux machine.

Many programs can be installed straight from the command line. To bring up the terminal program that comes with Ubuntu, use the following key sequence:
`CTRL+ALT+T`

### Software worthy of consideration

* Terminator - This is a command line terminal program that has the capability to split into multiple windows within a single window. There are advantages to this when trying to monitor multiple command lines at once.
* Guake - This is another multi-window terminal program that allows each window to be given a different title. This facility is very useful when running Hyperledger Fabric on a local machine using multiple docker containers. For most other situations, Terminator is probably more useful.


***
**Note:** Prior to installing any programs, it is best to run `sudo apt-get update` to ensure that the system is up to date.

1. [cURL](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup#curl)
1. git
1. Docker
1. nvm
1. Node.js
1. Visual Studio Code with IBM Blockchain Platform extension
1. FileZilla
1. MySQL

***
# cURL
This program can be installed from the command line using the following command
`sudo apt-get install curl`

# git
git is the source control system used at VeriFish. The current remote repository is hosted on GitHub. Contact a GitHub administrator to either obtain a user account or to be invited to repositories if a GitHub account already exists.

This program can be installed from the command line using the following command
`sudo apt-get install git`
followed by
`git --version` to verify that the installation was a success.