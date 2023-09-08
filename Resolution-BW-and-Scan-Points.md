When the programme starts, it is set to manual Resolution Bandwidth (RBW) and automatic calculation of Points.  
The number of scan points is calculated using the formula:  

Points = (Frequency Span in kHz) / (RBW in kHz / 2)  

![ScanPoints_20230908_170051](https://github.com/g4ixt/QtTinySA/assets/76836635/1a363664-ee08-4da6-b99f-cc4d4771fc85)

It's not possible to have auto scan points and auto RBW because the RBW is not known - it can't be retrieved from the TinySA.  
Once RBW is set to 'auto' using the drop-down box, the Scan Points can be set manually.  It is of course possible to have RBW set manuaklly and to also set the Scan Points manually.

![autoRBW_20230908_170224](https://github.com/g4ixt/QtTinySA/assets/76836635/d6cc81cf-896f-445e-bf8d-f4ff39e5da83)
