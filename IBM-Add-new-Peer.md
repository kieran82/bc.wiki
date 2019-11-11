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