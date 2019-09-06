# Fabric Gateways
Fabric Gateways provide a view and access to the local channel or the remote one on the IBM Platform. All of the contracts can be viewed under mychannel, which is the name given to the local channel. The following screen shot shows the breakdown of the stock contract into the individual public functions.

![Fabric Gateway](https://github.com/kieran82/images/blob/master/fabric_gateways.png)
## Channels
There is only one default channel available on local fabric which is called mychannel. Beneath this is the hierarchy of individual contracts and available public functions. If the contract code has been installed, it is more than likely that the initLedger function has been called. If you wish to perform a test here, the easiest function to use is the <contract>Exists function, which is stockExists in the screen above. This function takes a single primitive string value which is the ID for the key value pairs created by initLedger. Look at the code in stock-contract.js to find a value to use. Alternatively, use a rubbish value to return a false, then use a correct value in the expectation that the return value will be true.

The following screen shot shows the menu options available after right clicking the function. Most reading functions can use the evaluate transaction, whereas functions that write to the ledger will submit a transaction.

![Evaluate Transaction](https://github.com/kieran82/images/blob/master/eval_stock_exists.png)

After clicking the Evaluate Transaction menu option, a small window will appear at the top of the screen ready to accept a function parameter variable. Within the square brackets, type `["101"]`, accept other defaults and hit Enter.  The following should appear in the OUTPUT window.

`[6/9/2019 08:09:00] [INFO] connect`

`[6/9/2019 08:09:34] [SUCCESS] Connecting to local_fabric`

`[6/9/2019 08:59:27] [INFO] evaluateTransaction`

`[6/9/2019 08:59:37] [INFO] evaluating transaction stockExists with args 101`

`[6/9/2019 08:59:37] [SUCCESS] Returned value from stockExists: true`



