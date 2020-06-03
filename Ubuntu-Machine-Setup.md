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
**Note:** Prior to installing any programs, it is best to run `sudo apt-get update` to ensure that the system is up to date. Any command that uses `sudo` requires elevated privileges to allow the command to be executed, therefore it is important that you use the correct password.

1. [cURL](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup#curl)
1. [git](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup/#git)
1. [Docker](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup/#docker)
1. [nvm (Node Version Manager)](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup/#nvm)
1. [Node.js](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup/#nodejs)
1. [Visual Studio Code with IBM Blockchain Platform extension](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup#visual-studio-code)
1. [FileZilla](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup#filezilla)
1. [MySQL](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup#mysql)

***
# cURL
curl is at the top of the list because as you will discover, it is used as part of the installation process for other programs in the list.

This program can be installed from the command line using the following command
`sudo apt-get install curl`

# git
git is the source control system used at VeriFish. The current remote repository is hosted on GitHub. Contact a GitHub administrator to either obtain a user account or to be invited to repositories if a GitHub account already exists.

[Home -->](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup#software-installation-list)


This program can be installed from the command line using the following command
`sudo apt-get install git`

followed by

`git --version` to verify that the installation was a success.

# Docker
Go to [docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/) to read more on the installation.

Docker is an integral component in the running of Hyper Ledger Fabric blockchain in the local environment as well as on the IBM Blockchain Platform. Install the program using the following command. 

`sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common`

Run this command next.
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

followed by

`sudo apt-get install docker.io`

Test the docker installation by running `sudo docker run hello-world`

### Note:
Docker needs to be run without the sudo command when running and installing the IBM Visual Studio Code extension. Look at this [URL](https://askubuntu.com/questions/477551/how-can-i-use-docker-without-sudo#:~:text=If%20you%20don't%20want,writable%20by%20the%20docker%20group.&text=Either%20do%20a%20newgrp%20docker,activate%20the%20changes%20to%20groups.) to get more information on how to do this.

### Docker Compose
This software is required by the Visual Studio Code IBM Blockchain Platform extension. Run the following command
`sudo curl -L "https://github.com/docker/compose/releases/download/1.14.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

Finally, run the following command to make docker-compose executable.
`sudo chmod +x /usr/local/bin/docker-compose`

## Additional docker Tasks

Read this [page](https://github.com/kieran82/bc/wiki/Docker) if you would like to have more control over where docker images are stored.

[Home -->](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup#software-installation-list)

# nvm
Run the following command to install nvm
`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.1/install.sh | bash`

Test the command by running `nvm -v`

# Node.js

Node.js can be installed by using the `nvm` command e.g.
> nvm install v8.16.2 

The version above was not used by accident. Currently, Hyperledger Fabric does not run on any other version than Node 8. Although nvm allows multiple versions of Node to exist and run on a single machine, it is probably nest to leave version 8 as the only one available if blockchain development is going to be a core development area. 

There are ways of manipulating nvm by giving it a single default node version in a configuration file. This file can be found in /home/$USER/.nvm/alias/default. After the installation command used above, the contents of the file had this line.
> v8.16.2

If multiple versions of node are available and you want to ensure that the default will always be a version 8, ensure that the file has that version in it. You can then use `nvm` to use another version in a different session, safe in the knowledge that the default for the machine remains as version 8.

**Note:**
* The node_modules folder is not saved to GitHub, so once the source code has been download, the folder will have to be recreated. An `npm rebuild` may be all that is required, but on a brand new Ubuntu build, some other commands may need to be run first. If errors appear, try running this command `sudo apt install build-essential` and then running the `npm install <package name>` again.

[Home -->](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup#software-installation-list)

# Visual Studio Code

This program can be installed without the use of the command line. The GUI method uses the Ubuntu Software program which can be found by searching for software or using the icon if present in the Ubuntu 'dock' or taskbar.

Use the WinKey to bring up the search box for software, as shown next.

[Home -->](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup#software-installation-list)

![Ubuntu Software Search](https://github.com/kieran82/images/blob/master/ubuntu-software.png)

When inside the program window, use the magnifying glass icon to search for Visual Studio Code and proceed to install it from there.

[Home -->](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup#software-installation-list)

# FileZilla

FileZilla can also be installed using the Ubuntu Software program. Search for FileZilla and click on the option of your choice. After the program has installed, search for it using the WinKey search and open the program. The program icon will be displayed on the dock. If you want it to remain there permanently, right click it and choose `Add To Favourites`.

[Home -->](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup#software-installation-list)


# MySQL

MySQL can be installed as a normal service on Ubuntu. However, as part of the VeriFish drive to a docker oriented solution provider, the instructions to run MySQL as a docker container are described here. More detailed information can be found [here](https://hub.docker.com/_/mysql)

* Open a terminal session and run the following command `docker pull mysql`






[Home -->](https://github.com/kieran82/bc/wiki/Ubuntu-Machine-Setup#software-installation-list)
