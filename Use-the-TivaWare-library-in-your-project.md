In order to be able to fully use the code available, it is required to make use of the TivaWare library. It is explained here what must be done to meet the requirements:
 1. In CCS, right click on your project folder and click on "Properties"
![](https://i.imgur.com/T8Y879q.png)

 2. In Build -> ARM Compiler -> Include options, Add dir to #include search path section, click on the icon with a +
![](https://i.imgur.com/Ak9vuMw.png)

 3. A new window will be opened. Click on Browse... and navigate to the TivaWare directory
![](https://i.imgur.com/zbuPrDj.png)

 4. Select the TivaWare directory and click "Open". Next, click Ok
![](https://i.imgur.com/yz0vsXk.png)

 5. In ARM Linker -> Basic options,set the value in bytes for the stack size. Bear in mind that for this project a value of around 12000 bytes is recommended, supposing you not add another global variables that may required increasing its size.
![](https://i.imgur.com/Fdc4tYU.png)

 6. In ARM Linker -> Filter Search Path, Include library file or command file as input, click on the icon with a + and browse to the driverlib.lib file. It should be located in path_to_TivaWare/driverlib/ccs/Debug/driverlib.lib
![](https://i.imgur.com/oRlVVMc.png)

 7. Once added, click on "Apply and close"
![](https://i.imgur.com/JGyUoDV.png)

 8. Now you should be able to use TivaWare 
![](https://i.imgur.com/Wuaf9GF.png)