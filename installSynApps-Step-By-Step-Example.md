# installSynApps Step-By-Step Example

On this page I will walk through using installSynApps step-by-step to create an EPICS-synApps binary bundle. I will first walk through it on a Linux machine, then on a Windows machine, and then I will walk through using installSynApps via Docker-Builder to generate bundles on multiple linux distributions in one go.

## installSynApps on Linux, step-by-step

This entire process will be performed in a fresh Ubuntu 18.04 docker container, meaning no dependencies have been pre-installed.

### Step 0: Download installSynApps dependencies

Before we start, we need to make sure we have installed all dependencies we need for installSynApps. First, the clone, build, and packaging tools:
```
sudo apt update
sudo apt upgrade
sudo apt install make gcc g++ perl git wget tar python3 python3-pip python3-venv
```
The calls to `update` and `upgrade` here were required to refresh the docker container's source lists, though this may not be necessary for your installation.

We will use `make`, `gcc/++`, and `perl` during the building process, `git` and `wget` will be used to clone modules, `tar` will be used for packaging, and `python3` is required for the script to run. `pip` and `venv` are not critical for the operation of `installSynApps`, but they give us some additional features that may be useful, as explained in the following step.

### Step 1: Download installSynApps

Next we use git to clone `installSynApps`:
```
git clone https://github.com/epicsNSLS2-deploy/installSynApps
```
**Optional**
If we installed `python3-pip` and `python3-virtualenv`, we can take this time to create a virtual environment for running `installSynApps`. This is good practice because it avoids using system python modules, and it will allow us to install some useful python modules. To do this, run the following:
```
mkdir isaPythonEnv
cd isaPythonEnv
python3 -m venv .
cd ..
source isaPythonEnv/bin/activate
```
Your terminal should now show the virtual environment in the prompt. In my docker container this looks as follows:
```
(isaPythonEnv) root@473dad34cce9:/isaDemo#
```
Next, enter the installSynApps directory, and install the helper python modules.
```
cd  installSynApps
pip3 install -r requirements.txt
```
Note that because we are using the virtual environment, you will not require sudo.

### Step 2: Create an install configuration

Next, we need to create an install configuration. You may use an existing one as well, but for this example we will demonstrate how to create one from scratch. From inside the `installSynApps` directory, run:
```
./installCLI.py -n
```
This will ask what type of config we want to generate. For this example I will make an areaDetector config:
```
Would you like a coprehensive config, an areaDetector config, or a motor config? (AD/Motor/All) > AD
AreaDetector config selected.
```
Then I selected a save location for the new configuration
```
Where would you like the install configuration to be written? > ../demo-configuration
Target output location set to /isaDemo/demo-configuration
```
Then, I entered a target install location. I chose the standard /epics
```
What should be the target install location for the config? > /epics
Attempting to load default config with install location /epics...
Done.
Writing...
```
Next, I see a success message as well as information about editing the new configuration.
```
Wrote new install configuration to /isaDemo/demo-configuration.
Please edit INSTALL_CONFIG file to specify build specifications.
Then run ./installCLI.py -c /isaDemo/demo-configuration to run the install configuration.
```

Before we continue, if you installed the helper python modules, you might wish to update version numbers for modules with github repositories. To do this, simply do the following:
```
./installCLI.py -v -c ../demo-configuration/
```
where you would obviously replace the `-c` argument with your install configuration path.

### Step 3: Edit the install configuration

Navigate to the newly created install configuration directory. In my case this was `../demo-configuration`.
```
cd ../demo-configuration
ls -l
total 24
-rw-r--r-- 1 root root 14744 Nov  5 15:29 INSTALL_CONFIG
drwxr-xr-x 2 root root  4096 Nov  5 15:29 injectionFiles
drwxr-xr-x 2 root root  4096 Nov  5 15:29 macroFiles
drwxr-xr-x 2 root root  4096 Nov  5 15:29 customBuildScripts
```
For this example, I will select ADSimDetector, ADProsilica, ADUVC, and ADMerlin to clone build and package, along with all of their dependencies.

