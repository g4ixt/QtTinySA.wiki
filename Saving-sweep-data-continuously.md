The sweep data can be saved continuously to CSV files whilst a scan is running.  This is enabled in the 'preferences' screen and defaults to 'off' when the programme is closed, i.e. it must be enabled each time the programme is opened.
  
When the 'run' button is pressed with this enabled, the waterfall/3D memory array fills up with sweep readings until it is full (set by the spinbox at the bottom left of the main screen).  A separate thread launches (which is logged in the terminal) and saves a CSV file into the folder where QtTinySA is running, named with date and time when the array was full, and the set RBW in the format:YYYY-MM-DD-HHMMSS_RBWxxx.csv
  
![Save_sweep](https://github.com/user-attachments/assets/be8cdbde-d427-4f92-929b-678424df11ca)
  
Although for the waterfall and 3D display the array is 'rolling', the programme waits for another block of sweeps to complete and then saves another file, and so on until 'Stop' is pressed.  It starts again if 'Run' is pressed.  When 'Stop' is pressed the incomplete block is lost.
  
The CSV file is transposed.  Each column is a sweep and the rows are the readings for that sweep.  This is because there can be up to 30,000 readings but only up to 200 sweeps and it's generally easier to use many rows in a spreadsheet or database rather than many columns.
   
![Save_sweep_CSV](https://github.com/user-attachments/assets/edc99848-fa9f-44f0-b44f-7304749fcd05)
  
The first row of the spreadsheet records the date/time it was saved, start and stop frequency in Hz, frequency step Hz, number of points and the Resolution Bandwidth used.  There is a reminder that columns are sweeps.