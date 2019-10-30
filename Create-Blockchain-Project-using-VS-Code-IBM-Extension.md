# Create a Blockchain Project

**Note:**
Ensure the Node version 8 is the current default. The project creation may not complete correctly if the wrong version is used. Only version 8 contains the Fabric specific modules which are found in the node_modules folder.

First, create a holding folder where all of the project artefacts can be stored. Open VS Code and close any existing projects if they are opened automatically. The current blockchain development area is under an umbrella folder called `bc`. For current and experiment blockchain work, create a new folder - `batchFeed` - under bc as shown in the following screen shot. Then use the `File` menu to open that folder. That is where the new blockchain project will be stored.

## IBM Extension - Create a Project

At this point, it is assumed that the IBM Blockchain Platform extension has been installed and is currently running in VS Code. The key combination of SHIFT+CTRL+P will bring up the drop down list of extension commands at the top of the screen. If no IBM commands are currently on display, start typing IBM and the related commands will appear at the top of the list. Choose `IBM Blockchain Platform: Create Smart Contract Project` and hit \<ENTER\>.


![Create a Project Menu Option](https://github.com/kieran82/images/blob/master/VS-create-project.png)

Prior to the creation of the skeleton project, you will be asked to answer some basic questions in the following order.
1. **Programming Language** - Verifish are currently developing in JavaScript, so choose this option.
1. **Asset** - This pertains to the name of the ledger and the type of asset that will be stored. This example project is using `batchFeed`.
1. **Project Location** - Browse to, but not into, the `batchFeed` folder. Highlight the folder name and click on Open.
1. Finally, choose the `Add to Workspace` option.

After a short period of time, the following structure should appear in the Explorer window on the left of the screen.

![New Blockchain Project Structure](https://github.com/kieran82/images/blob/master/VS-new-project-structure.png)

Expand the lib folder and you will see that the basic contract for the asset was created automatically.

![Basic Contract code](https://github.com/kieran82/images/blob/master/VS-contract-code.png)

## Check Your Project

An easy way to see if your project is fully functional is to try and run the test program found in the `test` folder. Open the test program that was created by the IBM Blockchain extension. Click on the `Run Test` attribute as shown next.

![Run a test](https://github.com/kieran82/images/blob/master/VS-code-test-program.png)

If the project was created and installed correctly, output similar to the following will be displayed in the terminal window at the bottom of the screen.

![Test Run Results](https://github.com/kieran82/images/blob/master/VS-code-test.png)