# Installation 

## For Artists

Download the latest version of the repository from [HERE](https://github.com/fabiangeisler/fg-tools/releases) and unzip it into:

  **Documents/USER/maya/MAYA_VERSION/modules** 

If the folder does not exist just create it. 
When you're done the directory should look like this:

  **Documents/USER/maya/MAYA_VERSION/modules/FG-Tools/FG-Tools.mod**

When you start Maya now you should have the "FG-Tools" menu. 


## For Developers and Pipeliners

The scripts are packed as a Maya Module and it should be pretty straightforward to distribute these tools to a variety of artists. The most obvious one would be to add the FG-Tools install directory to the **MAYA_MODULE_PATH**. 

If you only want to use the scripts and not the extra menu you can just get rid of the "usersetup.py" in the FG-Tools folder.

Also the scripts can be run in batchmode.