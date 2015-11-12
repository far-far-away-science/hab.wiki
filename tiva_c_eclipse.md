What you need to download:
* [GCC-ARM](https://launchpad.net/gcc-arm-embedded) look for "External downloads" and choose your OS tools
* [Eclipse CDT](http://www.eclipse.org/cdt/downloads.php) 
* [LMFlash](http://www.ti.com/tool/lmflashprogrammer) 
* [TI Tiva-C SDK](http://www.ti.com/tool/sw-ek-tm4c123gxl) 

1. Install all the tools.
2. Create new eclipse project.
3. Go to project settings / C/C++ Build / Settings
4. Configure Cross Settings (add "arm-none-eabi-" as prefix and point to your ARM GCC installation path)
![GCC Tools](https://github.com/usaguerrilla/hab/blob/master/images/tivac_eclipse/01-gcc-tools.PNG)
5. Add preprocessor definition for TI SDK (PART_TM4C123GH6PM, TARGET_IS_TM4C123_RB1)
![Preprocessor Definitions](https://github.com/usaguerrilla/hab/blob/master/images/tivac_eclipse/02-preprocessor-definitions.PNG)
6. Add include paths for TI SDK
![TI SDK Include Paths](https://github.com/usaguerrilla/hab/blob/master/images/tivac_eclipse/03-include-paths.PNG)
7. C Compiler miscellaneous flags (-mthumb -mcpu=cortex-m4 --specs=nosys.specs)
![C Compiler Miscellaneous Flags](https://github.com/usaguerrilla/hab/blob/master/images/tivac_eclipse/04-miscellaneous.PNG)
8. Add linker libraries
![Linker Libraries](https://github.com/usaguerrilla/hab/blob/master/images/tivac_eclipse/05-linker-libraries.PNG)
9. Linker miscellaneous flags (make sure to point to LD file and use forward slashes '/' as this is g++ is a unix tool)
![Linker Miscellaneous Flags](https://github.com/usaguerrilla/hab/blob/master/images/tivac_eclipse/06-linker-miscellaneous.PNG)
10. Add step to generate BIN file from ELF file so you can later upload it to device.
![ELF 2 BIN](https://github.com/usaguerrilla/hab/blob/master/images/tivac_eclipse/07-elf-2-bin.PNG)
11. Set project output file extension to be ELF
![Project Output File Extension](https://github.com/usaguerrilla/hab/blob/master/images/tivac_eclipse/08-project-output-file-extension.PNG)
12. Now you can build and upload results of your labor to Tiva-C device using LMFlash GUI tool (or configure eclipse to do it for you)