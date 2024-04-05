From v0.8.0, clicking settings > preferences brings up the preferences dialogue box.  The screenshot below shows v0.10.0 onwards.
   
![Preferences_20240404_143501](https://github.com/g4ixt/QtTinySA/assets/76836635/f65dd04e-0881-4e73-9096-afe058554b52)
  
The 'Preset Bands and Markers' table can be amended, items set visible True/False, and rows can be deleted, added, imported and exported.  In-cell editing is possible for existing rows and the database is updated when the cell is exited - e.g. by Tab.
  
To 'delete' a row, a cell or row is clicked in and the button pressed.  Only one row can be deleted at a time.  Added rows are sorted in frequency order after entry.

Importing a QtTinySA 'CSV' export is possible, as is import of a 'CSV' file typically used for 'RF microphones' with columns ID, frequency, name and colour (ID is not imported).

The Signal Level reminder lines can be individually turned on and off.

The default detection threshold for the peak tracking markers can be set.
  
"Auto Points" preferences include choosing the number of points per Resolution Bandwidth (2 for lowest scan speed, 3 for best power accuracy) and limits can be set for the maximum and minimum number of points (that are set automatically).
  
Future feature:  The boxes for LO Offset do nothing at present.
  
All preferences are stored in the database when the dialogue box is closed.  There is no 'undo changes'.  The database is located in a user configuration folder and the path to this is shown in Help > about.