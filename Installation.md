## **Tools**
Here is a list of tools needed for proper synthesis and simulation:

1. Intel FPGA Quartus 16.0.0
2. Synopsys vcs-mx 

## **Project Dependencies**
Programs and libraries required for installation:

1. git
2. cmake
3. swig
4. doxygen
5. python-sphinx
6. uuid
7. json-c 
8. Veriloggen (To install see on https://github.com/PyHDI/veriloggen)
9. Oracle JDK >= 8

### Command for installation of dependencies

#### Ubuntu 18.04
`sudo apt-get install git cmake swig doxygen python-sphinx libjson-c-dev uuid-dev`

#### Fedora 27
`sudo dnf install git cmake swig doxygen python-sphinx json-c-devel uuid-devel`

### Repository

Clone the READY repository with all dependencies
```
mkdir $HOME/workspace
cd $HOME/workspace
git clone https://github.com/ComputerArchitectureUFV/ready.git --recursive
```

### READY Installation

```
cd $HOME/workspace/ready/scripts
mkdir ../installation
./install.sh --prefix=../installation
```
### READY Configure
Edit the environment variables required after installation:
1. In the $HOME/workspace/ready/fdam/scripts/setup.fdam file edit: SR_503_RELEASE_DIR(Note: Required only for synthesis).
2. In the $HOME/workspace/reay/fdam/scripts/setup.eda file edit: VCS_HOME, QUARTUS_HOME, SNPSLMD_LICENSE_FILE and LM_LICENSE_FILE.
