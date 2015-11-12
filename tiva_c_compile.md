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
