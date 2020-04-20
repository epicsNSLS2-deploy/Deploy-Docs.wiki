[Return](https://github.com/epicsNSLS2-deploy/Deploy-Docs/wiki)

# Deploying IOCs using the binary bundle

## Method 1: Manual install

### Step 0: Connect to IOC Server

To begin, you will need to be running a terminal on the target server on which you wish to deploy the IOC. Use ssh to connect if necessary:

```
ssh -Y jwlodek@xf10idd-ioc3
```

### Step 1: Select a bundle

There are two ways to gain access to an EPICS binary bundle. The first is to download the bundles from the [website](https://epics.nsls2.bnl.gov/bundle/), and the second is to select a bundle on the NFS server at `/ad-nfs/epics`. From here, you can either copy the bundle and unpack it on the local machine, or simply point at the already unpacked version on the NFS server.

If you are starting with a non-unpacked bundle on your local machine, place it in an appropriate location, and run the following command:
```
tar -xzf TARBALL.tgz
```

on linux, or use 7zip to unpack on windows. Next, make sure you have the appropriate folders in the bundle:

```
jwlodek@xf10idd-ioc3:/ad-nfs/epics/production/R3-9/Debian10$ tree -L 2
.
├── base
│   ├── bin
│   ├── configure
│   ├── include
│   ├── lib
│   └── startup
├── build-config
│   ├── customBuildScripts
│   ├── injectionFiles
│   ├── INSTALL_CONFIG
│   └── macroFiles
├── NSLS2_AD_R3-9_Bin_debian_10_2020-02-25.tgz
├── README_NSLS2_AD_R3-9_Bin_debian_10_2020-02-25.txt
└── support
    ├── areaDetector
    ├── asyn
    ├── autosave
    ├── busy
    ├── calc
    ├── iocStats
    ├── ipac
    ├── ipUnidig
    ├── modbus
    ├── motor
    ├── seq
    ├── sscan
    ├── std
    ├── stream
    └── xspress3

26 directories, 3 files
```

Note how I navigated to the production -> R3-9 -> Debian 10 bundle. Here we see the bundle itself as a tarball that can be copied to the local machine, a `README` file with some instructions, a `build-config` folder containing configurations used to build the bundle (in the event that you need to recreate the sources), and folders for all the EPICS modules included.

Versions of each module, how to regenerate sources, and build environment are all described in the `README` file, so be sure to take a look.

#### Step 2: Create IOC template

Once you have chosen a bundle to use that contains the IOC binary you wish to use, locate the `iocBoot` folder for that module inside the bundle. I will use `ADSimDetector` as an example. Thus, I look in `support -> areaDetector -> ADSimDetector -> iocs -> simDetectorIOC -> iocBoot -> iocSimDetector`. This will contain all files for the community provided example IOC configuration. Most other epics IOCs follow a similar structure.

Copy this IOC configuration folder to the location you keep your IOCs, and rename it to whatever you wish:

```
jwlodek@xf10idd-ioc3:/epics/iocs$ sudo cp -r /ad-nfs/epics/production/R3-9/Debian10/support/areaDetector/ADSimDetector/iocs/simDetectorIOC/iocBoot/iocSimDetector/ cam-sim-demo
[sudo] password for jwlodek:
jwlodek@xf10idd-ioc3:/epics/iocs$ sudo chown -R jwlodek: cam-sim-demo
```

Note that you may need to temporarily edit permissions for the folder to simplify setup.

### Step 3: Edit envPaths

Next, enter your newly created folder, and note the included files. We will look at `st.cmd` and `st_base.cmd` (as appropriate), and `envPaths`. Starting with `envPaths`, open it with a text editor, and edit all the module paths to point at their location in the target bundle. In my case, the bundle is on the nfs server, located at `/ad-nfs/epics/production/R3-9/Debian10`, so my envPaths file changed from:

```
epicsEnvSet("IOC","iocSimDetector")
epicsEnvSet("TOP","/epics/support/areaDetector/ADSimDetector/iocs/simDetectorIOC")
epicsEnvSet("ADSIMDETECTOR","/epics/support/areaDetector/ADSimDetector/iocs/simDetectorIOC/../..")
epicsEnvSet("SUPPORT","/epics/support")
epicsEnvSet("ASYN","/epics/support/asyn")
epicsEnvSet("AREA_DETECTOR","/epics/support/areaDetector")
epicsEnvSet("ADSUPPORT","/epics/support/areaDetector/ADSupport")
epicsEnvSet("ADCORE","/epics/support/areaDetector/ADCore")
epicsEnvSet("AUTOSAVE","/epics/support/autosave")
epicsEnvSet("BUSY","/epics/support/busy")
epicsEnvSet("CALC","/epics/support/calc")
epicsEnvSet("SNCSEQ","/epics/support/seq")
epicsEnvSet("SSCAN","/epics/support/sscan")
epicsEnvSet("DEVIOCSTATS","/epics/support/iocStats")
epicsEnvSet("EPICS_BASE","/epics/base")
```

to

```
epicsEnvSet("IOC","iocSimDetector")
epicsEnvSet("BUNDLE", "/ad-nfs/epics/production/R3-9/Debian10")
epicsEnvSet("TOP","$(BUNDLE)/support/areaDetector/ADSimDetector/iocs/simDetectorIOC")
epicsEnvSet("ADSIMDETECTOR","$(BUNDLE)/support/areaDetector/ADSimDetector/iocs/simDetectorIOC/../..")
epicsEnvSet("SUPPORT","$(BUNDLE)/support")
epicsEnvSet("ASYN","$(BUNDLE)/support/asyn")
epicsEnvSet("AREA_DETECTOR","$(BUNDLE)/support/areaDetector")
epicsEnvSet("ADSUPPORT","$(BUNDLE)/support/areaDetector/ADSupport")
epicsEnvSet("ADCORE","$(BUNDLE)/support/areaDetector/ADCore")
epicsEnvSet("AUTOSAVE","$(BUNDLE)/support/autosave")
epicsEnvSet("BUSY","$(BUNDLE)/support/busy")
epicsEnvSet("CALC","$(BUNDLE)/support/calc")
epicsEnvSet("SNCSEQ","$(BUNDLE)/support/seq")
epicsEnvSet("SSCAN","$(BUNDLE)/support/sscan")
epicsEnvSet("DEVIOCSTATS","$(BUNDLE)/support/iocStats")
epicsEnvSet("EPICS_BASE","$(BUNDLE)/base")
```

Note that I created a new environment variable `BUNDLE`, and then simply used relative paths for the modules. You can use your text editor's search and replace feature to make this easier.

### Step 4: Edit startup scripts

Next, we must edit the startup scripts for the IOC. The first thing we must do, is edit the path to the IOC executable. Again, we must point it at our bundle. First, find which file is running the executable. Sometimes this will be `start_epics`, sometimes `st.cmd`, sometimes something else. You are looking for either a shebang (`#!`), or a path that ends in `bin/ARCH/iocApp`, or something similar. For `ADSimDetector`, this is in `start_epics`:

```
#medm -x -macro "P=13SIM1:, R=cam1:" simDetector.adl &
../../bin/linux-x86_64/simDetectorApp st.cmd.linux
```

will be changed to

```
/ad-nfs/epics/production/R3-9/Debian10/support/areaDetector/ADSimDetector/iocs/simDetectorIOC/bin/linux-x86_64/simDetectorApp st.cmd.linux
```

Next, you must edit the remaining configuration files as you would with any IOC deployment. You can also remove any files you are not using to cleanup the directory. During this step you should update the IP/Image size, and any other parameters specific to your IOC instance. Every IOC will be slightly different here, but this step works the same whether you are using the bundle system or any IOC installation process, so I won't go into details here.

Next, run the script that started your IOC, to test if it boots:

```
jwlodek@xf10idd-ioc3:/epics/iocs/cam-sim-demo$ ./start_epics
< envPaths
epicsEnvSet("IOC","iocSimDetector")
epicsEnvSet("BUNDLE", "/ad-nfs/epics/production/R3-9/Debian10")
epicsEnvSet("TOP","/ad-nfs/epics/production/R3-9/Debian10/support/areaDetector/ADSimDetector/iocs/simDetectorIOC")
epicsEnvSet("ADSIMDETECTOR","/ad-nfs/epics/production/R3-9/Debian10/support/areaDetector/ADSimDetector/iocs/simDetectorIOC/../..")
epicsEnvSet("SUPPORT","/ad-nfs/epics/production/R3-9/Debian10/support")
epicsEnvSet("ASYN","/ad-nfs/epics/production/R3-9/Debian10/support/asyn")
epicsEnvSet("AREA_DETECTOR","/ad-nfs/epics/production/R3-9/Debian10/support/areaDetector")
epicsEnvSet("ADSUPPORT","/ad-nfs/epics/production/R3-9/Debian10/support/areaDetector/ADSupport")
epicsEnvSet("ADCORE","/ad-nfs/epics/production/R3-9/Debian10/support/areaDetector/ADCore")
epicsEnvSet("AUTOSAVE","/ad-nfs/epics/production/R3-9/Debian10/support/autosave")
epicsEnvSet("BUSY","/ad-nfs/epics/production/R3-9/Debian10/support/busy")
epicsEnvSet("CALC","/ad-nfs/epics/production/R3-9/Debian10/support/calc")
epicsEnvSet("SNCSEQ","/ad-nfs/epics/production/R3-9/Debian10/support/seq")
epicsEnvSet("SSCAN","/ad-nfs/epics/production/R3-9/Debian10/support/sscan")
epicsEnvSet("DEVIOCSTATS","/ad-nfs/epics/production/R3-9/Debian10/support/iocStats")
epicsEnvSet("EPICS_BASE","/ad-nfs/epics/production/R3-9/Debian10/base")
< st_base.cmd
# Must have loaded envPaths via st.cmd*
errlogInit(20000)
dbLoadDatabase("/ad-nfs/epics/production/R3-9/Debian10/support/areaDetector/ADSimDetector/iocs/simDetectorIOC/dbd/simDetectorApp.dbd")
simDetectorApp_registerRecordDeviceDriver(pdbbase)
Warning: IOC is booting with TOP = "/ad-nfs/epics/production/R3-9/Debian10/support/areaDetector/ADSimDetector/iocs/simDetectorIOC"
          but was built with TOP = "/epics/support/areaDetector/ADSimDetector/iocs/simDetectorIOC"
# Prefix for all records
epicsEnvSet("PREFIX", "13SIM1:")
# The port name for the detector
epicsEnvSet("PORT",   "SIM1")
# The queue size for all plugins
epicsEnvSet("QSIZE",  "20")
...
```

### Step 5: Creating a config file

Next, we create a config file for running the IOC through procServ. Create the file, and add the following parameters:

```
jwlodek@xf10idd-ioc3:/epics/iocs/cam-sim-demo$ more config
NAME=cam-sim-demo
PORT=7008
USER=softioc
HOST=xf10idd-ioc3
```

though obviously replace the parameters with those specific to your instance.

### Step 6: Finish

At this point you should have a running IOC that is executed from the bundle you selected. To switch to a new bundle, you will only need to repoint the executable, and the `BUNDLE` environment variable in the `envPaths` file.


## Automated setup with initIOCs

To attempt to simplify the above setup, a script has been developed, and is located at `/ad-nfs/epics/initIOCs.py`. Before runnning the script, identify and unpack (if necessary) a bundle you wish to use, then run the script:

```
jwlodek@xf10idd-ioc3:/ad-nfs/epics$ ./initIOCs.py
+----------------------------------------------------------------+
+ initIOCs, Version: v0.1.0                                      +
+ Python Version: 3.7.3, OS platform: linux                      +
+ Copyright (c): Brookhaven National Laboratory 2018-2019        +
+ This software comes with NO warranty!                          +
+----------------------------------------------------------------+

Welcome to initIOC!
```

Next, follow the instructions provided. Give absolute paths when asked for a directory location.

Below is an example run through to generate an `ADSimDetector` ioc:

```
jwlodek@xf10idd-ioc3:/ad-nfs/epics$ ./initIOCs.py
[sudo] password for jwlodek:
+----------------------------------------------------------------+
+ initIOCs, Version: v0.1.0                                      +
+ Python Version: 3.7.3, OS platform: linux                      +
+ Copyright (c): Brookhaven National Laboratory 2018-2019        +
+ This software comes with NO warranty!                          +
+----------------------------------------------------------------+

Welcome to initIOC!
Enter the ioc output location.
> /epics/iocs

Enter the location of your compiled binaries. (/ad-nfs/epics/production...)
> /ad-nfs/epics/production/R3-7/Debian10

The selected top binary directory does not exist, please try again.


Enter the location of your compiled binaries. (/ad-nfs/epics/production...)
> /ad-nfs/epics/production/R3-8/Debian10

Bundle selected: /ad-nfs/epics/production/R3-8/Debian10
List of detected driver executables:
+--------------------------------------------------
+ ADProsilica      -   /ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADProsilica/iocs/prosilicaIOC/bin/linux-x86_64/prosilicaApp
+ ADMerlin         -   /ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADMerlin/iocs/merlinIOC/bin/linux-x86_64/merlinApp
+ ADPilatus        -   /ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADPilatus/iocs/pilatusIOC/bin/linux-x86_64/pilatusDetectorApp
+ ADURL            -   /ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADURL/iocs/urlIOC/bin/linux-x86_64/URLDriverApp
+ ADPointGrey      -   /ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADPointGrey/iocs/pointGreyIOC/bin/linux-x86_64/pointGreyApp
+ ADAndor3         -   /ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADAndor3/iocs/andor3IOC/bin/linux-x86_64/andor3App
+ ADUVC            -   /ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADUVC/iocs/adUVCIOC/bin/linux-x86_64/adUVCApp
+ ADSimDetector    -   /ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADSimDetector/iocs/simDetectorIOC/bin/linux-x86_64/simDetectorApp

Enter the Beamline IOC Prefix (without the camera specific portion ex. XF:10IDC-BI).
> XF:10IDC-BI

Enter the IOC server hostname.
> xf10idd-ioc3

Enter your name and contact information.
> J. Wlodek

Enter the Channel Address subnet IP.
> 10.10.0.255

What driver type would you like to generate?
> ADSimDetector

What should the IOC name be?
> cam-sim-demo-2

Please enter the device specific portion of the PV prefix (ex. {BlackFly-Cam:1})
> {Sim-Cam:1}

What asyn port should the IOC use? (ex. PS1).
> SIM1

What telnet port should procServer use to run the IOC? (ex. 4000)
> 5000

Enter the connection parameter for your device. (ex. IP, serial number etc.) Enter NA if not sure.
> NA
IOC top directory already exists.

-------------------------------------------
Setup process for IOC cam-sim-demo-2
-------------------------------------------
Generating IOC from detected bundle located at: /ad-nfs/epics/production/R3-8/Debian10
Generating st.cmd using base file:
/ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADSimDetector/iocs/simDetectorIOC/iocBoot/iocSimDetector/st_base.cmd
Generating unique.cmd from detected environment...
Generating envPaths based on discovered compiled binaries...
Collecting additional iocBoot files from bundle...
Generating config file for use with procServ...
Done.

Would you like to generate another IOC? (y/n).
> n
Exiting...
jwlodek@xf10idd-ioc3:/ad-nfs/epics$
```

If I navigate to `/epics/iocs/cam-sim-demo-2`, I find the IOC configuration, and I can run it with `st.cmd`:

```
jwlodek@xf10idd-ioc3:/ad-nfs/epics$ cd /epics/iocs/cam-sim-demo-2/
jwlodek@xf10idd-ioc3:/epics/iocs/cam-sim-demo-2$ ls -l
total 88
drwxr-xr-x 2 root root 4096 Apr 20 15:23 autosave
-rw-r--r-- 1 root root  259 Apr 20 15:23 auto_settings.req
-rw-r--r-- 1 root root 1799 Apr 20 15:23 cdCommands
-rw-r--r-- 1 root root   61 Apr 20 15:23 config
-rw-r--r-- 1 root root 2065 Apr 20 15:23 envPaths
-rw-r--r-- 1 root root 2114 Apr 20 15:23 hdf5_layout_demo.xml
-rw-r--r-- 1 root root  146 Apr 20 15:23 hdf5_layout_minimal.xml
-rw-r--r-- 1 root root 2243 Apr 20 15:23 hdf5_layout_nexus.xml
-rw-r--r-- 1 root root  314 Apr 20 15:23 initIOCs.yml
-rw-r--r-- 1 root root  525 Apr 20 15:23 netCDFAttributes.xml
-rw-r--r-- 1 root root 5329 Apr 20 15:23 NexusTemplate.xml
-rw-r--r-- 1 root root 1583 Apr 20 15:23 Overlay.substitutions
-rw-r--r-- 1 root root 1209 Apr 20 15:23 ROIAttributes.xml
-rw-r--r-- 1 root root 1483 Apr 20 15:23 ROIStatAttributes.xml
-rw-r--r-- 1 root root 2836 Apr 20 15:23 simDetectorAttributesMacros.xml
-rw-r--r-- 1 root root 2996 Apr 20 15:23 simDetectorAttributes.xml
-rw-r--r-- 1 root root  175 Apr 20 15:23 single_string_attribute.xml
-rw-r--r-- 1 root root 2687 Apr 20 15:23 StatsAttributes.xml
-rwxr-xr-x 1 root root 5133 Apr 20 15:23 st.cmd
-rw-r--r-- 1 root root 1580 Apr 20 15:23 unique.cmd
jwlodek@xf10idd-ioc3:/epics/iocs/cam-sim-demo-2$ ./st.cmd
#!/ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADSimDetector/iocs/simDetectorIOC/bin/linux-x86_64/simDetectorApp
< envPaths
# Path propagated to remaining envPaths (binary bundle location)
epicsEnvSet("BINARY_TOP", "/ad-nfs/epics/production/R3-8/Debian10")
epicsEnvSet("ARCH", "linux-x86_64")
epicsEnvSet("TOP", "/ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADSimDetector/iocs/simDetectorIOC")
epicsEnvSet("EPICS_BASE",              "/ad-nfs/epics/production/R3-8/Debian10/base")
epicsEnvSet("SUPPORT",                 "/ad-nfs/epics/production/R3-8/Debian10/support")
epicsEnvSet("STD",                     "/ad-nfs/epics/production/R3-8/Debian10/support/std")
epicsEnvSet("IPUNIDIG",                "/ad-nfs/epics/production/R3-8/Debian10/support/ipUnidig")
epicsEnvSet("DEVIOCSTATS",             "/ad-nfs/epics/production/R3-8/Debian10/support/iocStats")
epicsEnvSet("CALC",                    "/ad-nfs/epics/production/R3-8/Debian10/support/calc")
epicsEnvSet("MODBUS",                  "/ad-nfs/epics/production/R3-8/Debian10/support/modbus")
epicsEnvSet("AREA_DETECTOR",           "/ad-nfs/epics/production/R3-8/Debian10/support/areaDetector")
epicsEnvSet("ASYN",                    "/ad-nfs/epics/production/R3-8/Debian10/support/asyn")
epicsEnvSet("SSCAN",                   "/ad-nfs/epics/production/R3-8/Debian10/support/sscan")
epicsEnvSet("SNCSEQ",                  "/ad-nfs/epics/production/R3-8/Debian10/support/seq")
epicsEnvSet("IPAC",                    "/ad-nfs/epics/production/R3-8/Debian10/support/ipac")
epicsEnvSet("XSPRESS3",                "/ad-nfs/epics/production/R3-8/Debian10/support/xspress3")
epicsEnvSet("STREAM",                  "/ad-nfs/epics/production/R3-8/Debian10/support/stream")
epicsEnvSet("BUSY",                    "/ad-nfs/epics/production/R3-8/Debian10/support/busy")
epicsEnvSet("AUTOSAVE",                "/ad-nfs/epics/production/R3-8/Debian10/support/autosave")
epicsEnvSet("MOTOR",                   "/ad-nfs/epics/production/R3-8/Debian10/support/motor")
epicsEnvSet("ADPROSILICA",             "/ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADProsilica")
epicsEnvSet("ADMERLIN",                "/ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADMerlin")
epicsEnvSet("ADPILATUS",               "/ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADPilatus")
epicsEnvSet("ADURL",                   "/ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADURL")
epicsEnvSet("ADPOINTGREY",             "/ad-nfs/epics/production/R3-8/Debian10/support/areaDetector/ADPointGrey")
...
epics >
```