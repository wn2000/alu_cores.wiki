# FAQs

## How do I use these updated cores in "One saUCE" (**ALU 1.0 ONLY**)?
### Short Answer
1. Put the `.so` file inside `content/retrofe/cores` folder.
2. Go into `content/retrofe/launchers.linux` folder, edit `mame.conf` or `fbneo.conf` by replacing the old `.so` filename with the new `.so` filename.

### Long Answer
1. Put the `.so` file inside `content/retrofe/cores` folder.
2. Edit the corresponding launcher in `content/retrofe/launchers.linux` to use the updated core.
   - For example, if you are updating the `mame2003_plus` core, edit the `mame.conf` file with a text editor.  
     It should read something like this:
     ```
     executable = runlauncher.sh
     arguments = retroarch /tmp/mame2003_plus_libretro_20210121.so "%ITEM_FILEPATH%" "%ITEM_DIRECTORY%/../medium_artwork/bezel"
     ```  
     Notice the `mame2003_plus_libretro_20210121.so` part, replace it with the updated `.so` file name.
   - But how do I know which `.conf` file to edit?  
     Go into the `content/retrofe/collections` folder and find the game collection in question, e.g., `MAME`.  
     Inside each collection, there is a `settings.conf` file, which reads something like:
     ```
     ...
     launcher = %ITEM_COLLECTION_NAME%
     ...
     ```
     That tells the program to look for the file `%ITEM_COLLECTION_NAME%.conf` inside the `content/retrofe/launchers.linux` folder, where `%ITEM_COLLECTION_NAME%` is replaced by the actual collection name (case insensitive). So if the collection is `MAME`, it'll look for `mame.conf`.
   - It's also possible to have game-specific launchers. In this case, check files inside the `launchers` folder within each collection.  
     For example, if there's a file `content/retrofe/collections/MAME/launchers/ms4plus.conf` that reads
     ```
     fbneo
     ```
     That tells the program when launching the game `ms4plus`, it should look for `fbneo.conf` inside the `content/retrofe/launchers.linux` folder to figure out what core to use.

## When building a UCE using the mame core, where should I put samples/cheats files?
### Short Answer
1. Put a file `hiscore.dat` in the `roms` folder, can be a zero-sized file, although some games may require a valid `hiscore.dat` to correctly save hi-scores.
2. Put `cheat.dat` and samples file inside the `roms` folder according to the following layout, using `galaga` as an example:
   ```
   roms
   ├── cheat.dat
   ├── galaga.zip
   ├── hiscore.dat
   └── samples
       └── galaga.zip
   ```
3. Build the UCE as usual. You may need a Linux UCE builder to achieve the required folder layout.

### Long Answer
TBD

## When building a UCE, how do I change default "Core Options"?
TBD

## How can I build my own cores?
### Method 1: QEmu based virtual machine
[Greg Meyer](https://github.com/gm2552) has a nice tutorial on setting up a Cortex-A53 Linux system which is compatible with the Legends system:  
https://github.com/gm2552/alu-qemu-dev  
Once it's up and running, you can simply clone a core's repository, and do a native build.  
The drawback of this method is that the QEmu based VM runs quite slow.

### Method 2: Get RK3328 based hardware and install Linux
This is similar to method 1 except using a physical RK3328 device.

### Method 3: Cross-compiling
Set up a cross-compiling environment to build a compatible library from your host OS.
I'm not an expert on this. Contribution welcome!
