# Using Docker

There are no notes on this page regarding the installation of Docker software. The Verifish team have already installed Docker on local machines, as well as the Azure Linux Platform with no difficulty. Any future issue of note can always be entered here when required.

## A post installation Note

When docker runs on the local machine, all of the containers and images are held in the default area, which is usually in the system folders. For local development, as well as for more control over space management, it may be useful to have docker containers and images located in the user $HOME directory. At the very least, it provides a visual cue of how many containers are currently running, without the need to query docker itself. Another reason is that the default containers and images will be written to the partition given to root. If this is a separate smaller area, then it will quickly run out of space. With some images being over 1GB in size, a small root partition would quickly fill up, thereby causing the whole system to fail.

### Creating a New Location

On a Linux system, navigate to `/etc/docker` as root. There is a good chance that this directory may only contain a single file called key.json. Create a new file called daemon.json - the fastest way may be to use the touch command e.g. `touch daemon.json`. After the file has been created, open it for editing, either while still as root or through using sudo with an editor if no longer logged in as root. Enter the following lines:

`{`

   `"graph": "/home/jerome/docker/"`

`}`

where `jerome` represents the current home folder for the user. For a server, this may point to a different mount or else some area that is available to all administrators. There is no need to create the docker folder in advance. Once the file has been saved, restart the docker daemon and the docker folder should look like this on your system - (Linux Mint).

![Docker at home](https://github.com/kieran82/images/blob/master/Docker_home.png)

The docker folder has the lock symbol which means that it is not available to the currently logged in user.

Any previously created images will no longer be available. When running the IBM Extension again, all of the docker images will be re-created, so it will take time to start up. Once the images have been created, startup times will be much faster thereafter.



