Welcome to the QtTinySA wiki.  **_currently being updated for v2.0_**

Installation Notes:

NB: Requires firmware 1.4.120 or newer.  For best scanning speed, firmware 1.4.177 or later is needed.

To use the Python programme, the following files are needed and must all be in the same directory folder:

QtTinySA.py  
QtTinySpectrum.py  
QtTinySApreferences.py  
QtTSAprefs.db  (but see below)  
tinySA.ico  
tinySAsmall.png  
tinySA.icns (on macOS)

_QtTinySA.py_  
_bands.ui_  
_fading.ui_  
_filebrowse.ui_  
_offset.ui_  
_pattern.ui_  
_phasenoise.ui_  
_settings.ui_  
_spectrum.ui_  
_tinySA.ico_  
_tinySAsmall.png_  
_tinySA.icns (on macOS)_  
_and the **modules** folder with all its contents_
  
The default configuration database 'QtTSAprefs.db' is copied to a user configuration directory when the programme is first run. The directory is determined by the Operating System but can be identified from the terminal logging messages, or from 'about' in QtTinySA.  It should be something like this:
  
/home/username/.config/QtTinySA  
_or in Windows 11:_
C:\Users\username\AppData\Local\QtTinySA  
_or in macOS:_
/Users/username/Library/Application Support/QtTinySA  
  
To use the executables, the entire folder, e.g. QtTinySA, and its '_internal' sub-folder (if present) and the database are needed.
  
See the Rasperry Pi section of 'installation & dependencies' for appropriate info.
