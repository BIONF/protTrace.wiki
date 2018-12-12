If you don't want to bother installing protTrace with its dependencies on your local machine, you can make use of the protTrace Virtual Machine. The only thing that you will need to do is to install the virtual machine software and you are ready to go. 

# Table of Contents
* [Installing the Virtual Machine](#Install-the-Virtual-Box)
* [Download VM files](#Download-VM-files)
* [Setting up protTrace VM](#Setting-up-protTrace-VM)
  * [Adding the VM to your system](#Adding-the-VM-to-your-system)
  * [Setting up a new protTrace VM](#Setting-up-a-new-protTrace-VM)
* [Running the protTrace VM](#Running-the-protTrace-VM)
  * [VM Login](#VM-Login)
  * [Running protTrace](#Running-protTrace)

## Install the Virtual Box 
1. Open the [Virtual Box Home page](https://virtualbox.org) ![Alt Text](images/VM-1.png "Home page of the Virtual Box project")**Figure 1 - Homepage of the Virtual Box project**
1. Move to the Download page and download the virtual box that fits your operation system ![Alt Text](images/VM-2.png "Download page of the Virtual Box project")**Figure 2 - Download area of the Virtual Box project**
1. Follow the installation guide lines to have the Virtual Box software installed on your system. Once this has been accomplished, start the software. You will be presented with something that looks like the following welcome screen ![Alt Text](images/VM-3.png "Download page of the Virtual Box project")**Figure 3 - Start screen of the Virtual Box software on Mac OSX**
## Download VM files
Currently, we offer the protTrace VM in two flavors:
   1. **protTrace**
      * This VM is ready to go. It has all dependencies installed, and comes equipped with the OMA ortholog groups, the corresponding protein sequences, and a local version of the PFAM database (v32.0). Note, the total download size of the VM files is **14 GB**. 
      * Click [HERE to start the download](https://applbio.biologie.uni-frankfurt.de/download/protTrace-VM/protTrace.tar.gz). Alternatively, you can use  [wget](https://www.geeksforgeeks.org/wget-command-linuxunix/):  ````wget https://applbio.biologie.uni-frankfurt.de/download/protTrace-VM/protTrace.tar.gz````
      * Once the download has completed, unpack and decompress the tar archive, e.g. by typing ````tar -xzf protTrace.tar.gz````
   1. **protTraceLean**
      * This VM contains protTrace together with all dependencies. You will only need to download the OMA ortholog groups, the corresponding protein sequences, and the PFAM database. The download size of the VM files is about 6 GB. 
      * Click [HERE to start the download](https://applbio.biologie.uni-frankfurt.de/download/protTrace-VM/protTraceLean.tar.gz).  Alternatively, you can use [wget](https://www.geeksforgeeks.org/wget-command-linuxunix/): ````wget https://applbio.biologie.uni-frankfurt.de/download/protTrace-VM/protTraceLean.tar.gz````
      * Once the download has completed, unpack and decompress the tar archive, e.g. by typing ````tar -xzf protTraceLean.tar.gz````
## Setting up protTrace VM
### Adding the VM to your system
You now have the option to simply add the VM to your system. By doing so, you will not be able to configure the VM yourself.
1. Choose the option _Add..._ from the _Machine..._ menu ![Alt Text](images/VM-4a.png "Adding the VM")**Figure 4 - Adding the VM to your system**
1. Select either the protTrace.vbox or the protTraceLean.vbox file from the VM directory you have downloaded ![Alt Text](images/VM-5a.png "Adding the VM")**Figure 5 - Adding the VM to your system**

### Setting up a new protTrace VM
Alternatively, you can set up a new Virtual Machine and use only the virtual disk distributed by us. By doing so, you have full control over the VM you build.
1. Give the VM a name. We suggest _protTrace_, select _linux_ as the operating system and hit _Continue_![Alt Text](images/VM-4.png "Setting up the VM")**Figure 6 - Initial configuration of the VM: Name of the VM and operating system**
1. Set the RAM for your VM. In the example we give 2 GB of RAM to our instance ![Alt Text](images/VM-5.png "Setting up the VM")**Figure 7 - Initial configuration of the VM: RAM**
1. Specify the virtual hard disk for your VM. Use here the file, which you have downloaded from the web site, either _protTraceLean.vdi_ or _protTrace.vdi_. ![Alt Text](images/VM-6.png "Setting up the VM")**Figure 7 - Initial configuration of the VM: Virtual Hard Disk**

## Running the protTrace VM
Once you have completed either of the two steps outlined above, you are now ready to start your VM
![Alt Text](images/VM-7.png "Setting up the VM")**Figure 8 - Initial configuration of the VM is now complete.** Upon hitting the _start_ button, you can start your machine.
### VM Login
* **User name:** prottrace
* **User password:** prottrace
* **root password:** prottrace
1. Upon startup of Linux in the VM, you will be automatically logged in as the user _prottrace_. ![Alt Text](images/VM-8.png "The protTrace VM")**Figure 9 - The VM in action**
1. The command line ![Alt Text](images/VM-9.png "The terminal in VM")**Figure 10 - Open a terminal in the VM by clicking on the terminal icon.**
### Running protTrace
1. Testing the installation and creating the config file. 
   1. If you have downloaded the protTrace VM, issue the following command from within the protTrace directory: ````perl bin/create_conf.pl -name=prog.config````. 
   1. If you have downloaded the protTraceLean VM, then you will have to download the OMA ortholog groups and the Pfam database prior to using protTrace. Isssue the following command from within the protTrace directory: ````perl bin/create_conf.pl -name=prog.config -getOMA -getPfam````  ![Alt Text](images/VM-10.png "Creating the protTrace config file")**Figure 11 - Use the script _create_conf.pl_ to test your installation, and to create the config file for the protTrace run.**
1. Running protTrace using the example file _test.id_ ![Alt Text](images/VM-11.png "running protTrace")**Figure 12 - The command to run protTrace from the _toy_examples_ directory.** The output will be stored in the Output directory one level above.


