Welcome developers

To make sure that the program can interact with your device pins please do the [Setting up the device Wiki page](https://github.com/CyBear-Jinni/CBJ_Smart-Device/wiki/Setting-up-the-device), if you want to run the code without pin iteration you can continue without that part.


In the terminal do the following

1. Clone the project and enter it

`git clone https://github.com/CyBear-Jinni/CBJ_Smart-Device.git`

`cd CBJ_Smart-Device`

2. Install zip, Run the scripts to download dartsdk zip for your CPU architecture, extract it, and delete the zip

`sudo apt install zip`

`./scripts/bashScripts/dartSdkDownload.sh`

`unzip dartsdk-*.zip`

`rm dartsdk-*.zip`

2. (2.5) If you want that the code to interact with you device pins you need to run the `compileAllCFiles.sh` script with that command (check that your device is supported, if not the program will not interact with your device pins when running)

`./scripts/bashScripts/compileAllCFiles.sh`

4. Get all the dependency's of the software run this commands

`cd SmartDeviceDart`

`../dart-sdk/bin/pub get --no-precompile`

`cd ..`


5. Now that everything is ready all that is left to do is run our software

`sudo dart-sdk/bin/dart SmartDeviceDart/bin/main.dart .`
