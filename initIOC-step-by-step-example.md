[Return](https://github.com/epicsNSLS2-deploy/Deploy-Docs/wiki)

# Step by Step example for using `initIOC`

On this page I will go step by step deploying several IOCs using the `initIOC` script and will attach the output. Follow these steps when using `initIOC`.

### Step 0 - `initIOC` dependancies

We start by installing the dependencies for the script.
```
sudo apt install python3-dev git
```
I test the installation:
```
jwlodek@HP-Z6-G4-Workstation:~$ git --version
git version 2.17.1
jwlodek@HP-Z6-G4-Workstation:~$ python3 --version
Python 3.6.8
```
both modules are installed and in the system path.

### Step 1 - Download/Locate binary bundle

Next we must locate a binary bundle to use. We can download one from the [website](), or we can point to one on the nfs, which is mounted on each IOC server at `/ad-nfs/epics/prod`. For this example I will be using an Ubuntu18 machine, and I have downloaded an Ubuntu18.04 binary bundle into `/ad-nfs/epics/prod/Ubuntu18`.

```
jwlodek@HP-Z6-G4-Workstation:/ad-nfs/epics/prod/Ubuntu18$ wget -q https://epics.nsls2.bnl.gov/bundle/ubuntu/NSLS2_Pack_AD_3.6_Ubuntu_18.04.2_LTS_2019-06-07.tgz
jwlodek@HP-Z6-G4-Workstation:/ad-nfs/epics/prod/Ubuntu18$ ls
NSLS2_Pack_AD_3.6_Ubuntu_18.04.2_LTS_2019-06-07.tgz
jwlodek@HP-Z6-G4-Workstation:/ad-nfs/epics/prod/Ubuntu18$ tar -xzf NSLS2_Pack_AD_3.6_Ubuntu_18.04.2_LTS_2019-06-07.tgz 
jwlodek@HP-Z6-G4-Workstation:/ad-nfs/epics/prod/Ubuntu18$ ls
areaDetector  calc                                                 README.txt
asyn          generateEnvPaths.sh                                  seq
autosave      iocStats                                             sscan
base          modbus
busy          NSLS2_Pack_AD_3.6_Ubuntu_18.04.2_LTS_2019-06-07.tgz
jwlodek@HP-Z6-G4-Workstation:/ad-nfs/epics/prod/Ubuntu18$ 
```
Note that if your are using a bundle from the NFS server, you do not need to download and unpack it, you just need to identify a release version that suits your needs that is already unpacked on the server. 
```
jwlodek@HP-Z6-G4-Workstation:/ad-nfs/epics/prod/Ubuntu18$ more README.txt 
NSLS2_Pack_AD_3.6_Ubuntu_18.04.2_LTS_2019-06-07.tgz

Versions used in this deployment
[folder name] : [git tag]

base : R7.0.2.2
modbus : R2-10-1
ADProsilica : R2-5
ADSimDetector : R2-9
ADPluginBar : R2-1
ADCompVision : R1-1-18-g02b0110
ADPluginEdge : R1-2-12-geff0f71
ADUVC : R1-1
ADAndor3 : R2-2-11-gb5a0d98
ADPilatus : R2-7
ADPluginDmtx : R0-2-1-g15c778b
areaDetector : R3-6
asyn : R4-35
autosave : R5-9
busy : R1-7
calc : R3-7-2
iocStats : 3.1.15
sscan : R2-11-1
seq : R6-0
```
The `README` file tells me what versions and what modules are included in the distribution I selected. The one I am using has `base` R7.0.2.2, `ADSimDetector` R2-9, etc.

### Step 2 - Download `initIOC`

Next we need to download `initIOC`. I will do this in my `~/utils` directory, though you may do it where ever.
```
jwlodek@HP-Z6-G4-Workstation:~/Documents$ git clone https://github.com/epicsNSLS2-deploy/initIOC
Cloning into 'initIOC'...
remote: Enumerating objects: 103, done.
remote: Counting objects: 100% (103/103), done.
remote: Compressing objects: 100% (71/71), done.
remote: Total 103 (delta 55), reused 69 (delta 30), pack-reused 0
Receiving objects: 100% (103/103), 21.57 KiB | 5.39 MiB/s, done.
Resolving deltas: 100% (55/55), done.
jwlodek@HP-Z6-G4-Workstation:~/Documents$ cd initIOC/
jwlodek@HP-Z6-G4-Workstation:~/Documents/initIOC$ ls
CONFIGURE  initIOCs.py  README.md setup.py
```

At this point it may be worthwhile to check which IOC can be deployed from your bundle. This can be done by running `initIOCs.py` with the `-s` flag as follows:
```
./initIOCs.py -s /ad-nfs/epics/prod/Ubuntu18
Searching for driver executables...

Bundle selected: /ad-nfs/epics/prod/Ubuntu18
List of detected driver executables:
+-----------------------------------------------
+ ADUVC            -   /epics/prod/support/areaDetector/ADUVC/iocs/adUVCIOC/bin/linux-x86_64/adUVCApp
+ ADMerlin         -   /epics/prod/support/areaDetector/ADMerlin/iocs/merlinIOC/bin/linux-x86_64/merlinApp
+ ADPointGrey      -   /epics/prod/support/areaDetector/ADPointGrey/iocs/pointGreyIOC/bin/linux-x86_64/pointGreyApp
+ ADURL            -   /epics/prod/support/areaDetector/ADURL/iocs/urlIOC/bin/linux-x86_64/URLDriverApp
+ ADProsilica      -   /epics/prod/support/areaDetector/ADProsilica/iocs/prosilicaIOC/bin/linux-x86_64/prosilicaApp
+ ADAndor3         -   /epics/prod/support/areaDetector/ADAndor3/iocs/andor3IOC/bin/linux-x86_64/andor3App
+ ADPilatus        -   /epics/prod/support/areaDetector/ADPilatus/iocs/pilatusIOC/bin/linux-x86_64/pilatusDetectorApp
+ ADSimDetector    -   /epics/prod/support/areaDetector/ADSimDetector/iocs/simDetectorIOC/bin/linux-x86_64/simDetectorApp

```

### Step 3 - Understand initIOC flags

Before we proceed, it is important you understand the flags allowed for by `initIOC`. To see these, run:
```
./initIOCs.py -h
```
The flags are as follows:

Flag | Description
-----|-------------
-p / --parseconfigure | Add this flag to run from a `CONFIGURE` file
-g / --gui | Add this flag to run from a GUI
-l / --setlibrarypath | Add this flag for `initIOCs` to add a command to set the library path before IOC startup (useful when deploying a static build)
-t / --template | Use a template to generate the IOC instead of collecting files from the bundle. Useful if you wish for a clean IOC (such as for `ADSimDetector`)
-c / --clean | Generate a minimal IOC. This may cause issues with some detectors.
-s BUNDLEPATH / --searchbundle BUNDLEPATH | Search through the bundle located at BUNDLEPATH to see which modules are compiled there
-n NUMBER / --number NUMBER | Set the initial number for the IOC counter. (Used to generate prefixes)

In most cases, you should be fine running with minimal flags, but it is beneficial to know them.

### Step 4 - Choose an execution option

From here, there are three possible ways to utilize `initIOCs.py`:
* A guided process in the command line
* Using a `CONFIGURE` file with pre-written parameters
* Using the GUI

For the first method, jump to Step #4, for the second method, jump to Step #5, and for the third method jump to Step #8.

### Step 4 - Guided CLI Execution

Perform this step if you wish to use the guided CLI IOC setup process.

Simply run the script and follow instructions:
```
./initIOCs.py
```
You will be prompted to enter:
* `IOC location` - IOC output directory (`/epics/iocs`)
* `Binary location` - give the absolute path to the binaries on `ad-nfs`
* `Prefix` - Please enter only the portion of the prefix before the brackets
* `hostname`- Enter the IOC server name
* `Name and Contact Info` - Enter your name and contact info
* `CA subnet IP` - enter the EPICS channel access address IP
* `driver type` - Name of areaDetector driver. Ex. `ADProsilica`
* `IOC name` - Name of the IOC
* `Asyn Port` - Asyn Port for the IOC
* `Telnet Port` - the telnet port used by procserver
* `Connection Parameter` - IP, serial etc.

Once you enter all of these parameters, you should see an IOC generation message.

### Step 5 - Edit Configure File (Only proceed if you skipped Step 4)

Follow This step if you wish to run `initIOCs.py` by parsing  configure file.

Next we must edit the `CONFIGURE` file. Open it using whichever text editor you prefer - I will use nano.
```
nano CONFIGURE
```
First, I set the location for the generated IOCs. For me this will be `/epics/iocs`. Keep in mind that you must have write access to this directory for the script to work, as it will be creating the iocs here.
```
# Top Level IOC directory (Where all your IOCs will be located)
IOC_DIR=/epics/iocs
```
Next, I set the `TOP_BINARY_DIR` variable to the location of my previously unpacked binaries:
```
# Top Level dir containing compiled binaries.
TOP_BINARY_DIR=/ad-nfs/epics/prod/Ubuntu18
```

Next, I set the `PREFIX` Variable to XF:10IDC-BI. Note that I did not include the second portion of the prefix in the brackets - this is autopopulated by the script to ensure each camera gets a unique prefix.
```
# All Camera PVs will be $Prefix{$(IOC Type)-Cam:#}
# Ex: XF:10IDC-BI{UVC-Cam:2}
PREFIX=XF:10IDC-BI
```

Looking toward the bottom of the file, I set the remaining variables for my distribution. Because I am deploying the IOCs on a local machine - my `HOSTNAME` is localhost, though this should be the name of the IOC server they are being deployed on. The `CA_ADDRESS` should be the channel access IP address , and the `ENGINEER` should be the IOC deployer.
```
# User or Engineer responsible for the IOC
ENGINEER=J. Wlodek

# Name of IOC host server (added to config file)
HOSTNAME=localhost

# Channel access address list IP
CA_ADDRESS=127.0.0.255
```

While you have the `CONFIGURE` file open, note the table contained within it that describes which IOCs to deploy. For this example, I will deploy 3 ADSimDetector IOCs, and ADUVC IOC, and 2 ADProsilica IOCs. I will also deploy an ADLambda IOC despite my bundle distribution not having a compiled ADLambda driver, in order to demonstrate the behavior when the script cannot find the executable.

Below is the table after I added all of the information to deploy these IOCs:
```
# IOC Type    IOC Name        Asyn Port      IOC Port      Cam Connection
#-------------------------------------------------------------------------
ADSimDetector  cam-sim1         SIM1           4000              NA
ADSimDetector  cam-sim2         SIM1           4001              NA
ADSimDetector  cam-sim3         SIM1           4002              NA
ADUVC          cam-uvc1         UVC1           4003             25344
ADProsilica    cam-ps1          PS1            4004          EX.AM.PLE.IP
ADProsilica    cam-ps2          PS1            4005          IP.EXA.MPL.E
ADLambda       cam-lambda       LAMBDA1        4006          /exam/ple/path
```
The fully edited `CONFIGURE` file for this example can be seen [here](https://github.com/epicsNSLS2-deploy/Deploy-Docs/blob/master/EXAMPLE_CONFIGURE). Note that `ADSimDetector` does not require a connection parameter, and my test UVC camera uses its product ID of 25344 to connect. For Prosilica Cameras I would enter their IP address for the Cam Connection field, for Point Grey Cameras I would put their serial number etc.

Now that I have set all required options for my deployment, I must still run the script. As I am on Linux, I can do this with `./initIOCs.py -p`
```
jwlodek@HP-Z6-G4-Workstation:~/Documents/initIOC$ ./initIOCs.py 
+----------------------------------------------------------------+
+ initIOCs, Version: v0.0.4                                      +
+ Author: Jakub Wlodek                                           +
+ Copyright (c): Brookhaven National Laboratory 2018-2019        +
+ This software comes with NO warranty!                          +
+----------------------------------------------------------------+

IOC Dir already exits.

-------------------------------------------
Setup process for IOC cam-sim1
-------------------------------------------
IOC template cloned, converting st.cmd
Generating auto_settings.req file for IOC cam-sim1.
Updating unique file based on configuration
Updating config file for procServer connection
Performing cleanup for cam-sim1

-------------------------------------------
Setup process for IOC cam-sim2
-------------------------------------------
IOC template cloned, converting st.cmd
Generating auto_settings.req file for IOC cam-sim2.
Updating unique file based on configuration
Updating config file for procServer connection
Performing cleanup for cam-sim2

-------------------------------------------
Setup process for IOC cam-sim3
-------------------------------------------
IOC template cloned, converting st.cmd
Generating auto_settings.req file for IOC cam-sim3.
Updating unique file based on configuration
Updating config file for procServer connection
Performing cleanup for cam-sim3

-------------------------------------------
Setup process for IOC cam-uvc1
-------------------------------------------
ERROR - IOC with name cam-uvc1 already exists.
-------------------------------------------
Setup process for IOC cam-ps1
-------------------------------------------
IOC template cloned, converting st.cmd
Generating auto_settings.req file for IOC cam-ps1.
Updating unique file based on configuration
Updating config file for procServer connection
Performing cleanup for cam-ps1

-------------------------------------------
Setup process for IOC cam-ps2
-------------------------------------------
IOC template cloned, converting st.cmd
Generating auto_settings.req file for IOC cam-ps2.
Updating unique file based on configuration
Updating config file for procServer connection
Performing cleanup for cam-ps2

-------------------------------------------
Setup process for IOC cam-lambda
-------------------------------------------
IOC template cloned, converting st.cmd
ERROR - Could not identify a compiled IOC binary for ADLambda, skipping
```

Note that I had already had an IOC with a name `cam-uvc1`, so that IOC was not generated. Also, because the `ADLambda` executable was not found, full configuration for the IOC was not completed. The remaining `ADSimDetector` IOCs and `ADProsilica` IOCs were generated as expected into the `/epics/iocs` directory:
```
jwlodek@HP-Z6-G4-Workstation:/epics/iocs$ ls
cam-lambda  cam-ps1  cam-ps2  cam-sim1  cam-sim2  cam-sim3  cam-uvc1
jwlodek@HP-Z6-G4-Workstation:/epics/iocs$ cd cam-sim1/
jwlodek@HP-Z6-G4-Workstation:/epics/iocs/cam-sim1$ ls
autosave  auto_settings.req  config  envPaths  st.cmd  unique.cmd
```

If you would like to see the generated IOCs from running this example in more detail, please see them [here](https://github.com/epicsNSLS2-deploy/Deploy-Docs/tree/master/exampleIOCs)

Once the script has been run and the IOCs have been deployed we are ready to do some cleanup and testing. Certain simpler IOCs such as `ADSimDetector` should be able to start without any further configuration. Let's take a look at the setup done by `initIOC`. Looking at the top of st.cmd, we see the path to the binary executable that actually starts the IOC process:
```
jwlodek@HP-Z6-G4-Workstation:/epics/iocs/cam-sim1$ more st.cmd
#!/ad-nfs/epics/prod/Ubuntu18/areaDetector/ADSimDetector/iocs/simDetectorIOC/bin/linux-x86_64/simDetectorApp

< unique.cmd
errlogInit(20000)

< envPaths
```
Note that the script located the executable in the unpacked binary location I had unpacked earlier. Next, if we take a look at the unique.cmd file, we can see all of the parameters that may require editing:
```
epicsEnvSet("SUPPORT_DIR", "/ad-nfs/epics/prod/Ubuntu18")
```
This environment variable is used by envPaths for relative paths for each of the modules required by the IOC. as a result, editing this location will repoint the location for each variable in envPaths.
```
epicsEnvSet("PREFIX", "XF:10IDC-BI{SimDetector-Cam:1}")
epicsEnvSet("HOSTNAME", "localhost")
epicsEnvSet("IOCNAME", "cam-sim1")
```
These environment variables describe the IOC name, location, and PV prefix. Note that the script autogenerated the {} portion of the PREFIX and appended it to the end of the prefix I had given. The number at the end of the prefix is meant to be unique per IOC.
```
epicsEnvSet("XSIZE",                    "1024")
epicsEnvSet("YSIZE",                    "1024")
```
By default these parameters are both set to 1024. Some cameras (like `ADSimDetector`) use these to determine image size, while others read maximum image size from the camera.

Looking next at the `config` file, we see:
```
jwlodek@HP-Z6-G4-Workstation:/epics/iocs/cam-sim1$ more config
NAME=cam-sim1
PORT=4000
USER=softioc
HOST=localhost
```
Whichever hostname you selected will be entered here along with the specified IOC name and port. The `auto_settings.req` autosave file is also generated with detector specific parameters:
```
jwlodek@HP-Z6-G4-Workstation:/epics/iocs/cam-sim1$ more auto_settings.req
file "simDetector_settings.req",    P=$(P),  R=cam1:
file "simDetector_settings.req",    P=$(P),  R=cam2:
file "NDStdArrays_settings.req",    P=$(P),  R=image1:
file "NDStdArrays_settings.req",    P=$(P),  R=image2:
file "commonPlugin_settings.req", P=$(P)
```
For more complex IOCs, other dependency files may be required. For example, ADPointGrey uses a .substitutions file. `initIOC` should be able to handle these dependencies as well, and will update them accordingly. 

At this point, we should be ready to start the IOC. at this point, running `./st.cmd` will run the executable:
```
jwlodek@HP-Z6-G4-Workstation:/epics/iocs/cam-sim1$ ./st.cmd 
#!/ad-nfs/epics/prod/Ubuntu18/areaDetector/ADSimDetector/iocs/simDetectorIOC/bin/linux-x86_64/simDetectorApp
< unique.cmd
# ########################################
# File containing Unique IOC parameters  #
# Author: K. Gofron                      #
# ########################################
# Set this to the folder for support.
# Two supported formats: 
# base and support in one directory (must edit envPaths)
# base inside support
epicsEnvSet("SUPPORT_DIR", "/ad-nfs/epics/prod/Ubuntu18")
# Maintainer
epicsEnvSet("ENGINEER", "J. Wlodek")
# IOC Information
.
.
.
epics >
```
Looks like our IOC starts correctly!

Looking at one of the generated `ADProsilica` IOCs, we see a similiar structure, however because these GigE cameras require an IP to connect, the Cam Connection Parameter that was set in the `CONFIGURE` file comes into play. In the `st.cmd` file we see:
```
prosilicaConfig("$(PORT)", "$(CAM-CONNECT)",  50, 0)
```
and in the `unique.cmd` file we see:
```
epicsEnvSet("CAM-CONNECT", "EX.AM.PLE.IP")
```
which was the dummy IP I provided in the `CONFIGURE` file. This is what allows `initIOC` to create an IOC that is able to connect to the camera, and this `CAM_CONNECT` variable is used by each connection type, including IP, serial number, or configuration file path. We can check to see if the IOC will start (though obviously no camera will connect with IP EX.AM.PLE.IP):
```
jwlodek@HP-Z6-G4-Workstation:/epics/iocs/cam-ps1$ ./st.cmd 
#!/ad-nfs/epics/prod/Ubuntu18/areaDetector/ADProsilica/iocs/prosilicaIOC/bin/linux-x86_64/prosilicaApp
errlogInit(20000)
< unique.cmd
# ########################################
# File containing Unique IOC parameters  #
# Author: K. Gofron                      #
# ########################################
# Set this to the folder for support.
# Two supported formats: 
# base and support in one directory (must edit envPaths)
# base inside support
epicsEnvSet("SUPPORT_DIR", "/ad-nfs/epics/prod/Ubuntu18")
# Maintainer
epicsEnvSet("ENGINEER", "J. Wlodek")
# IOC Information
epicsEnvSet("PORT", "PS1")
epicsEnvSet("IOC", "iocADProsilica")
.
.
.
auto_settings.sav: 1274 of 1274 PV's connected
epics >
```
Looks like it worked!

### Step 6 - Using the GUI (Perform this step if you didn't use steps 4 or 5)

When using the GUI version of initIOC, make sure you have tkinter installed for python3, then run:
```
./initIOCs.py -g
```

This will open a tkinter window with fields to enter all necessary options. Simply fill them out as you would the CONFIGURE file, and select `RUN`.

### Conclusion - Some notes and further resources

`initIOC` is meant to accelerate new IOC deployment at NSLS2 beamlines. Though it is designed to be used with the new areaDetector binary bundle distribution, it can be used to rapidly prototype IOCs for any compiled location of epics base.

If you wish to report an issue with initIOC, please create a ticket on the [issues page](https://github.com/epicsNSLS2-deploy/initIOC/issues). When creating a ticket, please specify whether it is an issue with running the script or with running the IOC after the script has completed. If requesting a new Driver to be supported, please label the ticket as such and describe which driver is required.

If you wish to contribute to `initIOC` feel free to create a fork and make a pull request.