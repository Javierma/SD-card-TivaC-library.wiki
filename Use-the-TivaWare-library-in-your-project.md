In order to be able to fully use the code available, it is required to make use of the TivaWare library. It is explained here what must be done to meet the requirements:
 1. In CCS, right click on your project folder and click on "Properties"
 2. In Build -> ARM Compiler -> Include options, Add dir to #include search path section, click on the icon with a +
 3. A new window will be opened. Click on Browse... and navigate to the TivaWare directory
 4. Select the TivaWare directory and click "Open". Next, click Ok
 5. In ARM Linker -> Filter Search Path, Include library file or command file as input, click on the icon with a + and browse to the driverlib.lib file. It should be located in path_to_TivaWare/driverlib/ccs/Debug/driverlib.lib
 6. Once added, click on "Apply and close"
 7. Now you should be able to use TivaWare 