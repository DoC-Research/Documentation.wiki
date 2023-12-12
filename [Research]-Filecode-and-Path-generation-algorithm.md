The Filecode is a uint32 value that is present in the filelist for each file packed in the KEL.DAT archive. whenever the game tries to load a file, the code is read from the filelist to generate the virtual path of the file. with the filecode, the the game is able to determine the file's root folder name, the subfolder name, the file type and the index of the file when present in the subfolder.

For most of the files, there won't be a virtual path given in the filelist and so its important to generate the path with just the filecode. there is a file.txt file inside the KEL.DAT archive that contains all of the file paths inside the data folder. these paths in this text file can be used a reference or starting point to generate the virtual path. do note that the International Japan version of the game's archive doesn't have this particular text file. 

# Path Generation algorithm
The algorithm works by first getting the 32bit binary value of the filecode and parses the bits in specific amounts to get decimal values. these values hold all of the necessary info by which the path is generated. the amount of bits required to get a specific decimal value can vary depending on which root folder or subfolder the file belongs to or according to the file type. the only thing that is constant in the filecode's binary is the starting 8 bits which will give a value that denotes the main root folder of the file. anything after that is subject to change according to the file.
<br><br>As of now only the following file's filecode parsing info is given in this page:
- ``movie`` folder files
- ``event`` folder's text bin and script class files
- ``zone`` folder's text bin and script class files

## movie folder
Info will be added soon
## event folder
Info will be added soon
## zone folder
Info will be added soon