The 3D spectrum uses the OpenGL surface plot feature of PyQtGraph to show how the spectrum changes over time.  It is disabled by default, so as not to overload low performance computers although it works fine at default settings on, for example, a Lenovo Ideapad 110s that has the N3060 CPU and 2GB RAM.

After making the desired sweep settings on the 'Analyser' tab, go to the '3D Spectrum' tab.  Leave the shader settings as default, tick 'Enable 3D' and press Run

![image](https://github.com/g4ixt/QtTinySA/assets/76836635/e52c6987-195c-4a83-bce9-70a19276ab64)

PyQtGraph does not provide any options for the 3D graph, but it can be zoomed, panned and rotated using the mouse and scroll buttons.

![image](https://github.com/g4ixt/QtTinySA/assets/76836635/267e6733-4423-450e-8609-bbc8f1378f41)

![image](https://github.com/g4ixt/QtTinySA/assets/76836635/a1487489-0629-4857-acc0-57d706869ccc)

![image](https://github.com/g4ixt/QtTinySA/assets/76836635/0077d31f-0e6d-4bfe-adf7-5853a286ae24)

It is best to close and re-open the programme after enabling and running the 3D graph, or it might cause problems.  Sometimes panning/zooming can cause the application to hang.

Example: The 30MHz calibration signal measured at 1kHz resolution bandwidth and 100kHz span  
![image](https://github.com/g4ixt/QtTinySA/assets/76836635/cb161bf5-0c74-458d-820b-dc936f66ad36)
