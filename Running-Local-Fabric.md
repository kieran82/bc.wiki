# Local Fabric

Follow [this link](https://github.com/kieran82/bc/wiki/Create-Blockchain-Project-using-VS-Code-IBM-Extension) to see how a blockchain VS Code Project is created. 
The IBM VS Code extension creates a local run time environment in a hidden folder called .fabric-vscode. This will normally be situated under the home folder of the user that installed the extension. It is made up of a number of folders and will normally have the following 

`packages`

`runtime`

`wallets`

## packages
The packages folder stores contract code packages that are created when CTRL+SHIFT+P is used in VS Code. This key combination will display the common commands that may be used in a typical blockchain project. These will appear in the top of the list in the window that drops down at the top of the screen. 

_**Warning:**_
Only the contract code needs to be packaged. Therefore, before calling the package command, ensure that you have used the lib folder as the opening folder i.e. using the Open Folder command in the File menu. Then when you call the package command, only the chain code will be packaged. The lib folder must have its own package.json file which will only contain dependencies that are needed for running smart contract. The projects in the bc repository will all have examples of this.

Different versions of the same contract can be packaged by changing the version number in the package.json file.

## runtime
The runtime folders contains all of the artefacts necessary to run a fully functional blockchain using docker containers for all of the major components e.g. a single peer, an orderer, a certificate authority, etc. Once the blockchain instance has been started, all of the items can be viewed in the IBM extension panel.

Within the runtime folder are the same items that would be created if an independent blockchain instance was required. At the top level are the shell programs used to create, run and stop the docker containers.

## wallets
The wallets folder contains the admin credentials for accessing the blockchain. If extra users are created within the IBM extension, their credentials will end up here under a folder named after the user name. All of the test examples use `User1@org1.example.com.` When you navigate to wallets/local_fabric_wallet, you will see a folder named after that user. 

### Projects and Wallets
The default fabric user for a blockchain project is admin. Throughout the test projects in the **bc** folder, there will be an additional user called `User1@org1.example.com`. This user is initially created from within a blockchain project and the wallet is then copied to all of the other projects. However, as all local users are contained in the project folder called local_fabric_wallet, the folder for User1 will have to be copied from the same folder located at `.fabric-vscode/wallets/local_fabric_wallet`. More detailed instructions can be found [here](https://github.com/kieran82/bc/wiki/Create-Local-Users).

