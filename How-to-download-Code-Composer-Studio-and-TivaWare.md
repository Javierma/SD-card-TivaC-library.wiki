# Code Composer Studio (CCS)
You will need this Texas Instruments software or others like Keil in order to code. In this case, the project is uploaded in a way that could be downloaded and imported in CCS
* Download: Downloads are available at [http://software-dl.ti.com/ccs/esd/documents/ccs_downloads.html](http://software-dl.ti.com/ccs/esd/documents/ccs_downloads.html)
* Availability: It is available for Windows, Mac Os and Linux.

# TivaWare
This is a Texas Instruments library that has, among many other things, definitions of the different memory registers and bit masks that will ease your code development. Note that and account is required for downloading the software. 
* Download: Downloads are available at [http://www.ti.com/tool/SW-TM4C](http://www.ti.com/tool/SW-TM4C)
* Availability: It is an executable file prepared to be installed in Windows. If you are a Mac Os user, follow the next steps:
  1. Download the executable file, saving it in any directory as there is no need of a specific location
  2. Open a terminal window (Applications -> Other -> Terminal)
  3. Go to the directory where the downloaded file was saved (i.e. Downloads). If you don't know where it is   located, right-click on the downloaded file and click on 'Get Info'. The dots between directories have to be substituted by / in terminal
  4. Once in the directory, execute the command unzip filename.exe. Remember where you unzip the executable as you will need to link it inside your project's properties.
  5. Now you are ready to use TivaWare in your projects.
