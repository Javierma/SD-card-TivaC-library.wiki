There are a few steps required to be able to run the code. Although the main.c file is written so as to almost compile and run only, it may not be understandable enough, so here I copy the original example:

    #include "sdcard.h"
    #include <stdio.h>
    
    int main(void)
    {
            startSSI3();
	    GPIO_PORTD_DIR_R &= ~0x40; //Set PD6 as input
	    uint8_t continue_prog=0;
	    while(continue_prog == 0)
	    {
	        char read = GPIO_PORTD_DATA_R&0x40;
	        if(read == 0x00)
	        {
	            continue_prog=1;
	        }
	    }

	    SysTick_Wait50ms(40);
	    initialise_sd(SSI3);
	    cs_high(SSI3);
	    change_speed(SSI3);
	    cs_low(SSI3);
	    read_first_sector(SSI3);
	    read_disk_data(SSI3);
	    long next_cluster=get_root_dir_first_cluster();
	    do
	    {
		next_cluster=get_files_and_dirs(next_cluster,LONG_NAME,GET_SUBDIRS,SSI3);
	    }while(next_cluster!=0x0FFFFFFF && next_cluster!=0xFFFFFFFF);
	    printf("\nDirs and files listed\n\n");

            //See an alternative below
	    next_cluster=get_first_cluster(1);
	    do
	    {
		next_cluster=open_file(next_cluster,SSI3);
	    }while(next_cluster!=0x0FFFFFFF && next_cluster!=0xFFFFFFFF);

            //Alternative that allows opening a file by specifying a name. With this, get_first_cluster is not necessary
	    /*
	    do
	    {
	        //next_cluster = open_file_by_name("Filename.txt", SSI3);
            }while(next_cluster!=0x0FFFFFFF && next_cluster!=0xFFFFFFFF);
	    */
	    return 0;
    }

Why does it have to be like the example?

1. **startSSI3()** -> First, we need to configure the pins for SSI. For the TM4C board you can use any SSI 0 to 3 so if, for example, you wish to use SSI0, use startSSI0() instead.

2. **while block** -> If the SD card adapter has a Card Detector (CD) pin, it is recommended to make use of it in order to wait until a card is inserted, so the next blocks are not run until required and stability increases. Note: Using a pin of the SSI used port saves code, so it is recommended to have a look to the startSSI code to see which one is used.

3. **initialise_sd(SSI3)** -> The SD card requires an initialization in order to read from it using the SPI protocol

4. **cs_high(SSI3)** -> Set the Chip Select (CS) pin to 1

5. **change_speed(SSI3)** -> Once the SD card was initialized, change the communication speed

6. **cs_low(SSI3)** -> Set the CS pin to low (0)

7. **read_first_sector(SSI3)** -> Checks the SD card has the FAT32 file system, gets the number of sectors and the starting address

8. **read_disk_data(SSI3)** -> Reads the necessary data in order to access memory addresses that will be used to locate, files, directories and read file data.

9. **get_root_dir_first_cluster()** -> Gets the root cluster, or where to start to look for the files and directories available on the SD card

10. **get_files_and_dirs()** -> Reads the SD card and add the found files and directories in a structure called file_dir. This function has to be called in order to be able to open any of the files found later. As it is not possible to read all sectors at once, a while or a do-while clause is needed for this purpose.

11. **get_first_cluster(5)** -> Gets the first cluster (location) of the file. The number between the parentheses is the position in the structure, so depending on where the file is located the position will vary. Note: If the file will be opened by specifying its name, this function will not have to be called.

12a. **open_file(next_cluster, SSI3)** -> Opens a section of the file, which address is specified in next_cluster. As the file cannot be fully opened at once, you need a while or a do-while to read the file by sectors. **Important note: Any file which is not of txt type requires a processing that is not available or done in this code.**

12b. **open_file_by_name("filename with extension, i.e. filename.txt", SSI3)** -> Opens a file by specifying its name. As the file cannot be fully opened at once, you need a while or a do-while to read the file by sectors. **Important notes: Any file which is not of txt type requires a processing that is not available or done in this code. Besides, special characters like á will not work for now and have to be written like \xa1.**