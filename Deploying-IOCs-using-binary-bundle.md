[Return](https://github.com/epicsNSLS2-deploy/Deploy-Docs/wiki)

# Deploying IOCs using the binary bundle

There are two approaches to deploying IOCs using the new binary bundle system. The first, is to download the bundles from the [website](https://epics.nsls2.bnl.gov/bundle/). This will download a pre-packaged tarball to your local machine which can be unpacked using:
```
tar -xvzf TARBALL.tgz
```
on linux, or using 7zip on windows.

Alternatively, you may point your IOC to a set of already unpacked binaries located on a central NFS server linked to each IOC server. These binaries are located under `/ad-nfs/epics/prod`, followed by the selected operation system, and then a binary distribution version. The directory titled `production` will be updated periodically to new binaries representing the newest version of areaDetector and ADCore. Other directories with release numbers will be kept static for those users who wish to utilize a constant version.

Each unpacked binary has a `README.txt` file detailing the included modules and their versions.

### Dependancies

Depending on their contents, it is possible that there are additional external dependencies required to run IOCs from the binary distributions (Generally only on Linux). To fix a missing library error, you may simply run  the `dependencyInstall.sh` script from the IOC server. This script is available on the binary NFS at `/ad-nfs/epics/prod/dependencyInstall.sh`

### Deploying new IOCs using binary tarballs

Once a tarball is unpacked, or a selected NFS binary distribution is found, the simplest way to get started deploying new IOCs is to use the [initIOC](https://github.com/epicsNSLS2-deploy/initIOC) script, which can be downloaded with:
```
git clone https://github.com/epicsNSLS2-deploy/initIOC
```
Once it is downloaded, simply open `initIOC/CONFIGURE`, and edit the options for your deployment there. Once this is done, simply run
```
./initIOCs.py
```
on Linux, or
```
python initIOCs.py
```
on Windows to initialize the IOCs. For some detectors, the IOC will be fully configured and ready to run, while for some certain manual tweaks will be required. Note that the `initIOC` script depends on [ioc-template](https://github.com/epicsNSLS2-deploy/ioc-template), and thus has a limited set of supported detector IOCs. For more detailed instructions on running the script and for a list of supported detector IOCs, please visit the `initIOC` [github page](https://github.com/epicsNSLS2-deploy/initIOC).

After running `initIOC`, each IOC defined will have been cloned to the specified IOC directory, and initial configuration would have been performed. The `st.cmd` file will contain a call to running the ioc binary, and the `unique.cmd` file will contain all of the parameters that may require editing. The envPaths included with these generated IOCs are all dependent on the definition of `$SUPPORT_DIR` in the `unique.cmd` file, which should simplify re-pointing to newer versions.

[Further details on running initIOC](https://github.com/epicsNSLS2-deploy/Deploy-Docs/wiki/Using-initIOC)

Once all tweaks have been made, the IOC should be able to start with:
```
./st.cmd
```

### Updating existing IOCs to the new binary distribution format

In order to update existing IOCs to the new binary format, it should be enough to re-point their executable call and envPaths to point to the selected binary location. This process can be automated for iocs for post areaDetector 2-0 drivers with the [updateIOC](https://github.com/epicsNSLS2-deploy/updateIOC) script. This program will re-point the binary and envPaths as required for every ioc starting with a certain prefix in the `iocs` directory (usually `cam-`).

Usage details are available with the README file on the script's [github page](https://github.com/epicsNSLS2-deploy/updateIOC).