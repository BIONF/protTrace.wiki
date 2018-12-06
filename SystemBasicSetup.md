# Setting up the base layer 
## Installing the basic tool box for software compilation
To install protTrace with all its dependencies, you will require a number of basic software such as the programs _make_, _gcc_, and _wget_. If these programs are not available on your system, it is considerably straightforward to install them using the following commands. Note, you will need to have root privileges on your system. If this is not the case, then please ask your systems administrator for help.
### Installation under linux
````
sudo apt-get update
sudo apt-get install make
sudo apt-get install gcc
````
Alternatively, you can try (without root privileges)
````
conda install gxx_linux-64
````
### Installation under Mac OS
All programs should be distributed with the [Xcode package](https://www.youtube.com/watch?v=g-Lsk7ypjDI)
## Installing missing perl modules
Installing perl moduls is easy. Simply use the the command _cpan_ for this purpose.