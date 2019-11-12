# Create a New Certificate Authority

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
