[Return](https://github.com/epicsNSLS2-deploy/Deploy-Docs/wiki/Home)

# Creating a new areaDetector binary bundle

There are a series of steps required to create a new areaDetector binary bundle. 

### Setting up dev. environment

Before you begin building any source code, you must first set up your development environment by installing all required dependencies. On linux, the simplest way to do so is via the package manager. For example, on a debian based system, run the following in the terminal:
```
sudo apt install git wget python3 python3-tk
sudo python3 -m pip install distro
sudo apt install gcc g++ make perl
sudo apt install tar
```
The distro python module is used for the `installSynApps` integrated packager, and if this feature is not required then the module is optional.

In addition to these packages which are required for the building process, it is recommended to run the [dependencyInstall.sh](https://github.com/epicsNSLS2-deploy/installSynApps/blob/master/scripts/dependencyInstall.sh) script prior to building in order to collect all remaining apt packages required by EPICS. The build program/scripts can also run it during the build process, but this will require you to enter your `sudo` passoword during execution, which limits the automation possibilities of the process. Note that not all of these packages are required for each detector driver or plugin, but it is simplest to install them all.

On windows, you may find most dependencies online:
* [git + tar](https://git-scm.com/download) - Make sure to select UNIX tools to get access to `tar`
* [perl](http://strawberryperl.com/)
* [make](http://mingw.org) - From MinGW you will need to get `make` and `wget`, as the EPICS build system uses Makefiles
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

![installSynApps main window](https://github.com/epicsNSLS2-deploy/Deploy-Docs/blob/master/images/installGUI_main.png)

From here, you may edit any detail of the installation from the `Edit` tab at the top of the window. `Edit Install Config` allows you to choose which modules to clone and build, of which versions, and the install location. `Edit Injectors` allows you to edit what contents will be injected into certain configuration files, including `ADCore/iocBoot/commonPlugins.cmd`, `ADCore/iocBoot/commonPlugin_settings.req`, and more. Finally, `Edit Build Flags` allows you to enforce areaDetector build configuration flags through the installation programs. For example, if compiling with an external JPEG library rather than the one in ADSupport, simply write JPEG_EXTERNAL=YES into the `Edit Build Flags` window and press apply. 

If you wish to save any edits made to the Install Configuration, select `File -> Save As`, and give the new install configuration a name. You may also open an existing install configuration by selecting `Load Configuration`, or `File -> Open`.

In the `Edit` tab, there is also an option to toggle popup alerts, as well as a toggle which allows for running the `dependencyInstall.sh` script during the build process (Linux only - it will require a sudo password in the terminal).

You will also find options for setting the number of cores used during building, adding new modules, editing existing modules, setting package destination, and for running the build and package options.

Once the loaded install configuration is to your liking, you may press `Autorun` to execute the entirety of the build process, or execute each step individually with the appropriate options. The process runs in the following order: `Clone -> Update Releases -> Inject files -> Build`.

Provided all dependencies are in the system path, the build process should proceed successfully, and build EPICS Base, synApps, and areaDetector plus any selected drivers and plugins.

**CLI Installer**

If you prefer to run through the command line and not a GUI, you may use `installCLI.py`. Prior to running the script, enter the `configure/` directory in `installSynApps`, and edit all files within, according to your specifications. Most important is the `INSTALL_CONFIG` file, which defines which modules and which versions are to be built.

From there, simply run the script, and follow the instructions.

![installCLI](https://github.com/epicsNSLS2-deploy/Deploy-Docs/blob/master/images/installCLI.png)

At this point EPICS base, synApps, and areaDetector should be built on your local machine.

### Bundling

As of version R2-1 of `installSynApps`, a packager has been built into the program. It uses the same install configuration to know which items to package, and the location of the compiled binaries. After you have run the build process, set which modules you would like to package in the `Edit Install Config` window, set the package output directory if you would like (defaults to `./DEPLOYMENTS`), and then select 'Package'. The package should be outputted into the selected directory as a .tar.gz tarball.

The installSynApps integrated packager requires the python module `distro`. It can be installed with
```
python3 -m pip install distro
```
If it is not installed, you will see an error message displayed:
```
ERROR - Could not generate binary bundle, missing "distro" python module
```

For older versions of `installSynApps`, or without the integrated packager, or if you wish to have a dedicated packaging tool, you may use [ioc_deploy](https://github.com/epicsNSLS2-deploy/ioc_deploy). Instructions on usage can be found in the README of that repository.

### Unpacking

Once you have a release tarball generated by `installSynApps` or the `ioc_deploy` script, simply copy it to its desired destination, and untar with
```
tar -xvzf TARBALL_NAME.tgz
```
On windows, [7zip](https://www.7-zip.org/download.html) can be used for untarring.