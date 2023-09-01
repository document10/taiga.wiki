# Building the binary
If there is no suitable binary provided for your system or you are contributing to TAIGA and want to test the binary,you can manually compile the binary yourself.This page provides all steps needed for compiling the binary for your system.
# Dependencies
Building the script will require both the base dependencies (`sudo`,`pciutils`) as well as the source dependencies (dependencies needed to run TAIGA in script form).Please check the Running from binary and Running from source sections to see how to install those dependencies.
# `pyinstaller`
[Pyinstaller](http://www.pyinstaller.org/) is being used to compile the binary.Pyinstaller is managed through `pip` (just like `simple-term-menu`) and also has dependencies of its own.Check the [Requirements](https://pyinstaller.org/en/stable/requirements.html#pyinstaller-requirements) page to see what libraries and apps are needed to run Pyinstaller correctly.
## Using virtual environments (recommended)
Just like `simple-term-menu`,pyinstaller is best installed in a virtual environment using these commands:
```sh
python3 -m venv $(pwd)
bin/pip install --upgrade pip
bin/pip install pyinstaller
```
You can also use the [create_env.sh](https://github.com/document10/taiga/blob/master/scripts/create_env.sh) from the scripts directory to create a virtual environment suitable for running TAIGA as well as compiling the binary.
```sh
cd scripts
sh create_env.sh
```
## Using pip (not recommended)
To install `pyinstaller` you can use either one of these commands:
```sh
sudo pip install pyinstaller
```
or 
```sh
pip install --user pyinstaller
```
Keep in mind that if your distro uses [PEP 668](https://peps.python.org/pep-0668/) this method won't be possible and you will need to add the `--break-system-packages` option.  
**WARNING:This method is not recommended since it can cause problems with other applications.Use virtual environments instead.**  
# Compiling the binary
Users should use the [build_from_env.sh](https://github.com/document10/taiga/blob/master/scripts/build_from_env.sh) script to compile the binary.The script will compile TAIGA using special options and also clean up the folder from compilation artifacts.
```sh
cd scripts
sh build_from_env.sh
```
After the binary is compiled,use the Running from binary instructions to run TAIGA.
