Agenda
------
* Previous actions:
 * Ulrik to upload ffmpegServer when the current rush of development has stabilised.
 * Nick to put the presentations from the BNL meeting in Dec 2013 on the DLS webservers and post links in the areaDetector wiki.
 * Nick to create a branch on github with his changes (file saving and renaming) and issue a pull request.
* Use of https vs ssh access to git submodules
* Report on HDF5 file saving with XML layout. Merging in progress...
* Xspress3 and MCA support in areaDetector for spectroscopic devices.
* Standardising the use and meaning of acquireTime and acquirePeriod [ref. tech-talk thread](http://www.aps.anl.gov/epics/tech-talk/2014/msg00867.php) 
* Organising the next meeting.
* AOB


Minutes
-------
Present: Mark Rivers, Matt Pearson, Dave Hickin, Nick Rees, Ulrik Pedersen, Marty Kraimer


Reports on previous actions:
* *ACTION:* Ulrik to upload ffmpegServer when the current rush of development has stabilised.
 * Report: Development has stabilised. Must get on with the github upload...
* *ACTION:* Nick to put the presentations from the BNL meeting in Dec 2013 on the DLS webservers and post links in the areaDetector wiki.
 * Report: the presentations are online "somewhere". Nick to post a link to them.
* *ACTION:* Nick to create a branch on github with his changes (file saving and renaming) and issue a pull request.
 * Report: Nick and Ulrik to merge all DLS changes together and issue a pull request.

Agreement to switch submodules from using ssh to https. Will make it easier for automatic builds like Jenkins to access the sources.

Nick summarized his changes to the file saving base class which allows creating a file with a .tmp (or similar) postfix - and then renames the file to the desired final name when writing is complete.
Also there is a feature to create a parent directory if it does not exist already. Discussion on when the ‘directory exist’ PV will change.

HDF5 XML layout report: master merged into hdf xml branch to pick up the latest changes from master and prepare for a Pull Request. Have pushed the merge up to [github on the hdf5_xml branch](https://github.com/areaDetector/ADCore/tree/hdf5_xml) so everyone can see and test. Testing in progress. Documentation to be done (Ulrik, Arthur?) and finally Pull Request issued.

Mark asked about the backwards compatibility of the NDFileHDF5 plugin - care has been taken to ensure exactly that. The ability to load an XML definition is an additional feature.

Discussion on spectroscopic detectors like xmap and xspress3 and their use of MCA records. Nick is requesting a discussion of software architecture on how to use the MCA record or similar functionality in areaDetector drivers or plugins. 
Proposal to design an “asynNDMCAdriver” which inherits from asynNDArrayDriver and implement MCA record support for spectroscopic detectors - or possibly implement the MCA record functionality in terms of datahandling (ROI etc) in a plugin. ACTION: Nick to draw up a more detailed design proposal.

Discussion regarding the acquireTime, acquirePeriod and triggerMode as per the recent tech-talk thread on this topic. The idea is to have additional triggerModes (addition to Internal/External) like "Free Run" - which will then ignore the acquirePeriod parameter. This is mostly a question of documenting and updating the example simDetector in order to get driver developers to adhere to the convention.

AOB: Nick asks about a schedule and features of the 2-1 release (ADCore), and in longer term vision and plans for next face-to-face meeting. There are no current plans, but we need to start thinking about organising another meeting in order to move areaDetector development forwards and follow up on the grand ideas from the [[December 2013 meeting]] at BNL/NSLS-II.

Discussion about version numbers of drivers, prebuilt distributions and ADCore. Whether or not to follow ADCore first release numbers. No obvious conclusion reached - it will quickly become difficult to let drivers follow the ADCore release numbers. However, the problem is how to version pre-built distributions which includes one driver and ADCore. Mark (and maybe Nicholas Swartz?) distribute prebuilt packages; DLS don’t use this method of distribution.

