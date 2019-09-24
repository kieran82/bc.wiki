# Package a Smart Contract

When packaging a smart contract(chaincode), all that is required is the code contained in the lib folder. The lib folder has the smart contract code. Any code outside of lib is part of the client code and **should not be packaged**. Prior to packaging the code, close the current project if it is open in the client area. Use the File | Open Folder... menu option and locate the lib folder. Click on it and press OK.

There are a few ways to package a smart contract. You can use SHIFT+CTRL+P to bring up the VS Code command window, which drops down from the top of the window. Select **IBM Blockchain Platform: Package a Smart Contract Project**. This will automatically increase the version number in the package.json file.

Another method of achieving the same objective is to use the IBM Blockchain extension. The list of current packages is in a window **SMART CONTRACT PACKAGES** at the top of the bar on the left of the screen. Click on the three dots to show a popup menu. Select Package a Smart Contract Project. The new package will appear either as the first version or else one minor version greater than the previous.

## Export a Package

Exporting a package will be a common task, so it is probably wise to always have the same destination for your exported packages e.g. name a folder as **CDS** or **cds** and always save your packages there. This will be useful later on when it comes to locating packages to install on the IBM Platform.

While still using the IBM Blockchain extension, got to the **SMART CONTRACT PACKAGES** window. Right click on the package to be exported and choose **Export Package** from the popup menu. Navigate to and open your CDS folder and then click on the Export button.

![Package Export dialog box.](https://github.com/kieran82/images/blob/master/package_export_dialog.png)