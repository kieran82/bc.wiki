### Create MSP Definition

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