# Using Multiple Contracts

A single channel may contain multiple contracts. The need for multiple contracts may be depend on how best to model different business objects. The other blockchain projects in this repository all focus on using a single contract e.g. stock, orders, etc. With the multiContract project, the current code patterns have been revised so that the same code can be used for different contracts. Up till now, all test code has followed the same pattern when writing or reading to the blockchain e.g. CRUD methods and a get transaction history method.

## network.js

In projects where a single contract was accessed, the network.js file provided the entry point from the client code to the smart contract. There were many hard coded values in this file which made it very specific to the contract that it used. The methods in this file have been given more parameters which makes the code within generic and adaptable for use with any contract.

**Configuration**
The wallet path has now been moved to the config.json file, which means that there will no longer be a need to modify the hard coded path when switching between the local fabric and the IBM Platform. The blockchain channel name is also a configurable item and will now substitute the hard code value of "mychannel".

### getWallet Function

The only modification done here was to use the configuration value for the wallet path rather than hard coding it, which would always have to be changed when switching from local to remote access.

### Function Modifications

Where previously values such as the contract name and the contract function were hard coded, they are now substituted by parameter values. The following is an example of a network.js function dedicated to reading the `rawmaterials` contract. It is followed by the revised method that uses parameters instead.

`exports.readRawMaterial = async (batchId) \=> {

   try {

    const wallet = getWallet();
    const exists = await wallet.exists(userName);

    console.log('This is the batch ID ${batchId}');

    if (!exists) {
      console.log('An identity for the user ${userName} does not exist in the wallet');
      return;
    }

    // Get the contract from the network.
    const gateway = new Gateway();
    await gateway.connect(ccp, { wallet, identity: userName, discovery: gatewayDiscovery });
    const network = await gateway.getNetwork('mychannel');
    const contract = network.getContract('rawmaterials');

    // Submit the specified transaction.
    const result = await contract.evaluateTransaction('readRawmaterial', batchId);
    console.log('Transaction has been submitted:\n ${'result'}');

    // Disconnect from the gateway.
    await gateway.disconnect();

    return result;

  } catch (error) {
    console.error('Failed to evaluate transaction: ${error}');
  }
}`

The more generic version looks like this.

`exports.readKeyValue = async (contractName, func, keyID,) => {

  try {

    const wallet = getWallet();
    const exists = await wallet.exists(userName);

    console.log('This is the Key ID ${keyID}');

    if (!exists) {
      console.log('An identity for the user ${userName} does not exist in the wallet');
      return;
    }

    // Get the contract from the network.
    const gateway = new Gateway();
    await gateway.connect(ccp, { wallet, identity: userName, discovery: gatewayDiscovery });
    const network = await gateway.getNetwork(theChannel);
    const contract = network.getContract(contractName);

    // Submit the specified transaction.
    const result = await contract.evaluateTransaction(func, keyID);
    console.log('Transaction has been submitted:\n ${result}');

    // Disconnect from the gateway.
    await gateway.disconnect();

    return result;

  } catch (error) {
    console.error('Failed to evaluate transaction: ${error}');
  }
}`

The function above is called using the following syntax.

`network.readKeyValue('rawmaterials', 'readRawmaterial', rawMaterial.batchId);`

Thus the function can read any contract just by providing the contract name and the contract function to call.