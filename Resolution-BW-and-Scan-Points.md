When the programme starts, it is set to manual Resolution Bandwidth (RBW) and automatic calculation of Points.  
The number of scan points is calculated using the formula below, with a maximum of 30,000 and minimum of 100:  

Points = (Frequency Span in kHz) / (RBW in kHz / X)
where X = Points/RBW value set in 'preferences'

![autoPoints](https://github.com/g4ixt/QtTinySA/assets/76836635/cb419223-4b36-421e-b741-03961cd94d00)

It's not possible to have auto scan points and auto RBW because the RBW is not known - it can't be retrieved from the TinySA. Once RBW is set to 'auto' using the drop-down box, the Scan Points should be set manually.  

Both RBW and Scan Points can be set manually.  

![autoRBW_20230908_170224](https://github.com/g4ixt/QtTinySA/assets/76836635/d6cc81cf-896f-445e-bf8d-f4ff39e5da83)
