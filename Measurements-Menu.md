# Phase Noise
  
The [tinySA can measure phase noise](https://tinysa.org/wiki/pmwiki.php?n=TinySA4.PhaseNoise) at chosen frequency offsets from the reference carrier, using its markers.  QtTinySA uses its own markers and plots phase noise on a graph.
  
Set the carrier frequency roughly in the centre of the span and set Marker 1 to 'max' and level '1' and linked to trace 1.  Set the span to double the required offset, typically between 0.2MHz and 2MHz, and run the sweep.  Now open the Measurements > Phase Noise window and wait for the scan to complete.  On the Phase Noise window, press the 'Centre' button, which will put marker 1 (set on the carrier) in the centre of the scan.  Wait for one or more scans to complete.  If desired, trace averaging can be used.
  
Both upper and lower sidebands are shown, in different colours to distinguish them.  This is unusual for a Phase Noise plot but is so that 'spurs' can be more easily identified - both sidebands should be very similar and if a spike is present on one but not the other it is likely a spur.
  
The graph shows the Phase Noise plot of an 1152MHz crystal oscillator (an old design by G4DDK) and is most likely showing the phase noise of the tinySA itself, as the crystal oscillator's phase noise should be be lower than the tinySA.
  
<img width="797" height="631" alt="Phase_Noise_xtal_1152_200kHz" src="https://github.com/user-attachments/assets/2a537ea4-1a98-42f4-8cf1-197a3ca49f9e" />
    
# Signal Level Monitor
  
Up to four specific frequencies can be monitored over time to see how the level changes.  Turn on a 'normal' marker for each frequency to be monitored, run a scan and open the Measurements > Signal Level Monitor window.  The x-axis updates in real-time and the number of points can be set in the Settings > Preferences window.  At 100,000 points with a scan every 1s will give over 24h of monitoring.
Both axes can be zoomed or moved as desired.
  
![signal_level_monitor](https://github.com/user-attachments/assets/1e0d49ae-41ed-4ed3-ba98-20a6e4527801)
  
# Antenna Pattern

The antenna pattern menu is intended to plot a log(10) polar graph of the radiation pattern (receiving) of a directional antenna, typically mounted on a rotator.  The outer 'ring' is the 0dB reference and the concentric ring steps are 10dB with the centre being -40dB. There is a red ring at -3dB so that the 3dB beamwidth can be identified easily.  Up to four frequencies can be plotted, using the four markers.
  
Set the marker to a desired frequency.  Open the Measurements > Antenna Pattern window.  Set the Full rotation time in seconds to match the rotator and the expected signal level reference (0dB=) when the antenna is pointing directly at the source.  Rotation can be set to clockwise or anti-clockwise.
If 'beam up' is ticked, when the measurement has finished the whole pattern will be rotated so that the peak is upwards - this may not be perfectly aligned.
Start the scan running, then press 'Measure' at the same time as the rotator is started turning.  Fast scanning is needed and a strong signal.
  
It is also possible to plot the pattern manually by selecting 'man'.  The number of scans for each point can be set and whether the max, min or average of those scans is used.  You set the heading and make each measurement, using the 'measure' button then increase the heading until all desired directions have been plotted.
  
Bear in mind that professional antenna patterns are measured in carefully controlled conditions.  You can expect reflections from local clutter to give an imperfect pattern compared to modelling.  If a local source is used it should be several hundred wavelengths away.
  
<img width="603" height="628" alt="image" src="https://github.com/user-attachments/assets/02819d5a-3680-4ae2-96ef-e71e321f5ec9" />

The picture below shows a noise plot for four different frequencies using my pair of 23-ele Tonna antennas on 23cm.

<img width="330" height="312" alt="image" src="https://github.com/user-attachments/assets/429a1ad0-44b9-40e7-a794-b239566e9771" />
