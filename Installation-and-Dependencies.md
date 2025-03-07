**To run the Python source**, you need to have installed the modules shown in the '[requirements.txt](https://github.com/g4ixt/QtTinySA/blob/main/src/requirements.txt)' file.  These are normally available from the repository.
   
You may also need to add the Qt5 SQLite 3 database driver (libqt5sql5-sqlite) and Python3 bindings for QT5's SQL Module.
  
If you get a serial exception on startup, add your username to the 'dialout' group. Startup errors relating to the configuration file (database) may occur if your version of 'platformdirs' is old (e.g. as in the Ubuntu 22.04LTS repository).

**To use the Ubuntu 24.04+ executable** from the [releases folder](https://github.com/g4ixt/QtTinySA/releases):
  
Select the latest release and download 'QtTinySA.tar.gz'.  Extract it and the configuration database QtTSAprefs.db to your desired folder.
Run the 'QtTinySA' app - it will copy the configuration database to a local .config folder.
  
**Windows (win- zip file) and macOS (mac- zip file) **are similar
