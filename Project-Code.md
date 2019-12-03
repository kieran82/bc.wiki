# Examining Project Code

**Note:** These code snippets are out of date, so refer to the example projects in the `bc` repository to see the latest usage.

The project code works at a very simple level in that it makes use of the fabric libraries and APIs to modify and connect with a blockchain instance. The chaincode has very little logic in it other than the ability to perform CRUD operations.

There are other code files around that have been inherited from IBM tutorials. These are explained here.

## Code example
The contract, or chaincode, is contained in stock-contract.js in the lib folder. One of its most basic functions is the one that checks for the existence of a key. It is written as follows

`    async stockExists(ctx, stockId) {`

`        const buffer = await ctx.stub.getState(stockId);`

`        return (!!buffer && buffer.length > 0);`

`    }`

The call to this function is made from network.js which is in the server folder.

`exports.stockExists = async (stockId) => {`

`  try {`

`    const wallet = getWallet();`

`    const exists = await wallet.exists(userName);`

`    console.log(`This is the stock ID ${stockId}`);`

`    if (!exists) {`

`      console.log(`An identity for the user ${userName} does not exist in the wallet`);`

`      return;`

`    }`


`    // Get the contract from the network.`

`    const gateway = new Gateway();`

`    await gateway.connect(ccp, { wallet, identity: userName, discovery: gatewayDiscovery });`

`    const network = await gateway.getNetwork('mychannel');`

`    const contract = network.getContract('stock');`


`    // Submit the specified transaction.`

`    const retVal = await contract.submitTransaction('stockExists', stockId);`

`    console.log(`Return value is ${retVal}`);`


`    // Disconnect from the gateway.`

`    await gateway.disconnect();`


`  } catch (error) {`

`    console.error(`Failed to submit Stock transaction: ${error}`);`

`  }`

`}`

Getting the values from the wallet is a repeatable operation so the code for that is held in the getWallet function. Many of the values used are obtained from the config.json file which is accessed at the top of the program. One of the items that needs to be changed when running the code is the path to the wallet. If it is running against local fabric, then the folder needs to be changed to local_fabric_wallet, otherwise it should point to the wallet folder.

The basic steps used are as follows:
1. Get the path to the wallet so that a new FileSystemWallet object can be created.
1. Use the FileSystemWallet object to verify that the user has credentials to access the blockchain.
1. Create a Gateway object using the path to the profile.json file as an input.
1. Provide the username found in the config and get the gateway details from the config file. Use these to try and connect to the blockchain instance.
1. Once the Gateway object has been created, use it to connect to the channel containing the smart contract.
1. Get an instance of the contract code. This will allow you to make the calls using the functions in stock-contract.js
1. Make a call by using `const retVal = await contract.submitTransaction('stockExists', stockId);`. The function being used is passed in as a string parameter and the key value to search on is the second parameter. The code is forced to wait for the reply by using the await construct.
1. After the code is finished, it disconnects from the blockchain instance.

