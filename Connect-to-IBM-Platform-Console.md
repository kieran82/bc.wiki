# New Console Connection

When first creating blockchain artefacts on the IBM Platform, a browser will be used to navigate to the console after the Kubernates instance has been created. During the creation of some of the blockchain artefacts, warnings will appear which state that only the current browser session will have access to the blockchain and that it would be wise to save some of the credentials locally. It is also possible to obtain the credentials later on to be given to other admin operators of the system. This page describes all of the steps to achieving this.

## Current Admin Login

The primary creator of the current blockchain instance should login to the console as normal. Once in, the identities of the following nodes will have to be downloaded.
1. Orderer Admin
1. Orderer CA Identity
1. Org1 Admin
1. Org1 CA Identity

These entities are specific to the Verifish development environment. Production and other environments will have different names, possibly more pertinent to the name of the business. all of the above can be found in the Wallet section in the Console window, as shown below.

![Wallet](https://github.com/kieran82/images/blob/master/wallet.png)

Click on the `Org1 CA Identity` box and the following window will open on the right side of the screen.

![Wallet Export](https://github.com/kieran82/images/blob/master/wallet_org1ca_export.png)

Click on the `Export Identity` button and a file called Org1 CA Identity_identity.json will be download. Keep this file for use later. Perform the same task for the remaining three identities and have the files ready for use in a different browser.

