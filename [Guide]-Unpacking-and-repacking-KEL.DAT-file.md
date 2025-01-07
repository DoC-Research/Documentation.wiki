1. Download the latest release of WhiteBinTools 7z file from here:
<br>https://github.com/Surihix/WhiteBinTools/releases


2. Right click on the downloaded 7z file and select properties. then in the bottom of the properties window, untick the Unblock checkbox and click on the Ok button.


3. Now extract this 7z file with winrar or 7zip software and you will get the WhiteBinTools program


4. Dump the files stored in your Dirge of Cerberus iso file, to a new empty folder on your PC. optionally you can use Apache3 tool and follow the fifth and sixth steps mentioned in this [guide](https://github.com/DoC-Research/Documentation/wiki/%5BGuide%5D-Rebuilding-Game-iso-with-modified-files). the Apache3 tool is included in the _**ps2_iso_rebuild_tools.7z**_ file linked in that guide above.


5. Among the dumped iso files, locate "FILELIST.BIN" and "KEL.DAT" files and copy/move them to a new folder.


6. Copy the extracted WhiteBinTools program into this same folder.

<br>

### Unpacking
* Open a terminal in the folder where you copied the WhiteBinTools program and run the program with the following arguments:
<br>``WhiteBinTools -ff131 -u "FILELIST.BIN" "KEL.DAT"``


* This should begin unpacking the files from the KEL.DAT file into a "_KEL.DAT" folder and once its done unpacking, you will get a "Finished unpacking" message on the terminal.


### Repacking
* In the same folder where you have the WhiteBinTools program, the unpacked "_KEL.DAT" folder and the "FILELIST.BIN" file, run the WhiteBinTools program with the following arguments:
<br>``WhiteBinTools -ff131 -r "FILELIST.BIN" "_KEL.DAT"``


* This should begin repacking the files from the "_KEL.DAT" folder into a new "KEL.DAT" file and once its done repacking, you will get a "Finished repacking" message on the terminal.