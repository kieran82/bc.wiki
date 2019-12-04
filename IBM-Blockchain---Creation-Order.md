# Essential Elements for a Blockchain Instance

The following instructions provide details on the steps necessary to create a working blockchain instance on the IBM Blockchain Platform. It is assumed at this stage that the main infrastructure elements are in place i.e. Kubernates with a single cluster and one instance of a Blockchain Platform Service. A typical example, as seen in the IBM cloud account, is shown below.

![IBM Resource List](https://github.com/kieran82/images/blob/master/IBM-Resource-list.png)

* Certificate Authority Verifish CA admin adminpw accept defaults

## Add Certificate Authority

As an example, use `Verifish CA` as the display name of the certificate authority. Then, as is common with the IBM tutorials, use `admin` and `adminpw` as the ID and password respectively. Wait until the little green box shows on the top right corner of the Verifish CA. Refresh the screen if it does not happen within a minute. Once ready, click on the box to open the CA settings. The first task is to associate an identity. Use the same credentials as before. After that, the page is ready to register new users.

Click on `Register user` and add the following
* Enroll ID _vfadmin_ _vfadminpw_, accept the defaults and then register the user.
Next create a peer user
* Enroll ID _vfpeer_ _vfpeerpw_, accept the defaults and then register the user. 

## Add Membership Service Provider (MSP)
Go to the Organisations tab on the left panel and click to enter. 
* Enter MSP Display name `Verifish MSP` and `vfmsp`, as the MSP ID..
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


