If a mixer or LNB external to the TinySA is being used, populating the 'LO Frequency' box in 'preferences' appropriately will make the spectrum display show the LNB input frequency instead of its output frequency (i.e. the IF that the TinySA is actually scanning).  The frequency boxes are highlighted in green to show that this is the case.  
  
![LNB_Mode_20240405_101426](https://github.com/g4ixt/QtTinySA/assets/76836635/4d240fb4-d8ec-43bf-8bbc-b091c5ba8e7c)
  
Ticking 'True' for the 'LO above....' box is for cases where the LO is above the IF, e.g C-band. When 'True' is checked, the normal spectrum display sweeps "backwards" and shows the correct frequencies, but the 3D spectrum is inverted on the frequency axis (which is not easy to fix).
  
![LNB_high_LO_20240405_101841](https://github.com/g4ixt/QtTinySA/assets/76836635/4984b266-89a3-4c77-9a30-16055a9de7d8)
