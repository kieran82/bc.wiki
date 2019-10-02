# Introduction
Contract code (chaincode) is installed the same way locally as it is on the IBM Platform. That gives the extension an advantage in that there is no need to re-package code for other environments - it all installs using the same method and single package file.

There is the facility to perform unit tests on the contract code which does save time ensuring that the code runs correctly before officially installing it on the local fabric.

If the extension has installed correctly, the following panels will be available in the IBM Extension panel.
### SMART CONTRACT PACKAGES
When you package a contract, it will be displayed in this panel. The actual package file will be held in $HOME/.fabric-vscode/packages

### LOCAL FABRIC OPS
Initially this will not display anything until the local fabric is started. If the fabric is not running, there are only two choices available, either to start it or else to tear down the docker containers. If no docker containers/images are available, the only available option will be to create a blockchain instance. This will take some time as there is a lot of work to do with at least 5 or 6 docker containers to be instantiated and run. 

**Note:**
_If there is trouble creating the containers i.e. the extension reports a failure to execute a shell command, use a terminal window and navigate to $HOME/.fabric-vscode/runtime and run the generate.sh command. This will usually create the images and run them without issue, provided all of the prerequisites are available, Docker, go, etc._

After starting the local fabric, the following will be presented.

![local_fabric_ops.png](https://github.com/kieran82/images/blob/master/local_fabric_ops.png)

There are four elements on display here.

1. Smart Contracts
This section displays the list of contracts installed as well as those that have been instantiated. A contract is not ready to be used unless it has been instantiated. Clicking on install will display the contents of $HOME/.fabric-vscode/packages. The contract already in use will not be displayed on the list.

* Clicking on Instantiate will display a list of contracts that have yet to be instantiated. A number of questions will follow regarding which function to use, but the one most used in the Verifish examples is the initLedger function. All of the contracts use this function to create a small list of JSON objects and create a new block in the ledger. No parameters are reuqired.

2. Channels
The default channel is called mychannel. This name is also used on the IBM Test ledger so that local code can be used to access the remote platform without too much modification.

2. Nodes
The three basic nodes required for a basic blockchain instance appear here. They are the peer, certificate authority (ca) and the orderer. The orderer is in charge of ordering the requests on a first come first served basis.
2. Organizations
The organisations are organised around Membership Service Providers (MSPs). The orderer requires one and Org1MSP is provided for the Peer node. 

With all of the above in place, a local blockchain instance is now available and may be accessed by the project code. The code in all of the projects is contained under the server folder. The main files of importance are the network.js and the testFunctions.js files. The network file acts as a server to requests sent from the test functions in testFunctions.js. The code in network.js takes available information so that it has the correct credentials and is subsequently able to create a high level API call to the hyperledger fabric instance based on local configuration items. These will be explained later.


### FABRIC GATEWAYS
This will default to the local fabric when it is running. It is also possible to create a gateway here that can be used to connect to the IBM cloud blockchain instance. It is also possible to connect to the cloud without creating a gateway and this can be achieved by downloading some information from the instantiated contract on the IBM instance. This will be explained in another section.

### FABRIC WALLETS
The wallets refer to the areas where cryptographic credentials are stored for the various users. The `User@org1.example.com` user was created by right clicking the ca.org1.example.com item under Nodes in the LOCAL_FABRIC_OPS panel. This user name was inherited from tutorials so it can become more meaningful in a production or non-experimental code phase.

**Note:** Within the server folder, there is also a local_fabric_wallet folder. Any new user created in the aforementioned manner should be copied to this folder. In general, it is safe to copy the entire contents of $HOME/.fabric-vscode/wallets/local_fabric_wallet to the local_fabric_wallet under the server folder. The IBM VS Code extension also provides help with this. In the FABRIC WALLETS tab on the left, right click on local_fabric_wallet and choose `Export Wallet` from the popup menu. This will provide a dialogue box from which the destination for the local wallet can be chosen. For the current projects, the folder goes under the server folder.

 