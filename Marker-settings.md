![image](https://github.com/g4ixt/QtTinySA/assets/76836635/c0e0599e-d31c-469d-b293-0555e1d88eef)

The markers are green vertical lines.  When the scan is running, they show their set frequency and the associated signal level in dBm.
each marker is associated with a trace (see 'Trace settings').

Marker 1 is the reference but the other three can be set to 'delta', i.e. to a fixed frequency offset from Marker 1.  The offset 'delta' is set by clicking on each marker and dragging it.  When some delta markers are set, Marker 1 switches to a solid green line when it is dragged to a different frequency.

Markers cannot be dragged outside the sweep frequency range.  'Delta' markers will stop at the start or stop frequency if Marker 1 is dragged too far, but the offset is maintained when Marker 1 is moved back.

The markers can also be set to 'peak', in which case they will seek the peak associated with the marker's trace - the first four highest signals will be used.  The peak markers will not track signals below the 'M Pk Threshold' setting.

The small '<' button next to M1 will move all enabled markers to the sweep start frequency.  The '^' button moves them to the sweep centre frequency.  Markers remain on their set frequency when disabled, so (referring to the screenshot) if M2 only is needed on the centre frequency it would be necessary to turn off M1 before pressing the '^' button and turn it on again afterwards.