# Creating a new areaDetector binary bundle

There are a series of steps required to create a new areaDetector binary bundle. 

a. [Setting up dev. environment](###Setting-up-dev.-environment)  
b. [Building from source](###Building-from-source)  
c. [Bundling](###Bundling)  
d. [Unpacking](###Unpacking)

### Setting up dev. environment

Before you begin building any source code, you must first set up your development environment by installing all required dependencies. On linux, the simplest way to do so is via the package manager. For example, on a debian based system, run the following in the terminal:
```
sudo apt install git wget python3 python3-tk
sudo apt install gcc g++ make perl
sudo apt install tar
```
In addition to these packages which are required for the building process, it is recommended to run the [dependencyInstall.sh](https://github.com/epicsNSLS2-deploy/installSynApps/blob/master/scripts/dependencyInstall.sh) script prior to building in order to collect all remaining apt packages required by EPICS. The build program/scripts can also run it during the build process, but this will require you to enter your `sudo` passoword during execution, which limits the automation possibilities of the process. Note that not all of these packages are required for each detector driver or plugin, but it is simplest to install them all.

On windows, you may find most dependencies online:
* [git + tar](https://git-scm.com/download) - Make sure to select UNIX tools to get access to `tar`
* [perl](http://strawberryperl.com/)
* [make](mingw.org) - From MinGW you will need to get `make` and `wget`, as the EPICS build system uses Makefiles
* [Visual Studio](https://visualstudio.microsoft.com/downloads/) - On windows we use the Visual Studio compiler.
* [re2c](http://re2c.org/install/install.html)
* [python](https://www.python.org/downloads/) - Used by scripts + build programs (python 3.* required)

In both cases, make sure that these downloaded dependencies are in the system path. On linux, provided they were downloaded with the package manager, this should already be the case. On windows, this can be done by typing `Environment Variables` into the start bar, and selecting `Edit Environment Variables -> Path`. To check if each module is in the path, open a command prompt and type the program name. If you receive a message that it is not a known program or batch file, please check again if it is correctly placed in the Path.

### Building from source

Once dependencies have been installed, and are in the system path, the build process can proceed. You can compile EPICS and synApps sources in any way you choose, though we have developed a utility for simplifying the process in `installSynApps`.

To use this program, start by cloning its github repository. This can be done with:
```
git clone https://github.com/epicsNSLS2-deploy/installSynApps
```
on either Linux or Windows. If on Linux, you may want to take this time to enter the `scripts` directory and run the `dependencyInstall.sh` script as discussed in the earlier section. On windows, you must run the Visual Studio build environment setup script at this point, in the command prompt you will use to run the `installSynApps` program. Assuming a default installation of Visual Studio, this can be done with:
```
"C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Auxiliary\Build\vcvarsall.bat" x86_amd64
set MAKEFLAGS=-w
```
Keep in mind that the year will change depending on your version of Visual Studio.

Next, you may choose to either run the GUI based installer, or run everything through the command line.

**GUI Installer**

To start the GUI installer, enter the root installSynApps directory, and type `./installGUI.py` on Linux, and `python installGUI.py` on windows. This will open a window with several buttons, a log, and a panel describing a loaded install configuration. 

From here, you may edit any detail of the installation from the `Edit` tab at the top of the window. `Edit Install Config` allows you to choose which modules to clone and build, of which versions, and the install location. `Edit Injectors` allows you to edit what contents will be injected into certain configuration files, including `ADCore/iocBoot/commonPlugins.cmd`, `ADCore/iocBoot/commonPlugin_settings.req`, and more. Finally, `Edit Build Flags` allows you to enforce areaDetector build configuration flags through the installation programs. For example, if compiling with an external JPEG library rather than the one in ADSupport, simply write JPEG_EXTERNAL=YES into the `Edit Build Flags` window and press apply.