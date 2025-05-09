# Setup and Installation

**INSTALL OPTION 1: Use Conda (recommended)**
1. Create a new conda env
```bash
conda create --name qgis_env python=3.11
conda activate qgis_env
```
2. Install QGIS
```bash
conda install -c conda-forge qgis
```
3. Clone this repository
```bash
git clone git@github.com:umfieldrobotics/ShipwreckSeekerQGISPlugin.git
```
3. Install requirements
```bash
pip install -r requirements.txt
```

4. Run qgis
```bash
qgis
```

**INSTALL OPTION 2: Install requirements using previous QGIS Installation**

Locate the qgis version of pip and install dependencies. 

If you're using a Mac, the command may look like the following:

```bash
/Applications/QGIS.app/Contents/MacOS/bin/pip3 install --upgrade -r requirements.txt
```

If you're using a Linux machine, the QGIS version of python typically inherits from the root user. You can install the requirements in the root user's workspace (not recommeneded):

```bash
sudo su
apt install python3-pip
pip3 install -r requirements.txt
```

## Build the Plugin

Make sure PyQt5 is installed if on Linux and scipy is installed if on Mac.

```bash
On Linux: pip install PyQt5
On Mac: conda install -c conda-forge scipy
```

Run the create script.

```bash
python3 create_plugin.py
```

This should create a tar.gz file in the `<repository_root>/dist` folder. To load the plugin, open QGIS and go to `Plugins` -> `Manage and Install Plugins...` -> `Install from ZIP` and input the file that was just created. Then go to the  `Installed` tab, and toggle the `Shipwreck Seeker Plugin` off and on to activate it. 

## Usage
To use the plugin, go to `Raster` -> `Shipwreck Seeker Menu` -> `Shipwreck Seeker`.

