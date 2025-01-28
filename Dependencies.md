Install from your repository:

altgraph  
numpy  
platformdirs (version 4.2.0 or later)  
PyOpenGL==3.1.1a1  
PyQt5==5.15.10  
PyQt5-sip  
pyqtgraph  
pyserial  
pillow==11.1.0  (for macOS)
   
You may need to add the Qt5 SQLite 3 database driver (libqt5sql5-sqlite) and Python3 bindings for QT5's SQL Module.   
  
If you get a serial exception on startup, add your username to the 'dialout' group. Startup errors relating to the configuration file (database) may occur if your version of 'platformdirs' is old (e.g. as in the Ubuntu 22.04LTS repository).