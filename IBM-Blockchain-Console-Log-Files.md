# Accessing IBM Log Files

A more detailed explanation can be found [here](https://marineapps.sharepoint.com/:b:/s/Verifish/EfkNWx2kXTVMkxXSQQadtogBad1_m0Ibr-185HMbhGYGeA?e=JKeMq6). The document at the end of the link describes how to ensure that the fundamental elements of the Blockchain Platform are working correctly,including all of the items to examine. This wiki page describes the actions necessary to access the log files directly from the console.

## Examine Console Settings

When the console is open, go to the settings page which is accessed using the little gear icon on the left of the screen. Click on it and the following screen should appear.

![Settings Page](https://github.com/kieran82/images/blob/master/Logging_initial.png)

Ensure that the Server Logging Level is set to `All`.

## URL to Logs

The logs can be accessed by changing the current Console URL to the following e.g. `https://293c1c9864a04395ba4fab9bd24d3605-optools.euc02.blockchain.cloud.ibm.com/settings` becomes `https://293c1c9864a04395ba4fab9bd24d3605-optools.euc02.blockchain.cloud.ibm.com/api/v1/logs`. These URLs are based on the current ones in use at the time of writing. The following list will be presented in the browser window.

![List of logging links.](https://github.com/kieran82/images/blob/master/Logging_list.png)

Clicking on the athena.log link will open up the log for the Console. It shows the items accessed and at what time. However, this log will no help when it comes to chaincode installation or instantiation issues.