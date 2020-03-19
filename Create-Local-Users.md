# Create User for Local fabric

The local fabric instance comes with a ready made admin user. In the examples used in the **bc** repository, there is a common user called sdsd. Once this user has been created to work against the current fabric instance, the folder containing the certs can be copied to other projects, thereby allowing the same user access to the different contracts. If the fabric instance is "**torn down**", the user credentials will be invalid for all of the projects, therefore the following procedure will have to be repeated. The new credentials should be copied to the local_fabric_wallet in the VS Code project.

## Create User1 \@org1.example.com

If the local fabric instance is running, open the IBM extension and navigate to the following area, as shown below.

![Create a new user](https://github.com/kieran82/images/blob/master/fabric_create_user.png)

Right click on the line highlighted in blue - ca.org1.example.com - and select `Create identity (register and enroll)`. Enter the name of the user into the dialog box that drops down from the top of the VS Code window and then press return.

![User name dialog](https://github.com/kieran82/images/blob/master/fabric_user_creation_dialog.png)

![Add a test user](https://github.com/kieran82/images/blob/master/fabric_add_test_user.png)

Accept the other defaults provided by the dialog box by pressing return each time. After the process has finished, the new user can be found in `$HOME/.fabric-vscode/wallets/local_fabric_wallet`, as shown in the following screen shot.

![Local fabric wallet](https://github.com/kieran82/images/blob/master/fabric_local_fabric_wallet.png)

# Create User for Remote Access

Currently registered users on the IBM Platform can be viewed by opening the Org1 CA node, as shown below.
![Registered users](https://github.com/kieran82/images/blob/master/IBM_Registered_users.png)

To create a new user, click on the Register user button situated over the current list of users. You will be presented with the following screen. Ensure that the user type is **client**.

![User registration step 1](https://github.com/kieran82/images/blob/master/IBM_register_user_step_1.png)

click on Next at the bottom of the screen to continue.

Click on the Add attribute button and the following screen will be displayed.

![Register user step 2](https://github.com/kieran82/images/blob/master/IBM_register_user_step_2.png)

The latest version of the IBM Console does not allow the 'hf' prefix as shown above. It does accept `Registrar.Roles = *` though.

Having this user in place will allow the enrollAdmin.js program to download the security credentials for this user and will place them in the wallet folder. Once the admin user is present, the user User1@org1.example.com can now be created by running the registerUser.js program. This user will also be added to the wallet folder.

As both users will now be registered, to them on other projects, simply copy the two folders from the wallet folder in the current project into any new project that requires them.

