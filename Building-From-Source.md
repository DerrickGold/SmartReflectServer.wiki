#Building From Source
Instructions on how to build the necessary software.

##Dependencies
The following packages are required to build the server and supplied plugins. These can be obtained through apt-get:
* uuid-dev
* libwebsockets 1.7 (may need to be built from source if 1.7 is not available in repository)

##Building PluginDaemon
Enter PluginDaemon directory in terminal and run the following commands:

    mkdir build
    cd build
    cmake ..
    make

##Building DaemonCom
Enter DaemonCom directory in terminal and run the following commands:

    mkdir build
    cd build
    cmake ..
    make
