# CouchDB

1. [Queries](https://github.com/kieran82/bc/wiki/Using-CouchDB/_edit#database-queries)
1. [Install index with Smart Contract](https://github.com/kieran82/bc/wiki/Using-CouchDB/_edit#installing-indexes)
1. [Create Index using cURL](https://github.com/kieran82/bc/wiki/Using-CouchDB/_edit#create-index-using-curl)

CouchDB is the default database for storing the world state of the blockchain. In Hyperledger Fabric, all transactions are stored in blockchain, but the most recent versions are also stored in a NoSQL database called CouchDB. This arrangement means that any current data can be retrieved much quicker by searching CouchDB rather than using the blockchain file. Updates to existing records are also overwritten with the latest version so that the world state is always available from this source.

## Accessing CouchDB

There is an inbuilt web interface built into CouchDB which can be accessed using the following URL **`http://localhost:17055/_utils`**. Port 17055 is provided by the local docker container hosting CouchDB. The CouchDB default port is usually 5984, but as the database is running within a docker container, port 17055 is used instead. The aforementioned port 17055 is available only when the CouchDB database that is provided as part of the IBM local fabric is used. The definition for this container can be found under the /home/$HOME/.fabric-vscode/runtime folder in docker-compose.yml. The following is an extract from this file showing the port mapping.

`    ports:
      - 17055:5984`

## Using Web Interface

**Note:** Ensure that local fabric is running before trying to view databases in a browser.

After navigating to the URL shown in the previous section, the following page should appear on your browser.

![Opening Screen](https://github.com/kieran82/images/blob/master/CouchDB_opening_screen.png)

Clicking on a database link brings up a more detailed view of the records and the available operations that may be performed on the current database.

![CouchDB Database detail](https://github.com/kieran82/images/blob/master/CouchDB-data-view.png)

### Database Queries

It is possible to test queries by using the `Run a Query with Mango` menu option. The following is an example of a basic test query.

![Mango Query](https://github.com/kieran82/images/blob/master/Couchdb-query.png)

### Installing Indexes

Indexes may be created using the Mango Query option, which will be fine for local development and testing. However, there is no direct access to a web UI on the IBM site, so indexes cannot be installed this way. First use the local CouchDB to test the index creation JSON string and ensure that the correct results and order appear after a running a query. To test an alternative method of installation, remove the working query from CouchDB and go to the project in VS Code.

**Note:**
The following method is the only way to install an index on the IBM CouchDB.

Open the `lib` folder, or whichever folder contains the smart contract code and add the following folder structure

`META-INF/statedb/couchdb/indexes`

Within this folder place the JSON files that describe the indexes. The following is an example of a typical index file.

`{
  "index": {
    "fields": [
      "sourceBatchId"
    ]
  },
  "ddoc": "indexBatchIdoc",
  "name": "indexBatchId",
  "type": "json"
}`

Before creating a new Smart Contract Package, test the file by copying the text into the index creation text box, as shown next.

![Index Creation](https://github.com/kieran82/images/blob/master/CouchDB_index_screen.png)

Create the index and test it again. Ensure the results are in the correct order e.g. ascending is the default. Remove the index again and run the same test query. The results will be displayed in a different order, probably in the order of creation.

Back at VS Code, create a new Smart Contract Package and upgrade the existing version in the local blockchain instance. Return to CouchDB and check the indexes by opening the `manage indexes` screen. The new index should be present. An example is shown next.

![Index List](https://github.com/kieran82/images/blob/master/CouchDB-index-list.png)

Test the index using Node.js contract testing code. Perform the same queries using the Mango query runner window. The results and ordering should be the same for each test.

### Create Index using cURL

If you want to create an index in CouchDB without going through the web interface, it is possible to do it by using an HTTP POST. The following is an example of a curl command to do this.

`curl -H "Content-Type: application/json" \
--request POST \
--data '{  "index": { "fields": ["BatchId"] },  "ddoc": "indexBatchIdoc",  "name": "indexBatchId",  "type": "json"}' \
http://localhost:17055/mychannel_batchfeed/_index`

After running the command, the ouput below was received in the terminal session.

`> http://localhost:17055/mychannel_batchfeed/_index
{"result":"created","id":"_design/indexBatchIdoc","name":"indexBatchId"}`

The index was subsequently verified in the CouchDB web interface, as shown below. 

![CouchDB New Index](https://github.com/kieran82/images/blob/master/CouchDB-new-index.png)

A new index design document was also created.

![CouchDB Index Design Document](https://github.com/kieran82/images/blob/master/CouchDB-designdoc.png)

**Note:**
The first query on the BatchId was slow, probably because the index was being built. Subsequent searches were as fast as those that used the document ID, e.g. using  "_id" as the search term.

