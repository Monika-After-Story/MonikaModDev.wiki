Hi there! If you have been directed to this page, it means we need something from you to help investigate something. See below for instructions on how to access a particular file.

## Terms
* MAS Install - the directory where you have DDLC and MAS installed. The `DDLC.exe` file will be located here.

# Filelist
* [`aff_log`](#aff_log)
* [`ev_dump`](#ev_dump)
* [`mas_log`](#mas_log)
* [`submod_log`](#submod_log)
* [`persistent`](#persistent)
* [`pnm`](#pnm)
* [`spj`](#spj)
* [`mfgen`](#mfgen)
* [`mfread`](#mfread)

# `aff_log`

This file contains an audit log of when affection is gained or loss. It also doubles as a session log.

This file will be located in the `log` folder of your MAS Install.

Example file path: `<MAS Install>/log/aff_log.log`

See [here](https://github.com/Monika-After-Story/MonikaModDev/wiki/FAQ#how-to-view-your-log-files) for more info on how to find this file.

[top](#filelist)
# `ev_dump`

This file contains session time, as well as summarized topic data, and minor topic statistics.

### Unstable
If you are running `unstable`, then this file will be generated in your MAS Install folder. 

### Normal
If you are **not** running `unstable`, then you will need to do the following steps:
1. Create an empty text file called `givedata.txt` in your MAS Install folder.
2. Launch and close MAS.
3. The file should be generated in your MAS Install folder.

Example file path: `<MAS Install>/ev_dump.log`

[top](#filelist)
# `mas_log`

This file contains general messages logged by various MAS-specific code.

This file will be located in the `log` folder of your MAS Install.

Example file path: `<MAS Install>/log/mas_log.log`

See [here](https://github.com/Monika-After-Story/MonikaModDev/wiki/FAQ#how-to-view-your-log-files) for more info on how to find this file.

[top](#filelist)
# `submod_log`

This file contains general messages logged by submods you have installed.
It will also report all submods that are installed (which are registered by the submod framework), along with their version number.

This file will be located in the `log` folder of your MAS Install.

Example file path: `<MAS Install>/log/submod_log.log`

See [here](https://github.com/Monika-After-Story/MonikaModDev/wiki/FAQ#how-to-view-your-log-files) for more info on how to find this file.

[top](#filelist)
# `persistent`

This file contains all of the data saved in MAS. It is very important.

See [here](https://github.com/Monika-After-Story/MonikaModDev/wiki/FAQ#i-want-to-back-up-my-persistent) for finding your `persistent`. If posting to github, you will need to zip the file first before attaching it to a github comment.

[top](#filelist)
# `pnm`

This file contains messages logged when piano songs are loaded.

This file will be located in the `log` folder of your MAS Install.

Example file path: `<MAS Install>/log/pnm.log`

See [here](https://github.com/Monika-After-Story/MonikaModDev/wiki/FAQ#how-to-view-your-log-files) for more info on how to find this file.

[top](#filelist)
# `spj`

This file contains messages logged when spritepacks are loaded.

This file will be located in the `log` folder of your MAS Install.

Example file path: `<MAS Install>/log/spj.log`

See [here](https://github.com/Monika-After-Story/MonikaModDev/wiki/FAQ#how-to-view-your-log-files) for more info on how to find this file.

[top](#filelist)
# `mfgen`

This file contains messages logged when Monika turns herself into a file.

This file will be located in the `log` folder for your MAS Install.

Example file path: `<MAS Install>/log/mfgen.log`

See [here](https://github.com/Monika-After-Story/MonikaModDev/wiki/FAQ#how-to-view-your-log-files) for more info on how to find this file.

[top](#filelist)
# `mfread`

This file contains messages logged when Monika's file is returned to MAS.

This file will be located in the `log` folder for your MAS Install.

Example file path: `<MAS Install>/log/mfread.log`

See [here](https://github.com/Monika-After-Story/MonikaModDev/wiki/FAQ#how-to-view-your-log-files) for more info on how to find this file.

[top](#filelist)