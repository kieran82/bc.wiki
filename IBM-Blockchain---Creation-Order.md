# Essential Elements for a Blockchain Instance

The following instructions provide details on the steps necessary to create a working blockchain instance on the IBM Blockchain Platform. It is assumed at this stage that the main infrastructure elements are in place i.e. Kubernates with a single cluster and one instance of a Blockchain Platform Service. A typical example, as seen in the IBM cloud account, is shown below.

**Note:** _The names used in this example can all be changed to something more meaningful. Just remember to save the security credentials for future reference._

![IBM Resource List](https://github.com/kieran82/images/blob/master/IBM-Resource-list.png)

* Certificate Authority Verifish CA admin adminpw accept defaults

## Add Certificate Authority

As an example, use `Verifish CA` as the display name of the certificate authority. Then, as is common with the IBM tutorials, use `admin` and `adminpw` as the ID and password respectively. Wait until the little green box shows on the top right corner of the Verifish CA. Refresh the screen if it does not happen within a minute. Once ready, click on the box to open the CA settings. The first task is to associate an identity. Use the same credentials as before. After that, the page is ready to register new users.

Click on `Register user` and add the following
* Enroll ID _vfadmin_ _vfadminpw_, accept the defaults and then register the user.
Next create a peer user
* Enroll ID _vfpeer_ _vfpeerpw_. Change the Type to peer and then register the user. 

## Note: Newer version of the console has extra steps.
1. Create another entry for the soon to be created MSP - call it what you want but best to have MSP in the title, as you will need it later. Enter a password and the select the `admin` type from the Type dropdown. This will be required for when you create an MSP.

## Add Membership Service Provider (MSP)
Go to the Organisations tab on the left panel and click to enter. 
* Enter MSP Display name `Verifish MSP` and `vfmsp`, as the MSP ID.
Expand the `Root Certificate Authority details`
* Use `Verifish CA` as the Root Certificate Authority. 
Enter the `Admin Certificate` details
* Enroll ID _vfadmin_ _vfadminpw_, accept the defaults and then register the user.
* Use `Verifish MSP Admin` in the identity name field, then click on `Generate`
* Next, click on Export to save the certificate details
* Then click on `Create MSP Definition`

## Create a Peer

Go to the Nodes page by clicking on the box of four blocks at the top of the left panel. Click on the `Add peer` box in the Nodes page. Accept the default selection in step 1 and move on to the next step.

* Enter `Verifish Peer` as the display name and click next.
* Use `Verifish CA` as the certificate authority.
* Enroll ID _vfpeer_ with a password of _vfpeerpw_ and use `Verifish MSP` as the Organisation MSP. Click Next.
* Use `Verifish MSP Admin` in Associate Identity. Click Next. Then click `Add peer` to finish the task.

## Create an Orderer Certificate Authority

Go to the Certificate Authorities section under Nodes and click `Add Certificate Authority`.
* Accept the IBM default in Step 1 and click `Next`
* Enter `Orderer CA` as the display name. 
* Enter _admin_ and _adminpw_ as the credentials and click `Next`.
* Finally, click on the `Add Certificate Authority` button to complete the task.

After the node has been created (green box), click on the Order CA box to register users. However, the first task will be to associate an identity with the node. Click on the `Associate identity` button, Enter _admin_ and _adminpw_ as the credentials. Accept `Orderer CA Admin` as the display name, then click on `Associate identity`. 

Click on `Register user` and add the following
* Enroll ID _ordereradmin_ _ordereradminpw_, accept the defaults and then register the user.
Next create a peer user
* Enroll ID _ordererpeer_ _ordererpeerpw_. Change the Type to peer and then register the user. 

## Add Membership Service Provider for the Orderer

Go to the Organisations tab on the left panel and click to enter. 
* Enter MSP Display name `Orderer MSP` and `orderermsp`, as the MSP ID.

Expand the `Root Certificate Authority details`
* Use `Order CA` as the Root Certificate Authority. 

Enter the `Admin Certificate` details
* Enroll ID _orderadmin_ _orderadminpw_, accept the defaults and then register the user.
* Use `Orderer MSP Admin` in the identity name field, then click on `Generate`
* Next, click on Export to save the certificate details
* Then click on `Create MSP Definition`

## Add an Orderer

Go to the Nodes page and click on `Add orderer` under the Orderers heading.
* Accept the IBM default in step one. Click on `Next`.
* Use `Orderer` as the display name. Accept any other defaults and click on `Next`.
* Select `orderadmin` from the enroll ID list. Enter _orderadminpw_ as the secret.
* Select `Order MSP` as the Organisation MSP. Click `Next`.
* Accept `Orderer CA Admin` as the identity and click `Next`.
* The last step is to review the settings and then click on `Add ordering service` to finish the task.

## Add an Organisation

If the orderer node is ready (green box), click on it. Click on `Add organization` under Consortium members. Select `Verifish MSP' from the dropdown list. Then click on `Add organization`.

## Create a Channel

Select `Channels` from the left menu tab. 

* Click on the `Create channel` box. 
* Name the channel `vfchannel`
* Accept Orderer as the Ordering Service
* Select Verifish MSP and click on `Add`
* Add a tick to the Operator checkbox.
* The update policy will be 1 out of 1
* The `Creator organization` will be Verifish MSP
* The identity will be Verifish MSP Admin

Click on `Create channel` to finish the task.

## Join a Channel

* Click on the `Join channel` box.
* Click Next to accept the default.
* Enter `vfchannel` into the Channel text box.
* Click Next
* Select Verifish Peer which will be the only default available.
* click `Join channel` to finish the task.

# Create an Application Admin

An application administrator will have to be created. This administrator will be used to create local users with permission to access the remote blockchain instance. The IBM tutorials have always used the `app-admin` and `app-adminpw` credentials. Go to the Verifish CA block in the Nodes Certificate Authorities section and click to go into the details section. Click on `Register user` and use _app-admin_ and _app-adminpw_ as the credentials. Click on Next. Click on `Add attribute` and add `hf.Registrar.Roles` as an attribute. Use an asterisk(*) as the attribute value. Then click Register user to complete the task.