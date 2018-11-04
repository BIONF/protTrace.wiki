# Setting up the Environment
We assume that you are reasonably familiar with using command lines in a terminal. The most straightforward way of setting up the environment is the use of the Conda package management system that is distributed via the [Anaconda Cloud](https://anaconda.org/). There are many other options to set up your environment, but the Conda package management systems is particularly user friendly, especially when you have no administrator privileges on your system.

## Installation of the Conda package management system

When you visit the [Conda website](https://docs.anaconda.com/anaconda/install/) you will be presented with an easy-to-follow guideline of how to install the Conda package manager (Figure 1)

[[images/Anaconda.png|test]]

**Figure 1 - The Anaconda installation page**

Click on the appropriate link that matches your operation system. This will bring you to a page from which you can select a graphical installer (Figure 2).

![alt text](https://github.com/BIONF/protTrace/wiki/images/Anaconda-nextstep.png "Logo Title Text 1")

**Figure 2 - Screenshot of the graphical installer web page for Anaconda**. Make sure to select the installer for the Python 2.7 version.

Once you have downloaded the graphical installer, it will guide you through the installation. If the installation was successful, you should be able to access *conda*  from within a terminal. Check this out by opening a terminal and type

```
conda info
```

This should provide you with some information about the *conda*  installation.

### Adding bioconda as a default channel

```
conda config --add channels bioconda
```
### Create a conda environment for protTrace
It is sometimes helpful to generate an environment for a software package where all dependencies are installed. In the example code, we name the environment protTrace, but you can use any other name.
```
conda create -name protTrace python=2.7
```
Once the environment has been created, make sure to activate each time you plan to use protTrace.
```
source activate protTrace
```

## Installation of the accessory programs
Once you have the Conda package manager installed, proceed with the following steps to install the accessory software. For the Conda packages, simply copy the commands into your terminal and hit enter. **Note:** We assume that you have added [Bioconda](https://bioconda.github.io/|bioconda) as a default channel. If this is not the case, add the option 
```
-c bioconda
``` 
to each of the commands below.

### Dendropy
**The [[https://www.dendropy.org/|dendropy]] package**

```
conda install dendropy
```

### MAFFT

```
conda install mafft
```
### NCBI Blast
```
conda install blast
```

### HMMER
```
conda install hmmer
```

### IQTREE
```
conda install iqtree
```
  * In case you get an error message about a missing *libomp*, just install the missing dependency
     * **MacOS**  
        * using the MacOS package manager [[https://brew.sh/|homebrew]]. If you have homebrew installed on your system, just type<code>brew install libomp</code> Otherwise, follow the the installation guidelines for homebrew first
  * **Ubuntu**
     * <code>sudo apt install libomp-dev</code>
  * Either of the two should fix your problem. Of course, you can use any other method to install libomp on your system

### HaMStR (optional)
ProtTrace allows the use of orthologs predicted with HaMStR. Download the [HaMStR package](https://github.com/BIONF/hamstr|HaMStR) from GitHub and follow the installation instructions. We recommend this step only for more experienced users, and you can add the HaMStR option at any time later.