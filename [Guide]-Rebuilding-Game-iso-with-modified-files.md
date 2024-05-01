
* Download the **_ps2_iso_rebuild_tools.7z_** file from here:
<br>https://mega.nz/file/q15RUSgA#6bTBj-K-ZwuW6OcQOT43UTKCU8gRCeprX4wurHCTpRk


* Right click on the downloaded 7z file and select properties. then in the bottom of the properties window, untick the Unblock checkbox and click on the Ok button.


* Now extract the 7z file with winrar or 7zip software and you will get two folders. **Apache3** and **CDVD2**.


* Open the **_cdvdgen_** tool from the **CDVD2** folder, select "create a new project" and then "DVD-ROM Master Disc".


* Next open the **_Apache3_** tool from the **Apache3** folder and open your dirge cereberus iso file via the "File" option in this tool.


* A file tree should load inside this tool. right click on the NO_LABEL text (left side) and choose "Extract All". you will then be prompted to select a folder in which the iso data will be extracted. select the folder and click on the ok button.
(If you have already extracted the iso file before, then I would again recommend re extracting the iso file with Apache3 to ensure that the repacking process goes without any issues.)


* After the extraction is complete, you can now edit or modify any of the game data in the extracted iso folder.


* Once you are ready to build a iso file, go back to cdvdgen and in the "Directory" button (top left, will be already selected) drag n drop all the files and the folder from the extracted iso folder into the empty right area.
<br>This would create the disc's file tree and it should be as seen in this image.
<br>![img](https://raw.githubusercontent.com/DoC-Research/Documentation/main/images/disc_layout_img.png)


* Click on the "Layout" button and scroll down the list. ensure that the last two files are the game's ELF file and the SYSTEM.CNF file. 
<br>The ELF file in the image would be the SLUS_214.19 file and the order is top-down. if the order is different, then you can move around the files by clicking on the displayed file and then putting them above or below a file. 
<br>![img](https://github.com/DoC-Research/Documentation/blob/main/images/order_of_file_img.png)


* Next click on the "Volume" button (top left) and in the Disc Name, write your disc region ID. in this example so far, we are working the NTSC region of the game, so I would put "SLUS  21419". this has to match with the ELF file name but shouldn't contain the _ and the dot before the last two digits.

* For the Producer name, put "PLAYSTATION" and for the Copyright Holder, put "SQUARE ENIX". 

* In the License Area, select America or Japan according to your the disc region.


* After doing all of the above, click on "File" and select "Export iml file". save this iml file in a folder of your choice.


* Now in Apache3, open the "File" option, select "Create" and then select "ISO from iml file".


* Select the iml file we had saved, via `...` button in the "IML File Source" and after selecting the file, click on "Start". you will be prompted to select a location, where you want to save the new iso file and so select a folder of your choice. the iso building process will begin and once its complete, you will get a new iso image file containing your modified files.