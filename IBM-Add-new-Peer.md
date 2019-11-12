# Adding a New Peer Organisation

Use the following instructions to create a new Peer on the IBM Blockchain Platform.

First log into the IBM Console which is currently located at [IBM console](https://293c1c9864a04395ba4fab9bd24d3605-optools.euc02.blockchain.cloud.ibm.com/nodes)
If you do not have an existing session on the go, you will be taken to the main login screen.

## IBM Console

After logging in to the console, you may be presented with a screen similar to the following. In this screen, there is currently only one peer. However, the same principle will apply regardless of the current peer count.

![Console Main Screen](https://github.com/kieran82/images/blob/master/console-new-org-ca.png)


***

* [Create a new Certificate Authority](https://github.com/kieran82/bc/wiki/Create-Org2-Certificate-Authority)

* [Register User](https://github.com/kieran82/bc/wiki/Add-Org2-Admin-Identity)

* [Register Org2 Peer](https://github.com/kieran82/bc/wiki/Add-Peer-Org2-Identity)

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


