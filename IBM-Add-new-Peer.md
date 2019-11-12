# Adding a New Peer Organisation

Use the following instructions to create a new Peer on the IBM Blockchain Platform.

First log into the IBM Console which is currently located at [IBM console](https://293c1c9864a04395ba4fab9bd24d3605-optools.euc02.blockchain.cloud.ibm.com/nodes)
If you do not have an existing session on the go, you will be taken to the main login screen.

## IBM Console

After logging in to the console, you may be presented with a screen similar to the following. In this screen, there is currently only one peer. However, the same principle will apply regardless of the current peer count.

![Console Main Screen](https://github.com/kieran82/images/blob/master/console-new-org-ca.png)


***

* [Create a new Certificate Authority](https://github.com/kieran82/bc/wiki/Create-Org2-Certificate-Authority)

* [Add Org2 Admin Identity](https://github.com/kieran82/bc/wiki/Add-Org2-Admin-Identity)

* [Register Org2 Peer](https://github.com/kieran82/bc/wiki/Add-Peer-Org2-Identity)

* [Create Org2 MSP Definition](https://github.com/kieran82/bc/wiki/Create-Org2-Membership-Service-Provider-(MSP)-Definition)

## Add Peer Org2

Go to the Nodes screen and click on the blue `Add peer` box. The following screen will appear.
![Add Peer Step 1](https://github.com/kieran82/images/blob/master/console-add-peer-step1.png)

Accept the default and click on `Next`. The following screen will appear. 

![Add Peer Step 2](https://github.com/kieran82/images/blob/master/console-add-peer-step2.png)

Enter **Peer Org2** as the display name. There is no need to check any of the tick boxes as the defaults are suitable for the current Verifish set up. Click on `Next` to proceed. The following screen appears.

![Add Peer Step 3](https://github.com/kieran82/images/blob/master/console-add-peer-step3.png)

Enter the following details:

**Certificate Authority** Org2 CA

**Peer enroll ID** peer2

**Peer enroll secret** peer2pw

**Organization MSP** Org2 MSP

Click on `Next` to continue. The following screen should appear.

![Add Peer Step 4](https://github.com/kieran82/images/blob/master/console-add-peer-step4.png)

Select **Org2 Admin** from the drop down list. Click on `Next` to continue. A summary screen of the previously entered values is shown. 

![Add Peer Step 5](https://github.com/kieran82/images/blob/master/console-add-peer-step5.png)

If successful, a small message is displayed and the page returns to the main Nodes screen. Peer Org2 will not be immediately active as it takes some time to set up the docker containers running under Kubernates. When the peer is ready, the grey box on the top right of the Peer Org2 box will turn green, as is the case with all of the other entities showing on the page.

click on `Add peer` to complete the task.

