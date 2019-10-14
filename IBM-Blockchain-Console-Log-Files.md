# Accessing IBM Log Files

A more detailed explanation can be found [here](https://marineapps.sharepoint.com/:b:/s/Verifish/EfkNWx2kXTVMkxXSQQadtogBad1_m0Ibr-185HMbhGYGeA?e=JKeMq6). The document at the end of the link describes how to ensure that the fundamental elements of the Blockchain Platform are working correctly. This wiki page is similar in substance and is replicated on the wiki for convenience and to be accessible from other wiki pages.

## Examine Console Settings

When the console is open, go to the settings page which is accessed using the little gear icon on the left of the screen. Click on it and the following screen should appear.

![Settings Page](https://github.com/kieran82/images/blob/master/Logging_initial.png)

Ensure that the Server Logging Level is set to `All`.

## URL to Console Logs

The logs for console activity can be accessed by changing the current Console URL to the following e.g. `https://293c1c9864a04395ba4fab9bd24d3605-optools.euc02.blockchain.cloud.ibm.com/settings` becomes `https://293c1c9864a04395ba4fab9bd24d3605-optools.euc02.blockchain.cloud.ibm.com/api/v1/logs`. These URLs are based on the current ones in use at the time of writing. The following list will be presented in the browser window.

![List of logging links.](https://github.com/kieran82/images/blob/master/Logging_list.png)

Clicking on the athena.log link will open up the log for the Console. It shows the items accessed and at what time. However, this log will not help when it comes to chaincode installation or instantiation issues.

## Kubernates Log files.

The first step is to gain access to the Dashboard on the IBM Blockchain Platform by using the following [link](https://cloud.ibm.com/login). If the Dashboard is not presented automatically, click on the hamburger link on the top left to bring up the following menu. Then click on the Dashboard link.

![Menu Selection](https://github.com/kieran82/images/blob/master/Dashboard_link.png)

In the section identified as `Resource summary`, click on the `Clusters` link. The following window will be displayed.

![Resource List](https://github.com/kieran82/images/blob/master/Dashboard_resource_list.png)

Click on the `mycluster` link and the following window will be displayed.

![IBM Cluster](https://github.com/kieran82/images/blob/master/Mycluster.png)

Click on the `Kubernates dashboard` button on the top right of the screen. The following screen will appear.

![Kubernates Dashboard](https://github.com/kieran82/images/blob/master/Kubernates_dashboard.png)

Change from the default namespace by clicking on the dropdown list in the Namespace section. Select `n29a8bc` from the drop down list.

![Namespace selection](https://github.com/kieran82/images/blob/master/kube_namespace_selection.png)

This number is found throughout the Verifish blockchain platform. It forms part of the URL to all of the components e.g. _https://n29a8bc-peerorg1-..._ is part of the grpc command to Peer1. Other occurrences of this namespace may be found in the JSON profile files used to connect local code to the IBM Blockchain Platform.

In the `Workloads` section, click on `Pods`. The following will be displayed.

![Kubernates Pods](https://github.com/kieran82/images/blob/master/Kubernates_Pods.png)

As an example, click on the link containing `peerorg1`. This will lead to a screen similar to the following.

![Peer1 Pod](https://github.com/kieran82/images/blob/master/Kubernates_peer1.png)

Next click on the Logs link at the top of the page. This will lead to a screen similar to the following.

![Kubernates Peer1 logs](https://github.com/kieran82/images/blob/master/Kubernates_peer1_logs.png)

This window provides many options and facilities to download the files, change the refresh rate, etc. To view logs for chaincode, select `Logs from fluentd`. If all else appears to be working, this should be the first place to look when trying to identify coding issues.


