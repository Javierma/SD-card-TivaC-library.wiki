Here are some possible questions and their anwers:

1. **What is the difference between LONG_NAME and SHORT_NAME as parameter in get_files_and_dirs()?** <br>
LONG_NAME saves the filename set by the user, whereas SHORT_NAME saves a filename in a format compatible with old Operating Systems, which is automatically created. For example, if a user created a file named testing_file.txt, LONG_NAME would read testing_file.txt and SHORT_NAME would read something like TESTING~TXT

2. **Does the code detect System files, hidden files or others?** <br>
No, the code saves the information of regular files and directories and simply ignore the other ones. If you are interested in saving the information of special files, you can modify the get_files_and_dirs function to avoid checking if it is a system file or do something different if so.

3. **Where can I learn more of FAT32?** <br>
There are two links that I recommend for that purpose:
    - [https://www.pjrc.com/tech/8051/ide/fat32.html](https://www.pjrc.com/tech/8051/ide/fat32.html) for reading short names and understanding how the FAT32 system works
    - [https://en.wikipedia.org/wiki/Design_of_the_FAT_file_system#VFAT](https://en.wikipedia.org/wiki/Design_of_the_FAT_file_system#VFAT) for reading long filenames

4. **I am using the Nokia5110 library or any other and I have problems using some ports or pins** <br>
This SD card library comes with some code to initialise the SSI to be used to read and interact with the SD card that initialises a port and configure some of its pins. Make sure you are not using the same pin for two different purposes or that the initialisation stops the clock of a different port, although that is not suppose to happen. To solve these possible errors, go to the appropriate startSSI function and check SYSCTL_RCGC2_R for the clock and the following lines for the port configuration.

5. **I am using the Nokia5110 library and I have a compilation error. What can be the cause of the problem?** <br>
If you are using both libraries, make sure to rename the startSSI functions and SSI constants to, for example, sd_startSSI and SD_SSI as the Nokia Library have the same constants and functions. Once the change is done, you should be able to compile the code unless there is any other mistake(s).

6. **I have added some code and suddenly I cannot read the SD card or a file in it. What may be wrong?** <br>
This problem happens due to the stack size. If no stack size is set, at some point a global variable may be reset, becoming unable to continue reading the card or a file. To solve this problem, go to the project properties (right click on the project name -> Properties) -> ARM Linker -> Basic Options -> Set C system stack size and write the corresponding value in bytes, applying and closing when done. To know which value to set, bear in mind that the structure and global variables for this code occupy around 12000 bytes.