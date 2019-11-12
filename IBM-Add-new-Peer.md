# Adding a New Peer Organisation

Use the following instructions to create a new Peer on the IBM Blockchain Platform.

First log into the IBM Console which is currently located at [IBM console](https://293c1c9864a04395ba4fab9bd24d3605-optools.euc02.blockchain.cloud.ibm.com/nodes)
If you do not have an existing session on the go, you will be taken to the main login screen.

## IBM Console

After logging in to the console, you may be presented with a screen similar to the following. In this screen, there is currently only one peer. However, the same principle will apply regardless of the current peer count.

![Console Main Screen](https://github.com/kieran82/images/blob/master/console-new-org-ca.png)

## Create a Certificate Authority

It has always been a recommendation that each organisation should have their own certificate authority. Therefore, before adding a new peer, creating a certificate authority for that peer should be the first step. Click on the blue Add Certificate Authority button, as shown above. Use the default selection and click on the blue `Next` button at the bottom right of the screen. As this is a demonstration blockchain platform, we will follow the same  naming pattern as the one used in [build a network tutorial.](https://github.com/IBM/fabcar-blockchain-sample#4-build-a-network)

**CA display name** - this will be Org2 CA

**CA administrator enroll ID** - this will be admin

**CA administrator enroll secret** - this will be adminpw


Click on the `Next` button and then click on the `Add Certificate Authority` button to complete the task. It takes a while for the node to materialise. The node itself will not be ready unless the box on the top right corner is green. The following screen shows the node in the state where it is not functional yet.
![Awaiting Org2 to instantiate](https://github.com/kieran82/images/blob/master/console-org2-creation.png)

## Associate Identity for Org2

Click on the newly created CA node after the top right box has turned green. If it does not turn green of its own accord, refresh the page every few minutes to check. After clicking the box, the following screen is displayed.
![Associate Identity](https://github.com/kieran82/images/blob/master/console-org2-create-identity.png)

Click on the blue `Associate Identity` box. The following screen will be displayed.
![Associate Identity steps](https://github.com/kieran82/images/blob/master/console-associate-id-add.png)

Accept the default action which is set to `Enroll ID`
**Enroll ID** - admin

**Enroll secret** - adminpw

**Identity display name** - accept the default of `Org2 CA Admin`

Click on the blue `Associate identity` button. The following screen will appear after a short pause.
![CA Identity Associated](https://github.com/kieran82/images/blob/master/console-ca-id-created.png)

### Adding an Admin Identity

Click on the blue `Register user` button. Enter the following details:

** Enroll ID ** org2admin

** Enroll secret** org2adminpw

** Type ** client

![Org2 Admin Registration](https://github.com/kieran82/images/blob/master/console-org2admin-registration.png)

Click on Next to get to the next step. Click on `Register user` to complete the task. `org2admin` will now appear on the list of registered users. For org2admin, click on the three dots at the end of the line and choose `Enroll identity` to go to the next task. The following screen will be displayed.
![Enroll Org2 Admin Step 1](https://github.com/kieran82/images/blob/master/console-enroll-org2admin-identity-step1.png)

Enter the following values:

**Enroll ID** org2admin

**Enroll secret** org2adminpw

Click on `Next` to continue. The following screen will appear.
![Enroll Org2 Admin Step 2](https://github.com/kieran82/images/blob/master/console-enroll-org2admin-identity-step2.png)

Enter `Org2 Admin` then click on the `Export identity` button. After the file has been downloaded, click on the `Add identity to Wallet` button to complete the task.

## Add Peer Org2

Click on the blue `Register user` button. Enter the following details:
**Enroll ID** peer2

**Enroll secret**  peer2pw

**Type** peer

Click on Next to get to the next step. There is no need to add attributes. Click on `Register user` to complete the task. after a short pause, org2admin should appear on the list of registered users.

![Peer2 Registration Step 1](https://github.com/kieran82/images/blob/master/console-peer2-registration.png)

Click on Next to get to the next step. There is no need to add attributes, so click on `Register user` to complete the task. Peer2 will be added to the list of registered users.

The following screen shows the current list of users.

![List of Registered Users](https://github.com/kieran82/images/blob/master/console-registered-users.png)

### Create Membership Service Provider (MSP) DEfinitions

Go to the Organizations tab in the left navigation pane and click to get to the `Organizations` page. Click on `Create MSP definition`. Enter details as follows:

**MSP display name** Org2 MSP

**MSP ID** org2msp

**Root Certificate Authority** Org2 CA

**Enroll ID** org2admin

**Enroll secret** org2adminpw

**Identity Name** Org2 MSP Admin

Click on the blue `Generate` button. After a short delay, the following message should appear.
![Message to export details](https://github.com/kieran82/images/blob/master/console-MSP-generate-message.png)

Click on `Export`. The file Org2 MSP Admin.json will be downloaded. Store this file in [GitHub](https://github.com/kieran82/bc/tree/master/identities). The identities project is part of the main `bc` repository. Read this [page](https://github.com/kieran82/bc/wiki/Connect-to-IBM-Platform-Console#connect-using-a-different-browser) to understand why it is important to store the file for future reference.

Finally, click on the blue `Generate MSP definition` button to complete the task. After a short pause, the screen will return to the main `Organizations` screen where Org2 MSP  will be listed.

## Add Peer Org2

Go to the Nodes screen and click on the blue `Add peer` box. The following screen will appear.

Accept the default and click on `Next`. The following screen will appear. 

Enter `Peer Org2` as the display name. There is no need to check any of the tick boxes as the defaults are suitable for the current Verifish set up. Click on `Next` to proceed. The following screen appears.

Enter the following details:

**Certificate Authority** Org2 CA

**Peer enroll ID** peer2

**Peer enroll secret** peer2pw

**Organization MSP** Org2 MSP

Click on `Next1` to continue. The following screen should appear.