First, open the `INSTALL_CONFIG` file with the text editor of your choice. Note your previously selected install location at the top. Then look over the table below which lists modules and their versions. Modules are grouped based on their target repository, which can be either a git repository or a tar/zip archive which will be grabbed with `wget`. 

Each module has a name, version (git tag or branch) relative local path, and toggles for cloning, building, and packaging.

To have installSynApps clone a module, set the CLONE option to YES, the same for building and packaging. In a new configuration, most modules are set to NO, with only the core required modules set to yes. As described I will edit the ADSimDetector, ADProsilica, ADUVC, and ADMerlin to be auto-built and packaged:
```
GIT_URL=https://github.com/epicsNSLS2-areaDetector/

ADUVC            R1-3                 $(AREA_DETECTOR)/ADUVC                   ADUVC                    YES               YES               YES

GIT_URL=https://github.com/areaDetector/

ADPROSILICA      R2-5                 $(AREA_DETECTOR)/ADProsilica             ADProsilica              YES              YES              YES
ADSIMDETECTOR    R2-10                $(AREA_DETECTOR)/ADSimDetector           ADSimDetector            YES              YES              YES
ADMERLIN         master               $(AREA_DETECTOR)/ADMerlin                ADMerlin                 YES               YES               YES
```
I save the file and close the editor. Next, I'll take a look at the other configuration files here. First, check the `macroFiles` directory. This contains files that hold macro-value pairs that are used to edit compilation flags within `areaDetector/configure`. For my example, I am building ADUVC, which requires the system `JPEG` library to be used. Thus, I will add
```
JPEG_EXTERNAL=YES
```
to the `macroFiles/BUILD_FLAG_CONFIG` file. This will tell `installSynApps` to set that flag prior to compilation. Any flag in any of the configuration files for areaDetector may be assigned here. Next, take a look at the `injectionFiles` directory. Here we have files whose contents are simply appended to the end of their target file. This is useful for adding missing lines to configuration files such as adding additional plugin loading to the `commonPlugins.cmd` file in `ADCore`. The target file for each of these can be seen at the top. For example:
```
(isaPythonEnv) root@473dad34cce9:/isaDemo/demo-configuration# more injectionFiles/PLUGIN_CONFIG 
# Saved by installSynApps on 2019-11-05 16:04:26.346832
__TARGET_LOC__=$(AREA_DETECTOR)/ADCore/iocBoot/EXAMPLE_commonPlugins.cmd
```
In my case I don't need to edit any of these files past the defaults.

Finally, notice the empty `customBuildScripts` directory. In here you would place any external scripts that would be required to build modules that cannot be built simply with `make`. In this case, `ADUVC` requires an external library to be built with `cmake` prior to building, so I'll add a custom build script for it.
```
cd customBuildScripts
touch ADUVC.sh
```
Note that each custom build script should be the module name .sh on Linux. Each script will be run from the module directory. I the add the following to the script to build the module:
```
cd adUVCSupport
git clone https://github.com/libuvc/libuvc.git
cd libuvc
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make
mkdir ../../os
mkdir ../../os/linux-x86_64
cp *.so* ../../os/linux-x86_64/.
cp *.a ../../os/linux-x86_64/.
cd ../..
rm -rf libuvc
cd ..
make -sj
```
Finally, there is one more step we must perform here. Each installation of EPICS requires certain system packages to be installed. You may install these prior to compilation, or you can add a `dependencyInstall.sh` script to this install configuration, which is what we will do here.
```
(isaPythonEnv) root@473dad34cce9:/isaDemo/demo-configuration# ls
INSTALL_CONFIG  customBuildScripts  injectionFiles  macroFiles
(isaPythonEnv) root@473dad34cce9:/isaDemo/demo-configuration# touch dependencyInstall.sh
```
I will add the following dependencies to the script. Note that in most cases these will need to be sudo calls, but because I am running as root in a docker container, I only need to say `apt install`.
```
apt-get -y install libxml2-dev
apt-get -y install libboost-dev
apt-get -y install libboost-test-dev
apt-get -y install libboost-system-dev
apt-get -y install libpcre3-dev
apt-get -y install re2c
apt-get -y install libx11-dev
apt-get -y install libxext-dev
apt-get -y install libreadline-dev

apt-get -y install cmake
apt-get -y install libusb-dev
apt-get -y install libjpeg-dev
apt-get -y install libusb-1.0-0-dev
```
Note that I also added the system jpeg, cmake and usb library which are required by `ADUVC`. If a module requires an external system library and it is missing at compile time, it will simply fail to build.

