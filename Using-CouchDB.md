# CouchDB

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

