# Using Docker

There are no notes on this page regarding the installation of Docker software. The Verifish team have already installed Docker on local machines, as well as the Azure Linux Platform with no difficulty. Any future issue of note can always be entered here when required.

## A post installation Note

When docker runs on the local machine, all of the containers and images are held in the default area, which is usually in the system folders. For local development, as well as for more control over space management, it may be useful to have docker containers and images located in the user $HOME directory. At the very least it provides a visual cue of how many containers are currently running, without the need to query docker itself. Another reason is that the default containers and images will be written to the partition given to root. If this is a separate smaller area, then it will quickly run out of space. With some images being over 1GB in size, a small root partition would quickly fill up, thereby causing the whole system to fail.