We are now done editing the install configuration, and are ready to start testing the build.

### Step 4: Run the build

We are now ready to build. Enter the installSynApps directory, and run:
```
./installCLI.py -p -c ../demo-configuration/
```
You will be asked if the install location is OK.
```
Install location /epics OK. Do you wish to continue with this location? (y/n) > y
Ready to start build process with location: /epics...
Proceed? (y/n) > y
```
Next, accept cloning EPICS and synApps modules.
```
Would you like to clone EPICS and synApps modules? (y/n) > y
Cloning EPICS and synApps into /epics...
----------------------------------------------
Cloning into '/epics/base'...
remote: Enumerating objects: 122223, done.
remote: Total 122223 (delta 0), reused 0 (delta 0), pack-reused 122223
Receiving objects: 100% (122223/122223), 99.50 MiB | 29.34 MiB/s, done.
Resolving deltas: 100% (89795/89795), done.
Submodule 'modules/normativeTypes' (https://github.com/epics-...
...
```
This will clone all of the modules that had `YES` selected for cloning in the install config into their specified local paths.

Next, accept the update configuration files option.
```
----------------------------------------------
Do you need installSynApps to update configuration files? (y/n) > y
Updating all RELEASE and configuration files...
The following dependencies have been identified for each auto-build module:
ASYN             - ['IPAC', 'SNCSEQ', 'EPICS_BASE']
AUTOSAVE         - ['EPICS_BASE']
BUSY             - ['ASYN', 'AUTOSAVE', 'EPICS_BASE']
CALC             - ['SSCAN', 'EPICS_BASE']
DEVIOCSTATS      - ['EPICS_BASE', 'SNCSEQ']
SSCAN            - ['SNCSEQ', 'EPICS_BASE']
SNCSEQ           - ['EPICS_BASE']
Dependency IPAC for module ASYN not being built.
Dependency ASYN for module BUSY not being built.
----------------------------------------------
```
This will list all detected dependencies and will list any that are missing. In my case I had disabled a requirement to show what would happen. In this case, the `IPAC` module, a dependency of `ASYN` is not being built, meaning that `ASYN` will fail and consequently `BUSY` will fail. To fix this, simply set the `IPAC` module to build in the `INSTALL_CONFIG` file, and rerun the script.
```
----------------------------------------------
Do you need installSynApps to update configuration files? (y/n) > y
Updating all RELEASE and configuration files...
The following dependencies have been identified for each auto-build module:
ASYN             - ['IPAC', 'SNCSEQ', 'EPICS_BASE']
AUTOSAVE         - ['EPICS_BASE']
BUSY             - ['ASYN', 'AUTOSAVE', 'EPICS_BASE']
CALC             - ['SSCAN', 'EPICS_BASE']
DEVIOCSTATS      - ['EPICS_BASE', 'SNCSEQ']
IPAC             - ['EPICS_BASE']
SSCAN            - ['SNCSEQ', 'EPICS_BASE']
SNCSEQ           - ['EPICS_BASE']
----------------------------------------------
Ready to build EPICS base, support and areaDetector...
```
Next the script will ask you if you would like to run a dependency script. EPICS depends on several system linux libraries and these need to be installed prior to compilation. As described in the previous step, these can be written into a bash script called `dependencyInstall.sh` and placed in the install configuration directory in order to grab them from within installSynApps, or they can simply be installed beforehand. Note that certain modules require further system libraries than the base EPICS installation, such as the external jpeg library for `ADUVC` in this example.
```
Do you need installSynApps to now install dependency packages on this machine? (y/n) > y
```
Enter your sudo password if required.

