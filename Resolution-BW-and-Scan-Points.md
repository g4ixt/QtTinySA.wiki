The number of scan points is calculated using the formula below, with a maximum and minimum set in 'preferences':  

Points = (Frequency Span in kHz) / (RBW in kHz / X)
where X = Points/RBW value set in 'preferences'
  
Ticking the box sets the scan points automatically to suit the set RBW.
  
![Main_screen](https://github.com/user-attachments/assets/f22bd281-4e2e-41c4-95fb-5118b61968ff)
  
It's not possible to have auto scan points and auto RBW because the RBW is not known - it can't be retrieved from the TinySA. Once RBW is set to 'auto', the Scan Points should be set manually.  