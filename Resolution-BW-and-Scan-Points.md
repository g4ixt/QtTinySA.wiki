The number of scan points is calculated using the formula below, with a maximum and minimum set in 'preferences':  

Points = (Frequency Span in kHz) / (RBW in kHz / X)
where X = Points/RBW value set in 'preferences'
  
![Markers_20240405_164218](https://github.com/g4ixt/QtTinySA/assets/76836635/7a4e1daa-33d1-4e54-9827-1a98a2a3bf66)
  
It's not possible to have auto scan points and auto RBW because the RBW is not known - it can't be retrieved from the TinySA. Once RBW is set to 'auto', the Scan Points should be set manually.  