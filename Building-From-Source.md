#Building From Source
Instructions on how to build the necessary software.

##Dependencies
The following packages are required to build the server and supplied plugins. These can be obtained through apt-get:
* uuid-dev
* libwebsockets 1.7 (may need to be built from source if 1.7 is not available in repository)

##Building
In the SmartReflectServer project folder, run the following commands:

    mkdir build
    cd build
    cmake ..
    make

Both DaemonCom (Command Line Interface for the Server API) and the SmartReflectServer PluginDaemon will be built.
