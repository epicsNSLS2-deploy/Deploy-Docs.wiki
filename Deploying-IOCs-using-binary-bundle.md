[Return](https://github.com/epicsNSLS2-deploy/Deploy-Docs/wiki)

# Deploying IOCs using the binary bundle

### Intro

There are two approaches to deploying IOCs using the new binary bundle system. The first, is to download the bundles from the [website](https://epics.nsls2.bnl.gov/bundle/). This will download a pre-packaged tarball to your local machine which can be unpacked using:
```
tar -xvzf TARBALL.tgz
```
on linux, or using 7zip on windows.

Alternatively, you may point your IOC to a set of already unpacked binaries located on a central NFS server linked to each IOC server. These binaries are located under `/ad-nfs/epics/prod`, followed by the selected operating system, and then a binary distribution version. The directory titled `production` will be updated periodically to new binaries representing the newest version of areaDetector and ADCore. Other directories with release numbers will be kept static for those users who wish to utilize a constant version.

Each unpacked binary has a `README.txt` file detailing the included modules and their versions.

### Deploying new IOCs using binary tarballs

#### Step 1 - Setup
Once you have chosen an ADCore version and have unpacked a bundle tarball downloaded from the website, or selected an NFS binary distribution, the simplest way to get started deploying new IOCs is to use the [initIOC](https://github.com/epicsNSLS2-deploy/initIOC) script, which should be downloaded onto the server on which the new IOCs will be deployed. `initIOC` requires python3 and git to run, so make sure that you have these installed on your system. You may check this with:
```
python3 --version
git --version
```
If the version number is displayed then they are installed.

**NOTE - On windows, python3 may be placed into the system path as python. In this case running `python --version` should be run instead of `python3 --version`**

If you see an error message stating that python or git were not found, you must install them and place them in the system path. On linux this can be done with:
```
sudo apt install python3-dev git
```
On windows download these modules from their respective websites: [python](https://www.python.org/downloads/) and [git](https://git-scm.com/downloads). Make sure to check the option to add each module to the system path.

#### Step 2 - Download and configure `initIOC`
Once the dependencies are installed, you may download `initIOC` onto the target IOC server with:
```
git clone https://github.com/epicsNSLS2-deploy/initIOC
```
Then enter the script directory:
```
cd initIOC
```
The next step is to open the `CONFIGURE` file in this directory with whichever editor you prefer, and to edit all options to suit your IOC deployment. Below is a detailed explanation of what each option refers to and how to use them.

Option | Description
---------|--------
IOC_DIR | Set this to the target location for iocs on the server. Usually `/epics/iocs`. Note that this location can often provide limited write permissions. If this is the case, running the script with `sudo` will give the ability to deploy an IOC, but may require a change of ownership afterwords.
TOP_BINARY_DIR | Location of unpacked binary tarball. You may point this to the locally unpacked binaries downloaded from the website, or the location of an nfs distribution. You may also point this to a set of locally compiled sources.
BINARIES_FLAT | Toggle that tells the script whether base and support are separated or if support modules are in the same directory as base (ex. base, asyn, areaDetector are in the same dir vs. base and support are in same dir and asyn, areaDetector are inside support). If using a prebuilt bundle, this will most likely need to be set to `YES`. If pointing at compiled sources, this should be set to `NO`. 
ENGINEER | The engineer deploying the IOC. Simply set this to your name and phone extention/email if applicable
PREFIX | IOC PV Prefix for the camera. - Note that this is not the full PV prefix. This option will simply be the start of each PV Prefix. The script will attempt to autoassign a unique portion of the prefix into the form PREFIX{CAMERATYPE-Cam:#}, where PREFIX is this option, CAMERATYPE is taken from the IOC type, and # is a unique identifier that counts up from 1 and goes up by one for each camera deployed.
HOSTNAME | Hostname of server on which the IOC is located
CA_ADDRESS | The channel access address list IP

#### Step 3 - Add IOCs to `initIOC` deployment
Once all of these options have been updated, you must define which IOCs you wish to actually deploy. This is done in the table also located in the `CONFIGURE` file:
```
# IOC Type    IOC Name      AsynPort      IOC Port     Cam Connection
#-------------------------------------------------------------------
ADUVC         cam-uvc        UVC1           4000          25344
ADProsilica   cam-ps1        PS1            4001       EX.AM.PLE.IP
ADAndor3      cam-andor3     AD3            4002       /exam/ple/path
```
For each IOC you wish to deploy, add a line to the table filling out all of the pertinent information. Each item is described below:

Parameter | Description
--------|------------------
IOC Type | Should be the same as its areaDetector repository name. `ADProsilica`, `ADPointGrey` etc. Note that `AD` must be at the start of this parameter
IOC Name | Name of the IOC to be deployed. Usually `cam-` followed by a camera type and number. ex `cam-uvc1`
Asyn Port | Name of the asyn port to which the NDArrays from the driver will be piped. Usually an all-caps shorthand of the driver name followed by a number ex. PS1 for Prosilica cameras.
IOC Port | The telnet port that the IOC will run on when started by procServer. Make sure to not set this to an existing IOC port - use `manage-iocs report` to see the existing IOC ports in use.
Cam Connection | A general parameter for whatever connection format the camera uses. Can be serial number, config path, IP etc. `initIOCs` will attempt to use this parameter to set up the connection for the camera. For some driver types it is able to do this and the IOC will start without any further input from the deployer, while some more complex IOCs will still require some user input.

#### Step 5 - Run the Script
Once the `CONFIGURE` file has been edited with whatever options you wish for your IOC deployment, simply run the script with
```
./initIOCs.py
```
on Linux, or
```
python initIOCs.py
```
on Windows to initialize the IOCs. Note that the `initIOC` script depends on [ioc-template](https://github.com/epicsNSLS2-deploy/ioc-template), and thus has a limited set of supported detector IOCs:
* ADAndor3
* ADLambda
* ADUVC
* ADProsilica
* ADPilatus
* ADPerkinElmer
* ADMerlin
* ADSpinnaker
* ADPointGrey
* ADSimDetector

After running `initIOC`, each IOC defined will have been cloned to the specified IOC directory, and initial configuration would have been performed. The `st.cmd` file will contain a call to running the ioc binary, and the `unique.cmd` file will contain all of the parameters that may require editing. The envPaths included with these generated IOCs are all dependent on the definition of `$SUPPORT_DIR` in the `unique.cmd` file, which should simplify re-pointing to newer versions.

[Further details on running initIOC](https://github.com/epicsNSLS2-deploy/Deploy-Docs/wiki/Using-initIOC)

Once all tweaks have been made, the IOC should be able to start with:
```
./st.cmd
```
on Linux or simply
```
st.cmd
```
on Windows.

### Dependancies

Depending on their contents, it is possible that there are additional external dependencies required to run IOCs from the binary distributions (Generally only on Linux). To fix a missing library error, you may simply run  the `dependencyInstall.sh` script from the IOC server. This script is available on the binary NFS at `/ad-nfs/epics/prod/dependencyInstall.sh`

If you run into an error along the lines of 
```
libflycapture.so was not found
```
when attempting to run the IOC, start by running the dependency script as described above. If the error persists, it is most likely that the vendor library SDK needs to be placed into the system library path. These libraries are also located on the NFS server in `/ad-nfs/epics/prod/$OS/$VERSION/areaDetector/$DRIVER/lib/linux-x86_64`, with $OS representing the Debian version, VERSION representing the binary bundle version, and DRIVER representing the IOC type, ex. `ADProsilica`. Once you locate the missing file, you must add its location to the library search path. To do this, you may either set the `LD_LIBRARY_PATH` environment variable to the location of the missing file:
```
export LD_LIBRARY_PATH=$PATH_TO_MISSING_FILE:$LD_LIBRARY_PATH
```
Alternatively - the recommended solution is to copy the missing vendor libraries into a location on the local machine - typically /usr/local/lib, and adding that location to the `/etc/ld.so.conf.d/` directory. Create a file with:
```
sudo touch /etc/ld.so.conf.d/ioc.conf
```
open the file with whichever editor you prefer and type in the location of the copied vendor libraries. Then run
```
sudo ldconfig
```
to refresh the library path. Note that the `/usr/local/lib` location is generally already added in the `libc.conf` file. At this point your IOC should be able to find the missing binaries.

### Updating existing IOCs to the new binary distribution format

In order to update existing IOCs to the new binary format, it should be enough to re-point their executable call and envPaths to point to the selected binary location. This process can be automated for iocs for post areaDetector 2-0 drivers with the [updateIOC](https://github.com/epicsNSLS2-deploy/updateIOC) script. This program will re-point the binary and envPaths as required for every ioc starting with a certain prefix in the `iocs` directory (usually `cam-`).

Usage details are available with the README file on the script's [github page](https://github.com/epicsNSLS2-deploy/updateIOC).

If not using updateIOC, follow the steps below to update IOCs:
1. Locate the call to run the binary - usually located in st.cmd. On linux this will most likely start with `#!`, and the executable generally has `App` at the end of its name.
2. Repoint this binary path to the same executable in the binary distribution. This will require you to edit the start of the path up to the driver name, as the section such as `ADProsilica/iocs/prosilicaIOC/bin/linux-x86_64/prosilicaApp` will most likely remain constant.
3. Open the envPaths, and make sure that they are pointing to the new binaries as well. It is easiest to set a new variable ex. `epicsEnvSet("AD_BINARY_LOCATION", "/ad-nfs/epics/prod/Deb7/R3-6")` and repoint the envPaths using this variable and relative paths. This will simplify updating the IOC again in the future.
4. Next, edit the `st.cmd` file to account for any special IOC-specific configurations that may no longer be found due to the edited envPaths. Most often this will be the commonPlugins.cmd file or the auto_settings.req file. The simplest solution is to copy these into the IOC directory and add them with `< commonPlugins.cmd` for example, or alternatively add another variable to the envPaths.
5. The IOC should now be ready to be run again!