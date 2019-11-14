# New Console Connection

When first creating blockchain artefacts on the IBM Platform, a browser will be used to navigate to the console after the Kubernates instance has been created. During the creation of some of the blockchain artefacts, warnings will appear which state that only the current browser session will have access to the blockchain and that it would be wise to save some of the credentials locally. It is also possible to obtain the credentials later on to be given to other admin operators of the system. This page describes all of the steps to achieving this.

## Current Admin Login

The primary creator of the current blockchain instance should login to the console as normal. Once in, the identities of the following nodes will have to be downloaded.
1. Orderer Admin
1. Orderer CA Identity
1. Org1 Admin
1. Org1 CA Identity

Go to the [identities](https://github.com/kieran82/bc/tree/master/identities) repository to view the latest identity files. Any new or updated identity files should be saved here.

These entities are specific to the Verifish development environment. Production and other environments will have different names, possibly more pertinent to the name of the business. All of the above can be found in the Wallet section in the Console window, as shown below.

![Wallet](https://github.com/kieran82/images/blob/master/wallet.png)

Click on the `Org1 CA Identity` box and the following window will open on the right side of the screen.

![Wallet Export](https://github.com/kieran82/images/blob/master/wallet_org1ca_export.png)

Click on the `Export Identity` button and a file called Org1 CA Identity_identity.json will be download. Keep this file for use later. Perform the same task for the remaining three identities and have the files ready for use in a different browser.

## Connect using a different Browser

If you open the console in a different browser using the same login credentials, the Wallet screen will look like the one shown below.

![Wallet with no identities](https://github.com/kieran82/images/blob/master/wallet_no_identity.png)

Click on the `Add Identity` button and the following window will appear on the right side of the screen.

![Add identity to the Wallet](https://github.com/kieran82/images/blob/master/wallet_add_identity.png)

Click on the `Upload JSON` buton and click on the `Add files` button. Choose the file `Org1 CA Identity_identity.json` that was downloaded previously, and then click `Add Identity` to complete the operation. Once complete, the Org1 CA Identity will be present in the wallet, as shown in the following screen shot.

![Identity added to Wallet](https://github.com/kieran82/images/blob/master/wallet_identity_added.png)

Repeat the same operation for the other three identities. When finished, the Wallet should look like the screen shown below.

![Wallet contains all identities](https://github.com/kieran82/images/blob/master/wallet_filled.png)

## Associate Identies

After all of the identities have been saved to the Wallet, the next task is to associate those identities with the different nodes. Go to the Nodes section and click on the `Org1 CA` node.
![All Nodes](https://github.com/kieran82/images/blob/master/wallet_nodes.png)
The following window is displayed.
![Associate Identity](https://github.com/kieran82/images/blob/master/wallet_org1_ca_add_identity.png)

Click on the `Associate identity` button. The following window will appear on the right side of the screen.

![Associate Existing Identity](https://github.com/kieran82/images/blob/master/wallet_org1_ca_associate_identity.png)

Click on `Existing identity` and select `Org1 CA Identity` from the drop down list. Click on `Associate identity` to complete the operation.

![Associate Org1 CA Identity](https://github.com/kieran82/images/blob/master/wallet_associate_identity_complete.png)

The Org1 CA screen will update itself to something like the following.

![Org1 CA Identity is associated to the Org1 CA node.](https://github.com/kieran82/images/blob/master/wallet_org1_ca_complete.png)

Repeat the previous task for the remaining nodes. Choose the appropriate value from the drop down list of possibilities. The naming conventions allow for easy cross matching. 

> For the Peer Org1 node, choose `Org1 Admin`.

After the four nodes have been updated, the IBM Blockchain Platform is now available for use on the new browser.

**Note:**

Keep the JSON files in a safe location so that they can be used again if other browsers need to access the Console.
