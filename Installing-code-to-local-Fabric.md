# Introduction
Code is installed the same way locally as it is on the IBM Platform. That gives the extension an advantage in that there is no need to re-package code for other environments - it all installs using the same method and single package file.

There is the facility to perform unit tests on the contract code which does save time ensuring that the code runs correctly before officially installing it on the local fabric.

If the extension has installed correctly, the following panels will be available in the IBM Extension panel.
### SMART CONTRACT PACKAGES
When you package a contract, it will be displayed in this panel. The actual package file will be held in $HOME/.fabric-vscode/packages

### LOCAL FABRIC OPS
Initially this will not display anything until the local fabric is started. If the fabric is not running, there are only two choices available, either to start it or else to tear down the docker containers. If no docker containers/images are available, the only available option will be to create a blockchain instance. This will take some time as there is a lot of work to do with at least 5 or 6 docker containers to be instantiated and run. 

**Note:**
_If there is trouble creating the containers i.e. the extension reports a failure to execute a shell command, use a terminal window and navigate to $HOME/.fabric-vscode/runtime and run the generate.sh command. This will usually create the images and run them without issue, provided all of the prerequisites are available, Docker, go, etc._

After starting the local fabric, the following will be presented.



### FABRIC GATEWAYS

### FABRIC WALLETS

 