From v0.8.0, clicking settings > preferences brings up the preferences dialogue box.
   
![Preferences_20240404_143501](https://github.com/g4ixt/QtTinySA/assets/76836635/f65dd04e-0881-4e73-9096-afe058554b52)
  
The 'Preset Bands and Markers' table can be amended, items set visible True/False, and rows can be deleted, added, imported and exported.  In-cell editing is possible for existing rows and the database is updated when the cell is exited - e.g. by Tab.
  
To 'delete' a row, a row is clicked in and the button pressed.  A single row can be deleted, or all rows deleted as selected by the filter.  Added rows are sorted in frequency order after entry.

Importing a QtTinySA 'CSV' export is possible, as is import of a 'CSV' file typically used for 'RF microphones' with columns ID, frequency, name and colour (ID is not imported).

The Signal Level reminder lines can be individually turned on and off.

The default detection threshold for the peak tracking markers can be set.
  
"Auto Points" preferences include choosing the number of points per Resolution Bandwidth (2 for lowest scan speed, 3 for best power accuracy) and limits can be set for the maximum and minimum number of points (that are set automatically).
  
If a mixer or LNB external to the TinySA is being used, populating the 'LO Frequency' box appropriately will make the spectrum display show the LNB input frequency instead of its output frequency (i.e. the IF that the TinySA is actually scanning).  Ticking 'True' for the 'LO above....' box is for cases where the LO is above the IF, e.g C-band.  When 'True' is checked, the normal spectrum display sweeps "backwards" and shows the correct frequencies, but the 3D spectrum is inverted on the frequency axis (which is not easy to fix).

![LNB_Mode_20240405_101426](https://github.com/g4ixt/QtTinySA/assets/76836635/92d96e9f-9ba8-4f37-a054-636e2492cfbd)
  
All preferences are stored in the database when the dialogue box is closed.  There is no 'undo changes'.  The database is located in a user configuration folder and the path to this is shown in Help > about.