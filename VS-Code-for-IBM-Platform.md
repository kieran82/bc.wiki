# VS Code for IBM Platform

After the project code has been tested on local fabric, there are a few procedures that must be followed before the same code can be used to access the IBM Blockchain Platform.

## Export Code Package

Prior to installing code to the local fabric instance, a package file will have been created. Instructions on how to export a code package is located **[here](https://github.com/kieran82/bc/wiki/Package-a-Smart-Contract)**.

## Import Code Package on to IBM Blockchain Platform

Open the IBM Blockchain Console. The instructions for this can be found [here](https://github.com/kieran82/bc/wiki/IBM-Blockchain-Platform). As the console is not directly related to the IBM Cloud Platform, it is better to create a shortcut to the console for easy access in the future. Once in the console, navigate to the Smart contract page.

## Connection Profile

After the smart contract has been instantiated, a JSON profile file must be downloaded and copied into the client project area. 

![Installed Smart Contracts](https://github.com/kieran82/images/blob/master/IBM_smart_contracts_installed.png)  

Click on the blue Install smart contract button. A window will pop up on the right side of the screen as shown below.

![Install a smart contract window](https://github.com/kieran82/images/blob/master/IBM_install_smart_contract.png)

Click on the Add file button and locate the package file which should hopefully be stored in your CDS folder from previous steps. Select the file and click on Open. This will install the code after a short period of time. After the contract has been installed, the next step is to instantiate it. Click on the three dots to the right of the chosen contract and then click on the only menu option which is Instantiate. If successful, the instantiated contract will appear under the Instantiated smart contracts list lower down in the window.

![Instantiated smart contracts](https://github.com/kieran82/images/blob/master/IBM_instantiated_contracts.png)




