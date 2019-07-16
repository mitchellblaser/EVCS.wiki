# Installation
Installing the EVCS is easier than ever. Compiling from source is so twelve minutes ago!

#### Using the installer

Navigate to `~/Binaries/EVCS-Install-1.0.0.exe`, Right Click the executable and click 'Run As Administrator'. Once it is open, put your preferred username and password (this is what you will use to log in to the system) and press Install!

Now, you might be wondering why we need Admin privileges... The answer is: Windows is dumb and to do some of the file manipulation stuff we need it or it will error out. Don't ask why.

Note: Administrator privileges are only required for the installer and not the actual solution once it has been installed.

If you're interested, you can check out the source for the installer in `~/Source/EVCSInstaller`, or follow the instructions below for a manual installation.



#### Installing manually (but still without compiling :)

If the installer fails (it shouldn't but just in case) or you're paranoid even though you can see the source code, here's how to do it manually.

1. Open the File Explorer and navigate to your Roaming directory by typing `%appdata%` in the address bar.
2. Make a new folder titled `EventSolutions`.
3. Inside the EventSolutions folder, make folders for the following items:
   1. `appdata`
   2. `clientstore`
   3. `equipmentstore`
   4. `hirestore`
   5. `settings`
   6. `userstore`
4. If you haven't downloaded the source code for the solution, that's okay, but you will need a couple of files. You can download them from the direct links (below)
   1. [icon.ico](https://raw.githubusercontent.com/mitchellblaser/EVCS/master/Source/assets/icon.ico)
   2. [EventSolutionsCatalogueSystem.exe](https://raw.githubusercontent.com/mitchellblaser/EVCS/master/Binaries/EventSolutionsCatalogueSystem.exe)
   3. [example_userstore.txt](https://raw.githubusercontent.com/mitchellblaser/EVCS/master/Source/example_userstore.txt)
5. Place both `icon.ico` and `EventSolutionsCatalogueSystem.exe` in the `appdata` folder you created in step 3:1.
6. Rename `example_userstore.txt` to `userstore.txt` and place it inside the `userstore` folder you created in Step 3:6.
7. Create a shortcut for the application by right-clicking on the desktop and clicking `New -> Shortcut`.
   1. Point the shortcut to `EventSolutionsCatalogueSystem.exe`
   2. Point the icon to `icon.ico`
   3. Call the icon `EVCS`
8. Yo​u​'re Done, and can now log in with the default user credentials: `user` and `password`. :thumbsup:



#### Installing Manually (with compiling)

If you like to make things complicated and have a copy of VS2015, you can use the solution directly through there, but you still have to set up the file structure manually if you don't want to use the installer.

1. Open the File Explorer and navigate to your Roaming directory by typing `%appdata%` in the address bar.
2. Make a new folder titled `EventSolutions`.
3. Inside the EventSolutions folder, make folders for the following items:
   1. `appdata`
   2. `clientstore`
   3. `equipmentstore`
   4. `hirestore`
   5. `settings`
   6. `userstore`
4. Copy `Source/example_userstore.txt` to the `userstore` folder you just created in step 3:6.
   1. Launch the solution and log in with the default credentials: `user` and `password`.