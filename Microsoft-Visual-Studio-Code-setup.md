# VS Code Download
Visual Studio code may be downloaded using _sudo apt-get code_ in Ubuntu based installations, such as Ubuntu or Linux Mint. Verifish are currently using Ubuntu version 16.

### Note:
There are currently some issues with the latest VS Code (1.37) and the IBM extension version (1.0.6+). Therefore, until newer versions can be verified, it is best to use VS Code 1.36 and IBM Extension version 1.0.5.
**VS Code 1.41 and IBM Extension v.1.0.18 currently work fine on Ubuntu 18.**

## IBM Blockchain Platform prerequisites

* VS Code version 1.32 or greater
* Node v8.x or greater and npm v5.x or greater
* Docker version v17.06.2-ce or greater
* Docker Compose v1.14.0 or greater
* Go version v1.12 or greater for developing Go contracts
* Java v8 for developing Java contracts

Java is not required for Verifish applications. 
**Node version 8.16.1 is required for running hyperledger fabric.**
It may be best to also install Node Version Manager if newer versions are also required for other areas of development. NVM allows different versions to be used. For example, some of the future client application code may require newer versions of Node.js, therefore when developing these applications, being able to switch the development environment to a newer version may prove useful.

* node --version
* npm --version
* docker --version
* docker-compose --version
* go version
* java -version

The latest version is 1.41 version of VS Code can be downloaded from [VS Code 1.41](https://code.visualstudio.com/updates/v1_41).

## IBM VS Code Extension

Within VS Code, go to the Extensions tab and search for IBM. It is more than likely that the VS Code extension will appear at the top of the list. There is no choice but to install the latest version. Once that is done, it may be worth trying to see will it work. Version 1.0.6 failed when trying to establish itself as a blockchain enabled add-on.

After the extension has loaded, a box representing a 2d block should appear on the left panel in the VS Code window. Click on the box to instantiate the blockchain extension.

Click [here](https://github.com/kieran82/bc/wiki/Running-Local-Fabric) for a more detailed description on the workings of local fabric.

[Using the IBM VS Code Extension](https://github.com/kieran82/bc/wiki/Installing-code-to-local-Fabric)

[Explanation of projects](https://github.com/kieran82/bc/wiki/Blockchain-Project-Structure)

[Create a Blockchain Project](https://github.com/kieran82/bc/wiki/Create-Blockchain-Project-using-VS-Code-IBM-Extension)