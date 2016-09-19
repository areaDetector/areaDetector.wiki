## Participants:

Matt Pearson  
Mark Rivers  
Andrew Johnson  
Bruno Martins  
Dehong Zhang  
Bruce Hill  
Bob Dalesio  
Michael Davidsaver  
Teddy Rendahl

## Agenda and Notes:

* Mark Rivers - Update and future plans  
** Changes to file saving in ADCore 3.0.

* Matt Pearson - ADnED Update  
** New plugins: ADnEDMask and ADnEDNormalization. Leave in ADnED or move into ADCore?  
** ADMask might be useful for removing noisy pixels.  

* Andrew Johnson - pvData processing in areaDetector.  
** Sinisa presented details on using pvData in areaDetector. He proposed minor changes to ADCore (completely backwards compatible) to allow extending NDArray for custom data types. We thought it sounded fine and should be a pull request to ADCore.

* Bruno Martins - Integrating NTNDArray  
** Agreed that changing to NTNDArray inside ADCore would be very useful (perhaps ADCore 4.0).

* Dehong Zhang - Frame Grabber / EVR. PgpCardG3 CameraLink Frame Grabber driver.  
** Should be straightforward to convert the current software to areaDetector driver. Timestamping is done in the hardware on custom frame grabber card.

* Bruce Hill - ADEdtPvd / ADStream

* Michael Davidsaver - Demo of a new NDWarp plugin for undistort and image viewed at an angle.  
** Agreed it can be merged into ADCore.

* Teddy Rendahl - PYDM: Python Alternative to EDM. Demo of an areaDetector video client.