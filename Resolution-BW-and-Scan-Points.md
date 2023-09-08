When the programme starts, it is set to manual Resolution Bandwidth (RBW) and automatic calculation of Points.  
The number of scan points is calculated using the formula:  

Points = (Frequency Span in kHz) / (RBW in kHz / 2)  

![ScanPoints_20230908_170051](https://github.com/g4ixt/QtTinySA/assets/76836635/1a363664-ee08-4da6-b99f-cc4d4771fc85)

It's not possible to have auto scan points and auto RBW because the RBW is not known - it can't be retrieved from the TinySA.  

