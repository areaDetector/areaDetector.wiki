The workshop agenda: [[October 2014 Workshop Agenda]]

Presentations can be downloaded from here: http://controls.diamond.ac.uk/downloads/other/files/areaDetectorOctober2014/

## Tasks ##

* **(Dave Hickin)** make adpvaccess work on windows (this has to finish first before above two can start: resource requirement!)
* **(Tom Cobb)** put iocbuilder on github to allow others (NSLS-II/Michael Davidsaver) to investigate if it can be adopted elsewhere.
* Asyn Client without IOC
 * **(Mark Rivers)** to push his demo to github branch
 * Make proper destructors in asynManager. Note: that there was some discussion about whether this is even possible...
* Python Bindings
 * **(Tom Cobb / Adam Bark)** adPython should be put on github.
 * **(Ulrik Pedersen)** investigate feasibility of python bindings for "stand-alone" instantiation of AD drivers and plugins.
* **(Tom Cobb)** Propose a gStreamer areaDetector integration plugin
* File Writer Changes
 * **(Ulrik Pedersen)** Remove the file reader stubs from the class as no-one uses it and it is not the right place to implement readers.
 * **(Jon Thompson)** to demo how mix-in class can be designed into class hierarchy
 * **(DLS)** check DLS don't have any local  changes on pilatus driver
* PCO camera driver
 * **(Jon Thompson)** Publish the DLS implementation to github
* ADC drivers
 * **(Tom Cobb and Adam Bark)** propose (and prototype?) an ADC base class.
* **(Nick Rees, Mark Rivers)** Spectroscopic Detector Support
 * proposal for a design of spectroscopic detector support
 * spectroscopic base class 
 * (ROI) processing plugin
* **(Jon Thompson)** AreaDetector driver pattern
 * Add the locktaker functionality
 * Add the NDArrayRef functionality

## Roadmap ##
What to do for the upcoming releases

* **(ASYN release 4.25)** new function called callParamCallbackAll without any address argument should do the callback on all addresses, rather than just address 0 as callParamCallback does (Mark Rivers)
* **(ADCore release 2.2)** Put DLS tags in AD templates and issue pull request (Tom Cobb)
* **(ADCore release 2.2)** will use info fields in AD templates (who?)
* **(ADCore release 2.2)** Circular buffer / scope buffering plugin into ADcore, with its documentation and edm screens (Ulrik Pedersen)
* **(ADCore release 3)** change file writer to single mode (stream) but extending to cover all previous usecases, supported by the Capture and Single modes (Ulrik Pedersen)
* areaDetector and EPICS V4 (pvAccess & friends) (Dave Hickin, possibly with support from Michael Davidsaver):
 * **(ADCore release 4)** task: change the ad ndarray to conform to vv4 ndarray, implementing ntndarray
 * **(ADCore release 4)** 2nd stage task: prototype/implement code to see how replacing AD pointer queues with a v4 server/monitor. Let Dave prototype first version, to see how buffering/queueing works

## Decisions ##

**Release number syntax:** ADCore, drivers and plugins in individual repositories to maintain their individual release number scheme. AreaDetector as a package (the areaDetector repository) to have a release numbering syntax, based on date of release: **yyyy.mm.dd**

**Next meeting** There is a proposal to meet again at the spring 2015 EPICS meeting (April?) which is likely to also be attended by members of the V4 development teams.