Finally, when asked whether or not to build the modules, simply say yes.
```
----------------------------------------------
Autogenerating scripts and README file...
Done.
Auto-Build of EPICS, synApps, and areaDetector completed successfully.
```
The build will run through, and give you some feedback on modules any modules that failed to build. If you aren't sure why there was a problem with the build, please create an [issue](https://github.com/epicsNSLS2-deploy/installSynApps/issues).

### Step 5: Packaging

After the build process is finished, the script will ask if you would like to package the modules. If you say yes, the tarring process will take some time, and once finished you will see an the output tarball in the `DEPLOYMENTS/` directory. Note that only modules that have the package option set to `YES` will be included in the bundle.
```
Would you like to create a tarball binary bundle now? (y/n) > y
Tarring...
Done. Wrote bundle to DEPLOYMENTS
Name of bundle: NSLS2_AD_R3-8_Bin_ubuntu_18.04_2019-11-05.tgz
Tarring took 12.416275978088379 seconds
Done.
```

### Step 6: That's it!

Your binary bundle can now be used for deploying IOCs, and you can used the built sources for development or testing.

If you have problems with this guide, or suggestions on how it can be improved, please make an issue ticket: [issue](https://github.com/epicsNSLS2-deploy/installSynApps/issues).

## Windows step-by-step example

This section is incomplete, please check back in the future

## Docker-Builder step-by-step example

In this section I will describe using `Docker-Builder` in conjunction with `installSynApps` for simplified building on multiple linux distributions.

### Step 0: Install and setup docker

For this step, there already exist many tutorials on how to setup docker engine. Simply select the correct link and follow it.

* **Ubuntu:** https://docs.docker.com/install/linux/docker-ce/ubuntu/
* **Debian:** https://docs.docker.com/install/linux/docker-ce/debian/
* **Cent-OS:** https://docs.docker.com/install/linux/docker-ce/centos/

### Step 1 (Optional): Edit your install configurations

For this step, you may want to edit the install configurations for each linux distribution. The simplest way to do this is to create a fork on github of the [Install-Configurations](https://github.com/epicsNSLS2-deploy/Install-Configurations) repository. Edit the configurations within however you wish. Look at the above descriptions on more information on how to edit configurations. 

Make sure your changes are pushed to your fork, and continue to the next step.

### Step 2: Download Docker-Builder

Download docker builder using git:
```
git clone https://github.com/epicsNSLS2-deploy/Docker-Builder
```

### Step 3 (Optional): Repoint Docker-Builder to non-default configurations

If you edited the install configurations and would like to point at one of these non-default configurations, open the `DISTRIBUTION/run_build.sh` file. For example, for `debian10` we have:
```
#!/bin/bash

# This bash script will be run with when the docker image is run

git clone https://github.com/epicsNSLS2-deploy/installSynApps
cd installSynApps
git clone https://github.com/epicsNSLS2-deploy/Install-Configurations
python3 -u installCLI.py -y -c Install-Configurations/configureDeb10 -i /epics
```
Note that the Install-Configurations repository is cloned, and the script points at `the configureDeb10` configuration directory, Edit this to point at your fork's URL, and at the configuration directory you desire.

### Step 4: Build the image

Next, tell docker builder to build the image. Do this with
```
./build_image.sh DISTRIBUTION
```
where `DISTRIBUTION` is the linux distribution you want to build (i.e. `centos7`). Wait for the image to be built.

### Step 5: Execute the build

Next, execute a build of the image. Do this with:
```
./run_container.sh DISTRIBUTION
```
where `DISTRIBUTION` is the linux distribution you want to execute a build for (i.e. `centos7`). Wait for the execution to be completed.

### Step 6: Check that the execution was successful

Check the `DEPLOYMENTS/` directory for the output tarball. You may also look throught the `logs` directory for the build log to see if you find any errors during the build.

### Step 7: That's it!

You now have a compiled binary bundle you can use for deploying IOCs. Feel free to take a look at the initIOC step-by-step guide](https://github.com/epicsNSLS2-deploy/Deploy-Docs/wiki/installSynApps-Step-By-Step-Example) for information on how to create IOCs using your new bundle.
