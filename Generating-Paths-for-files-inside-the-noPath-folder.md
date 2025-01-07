The Filecode is a uint32 value that is present in the filelist for each file packed in the KEL.DAT archive. whenever the game tries to load a file, the code is read from the filelist to generate the virtual path of the file. with the filecode, the game is able to determine the file's root folder name, the subfolder name, the file type and the index of the file when present in the subfolder.

For most of the files, there won't be a virtual path given in the filelist and so its important to generate the path with just the filecode. there is a file.txt file located inside the KEL.DAT archive and this contains all of the paths for files inside the data folder. do note that the International Japan version or the (JORG version) of the game's archive does not have this particular text file. 

# Path Generation
This small program (linked below), can generate the filepaths for all of these noPath files and this is achieved by using the filecode heavily to determine the correct virtual path that the game would use at runtime, when loading from the filelist.

- Download the latest release of DoCPathsGenerator, from here:
<br>https://github.com/Surihix/DoCPathsGenerator/releases

- The instructions for using the generator program can be found in the link below. if you have already unpacked the KEL.DAT file, then follow just the generator program's instructions:
<br>https://github.com/Surihix/DoCPathsGenerator/blob/master/Docs/ToolUsage.md