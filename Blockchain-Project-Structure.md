# Blockchain Project Structure Explained
VS Code opens software projects based on which folder has been opened. For example, the bc repository contains five separate blockchain projects. If you want to modify them all at once, the open the bc folder in VS Code and all of the other projects will be available for modification within the environment. Generally, you would only work on one at a time, so therefore it is wiser to open either of the sub-folders e.g. stock,orders, etc. 
**Note:** If packaging a smart project, you must close the current environment and only open the lib folder. This will ensure that only the contract code is packaged.

## The Stock Blockchain Project
The projects used in the bc repository are the culmination of learnings from IBM tutorials and other sources. The projects follow a familiar pattern that provides CRUD functions as well as a function that provides all history of change for a give key value pair. Each project contains two main folders
1. **lib** - for the smart contract to be used in hyperledger fabric. _lib_ must have its own package.json file so that the contents of the folder can be packaged into a .cds file. At this point in time, only the stock contract works in this manner.
1. **server** - client code for accessing and testing the smart contract

## Prerequisites
At the moment, only Node.Js versions > 8 and < 9 support Hyperledger Fabric. Using any other version will not work because the core hyperledger 'fabric' modules will not be downloaded into the node_modules folder.

