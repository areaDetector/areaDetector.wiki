Agenda
------
* Previous actions:
 * Workflow documentation (Ulrik). Update with release/tagging instructions.
 * Ulrik to discuss with Tom Cobb how/when to create github repositories for ffmpegServer and aravisGigE driver.
 * Nick to put the presentations from the BNL meeting in Dec 2013 on the DLS webservers and post links in the areaDetector wiki.
* EPICS V4 report from recent areaDetector/V4 discussions at the Cosylab meeting (Dave, Marty)
* Marty to demo "pvaAsyn" (EPICS V4 meets asyn)
* git/github Workflow
 * Release and tagging discussion - in particular in relation to git submodules. Does it work?
* Next AD release 2-0 (Mark)
* Organising the next meeting.
* AOB

Minutes
-------
Present: Marty Kraimer, Arthur Glowacki, Matt Pearson, Nick Rees, David Hickin, Ulrik Pedersen

Workflow document for tagging releases has been updated: https://github.com/areaDetector/areaDetector/wiki/Tagging-and-release-procedures
Does this work for everyone? Mark in particular will need this to work for releasing 2-0.

The aravisGigE driver is now on github: https://github.com/areaDetector/aravisGigE
The ffmpegServer is still in a state of development - it will be put on github when it is a bit more stable. **ACTION**: Ulrik to upload ffmpegServer when the current rush of development has stabilised.

David reports from the recent EPICS V4 meeting: 
* Decision to make a new key-value type called NTAttribute.To support NDAttributes in areaDetector.
* Discussion on codecs: a string will describe the codec (if not empty).
* It is not possible to monitor the length of an array without getting the full array - so NTNDArray may need a separate 'size' field. http://epics-pvdata.sourceforge.net/alpha/normativeTypes/normativeTypesNDArray.html

Demonstration of pvaasyn by Marty. This allow adding a V4 record to control multiple parameters of an asyn driver (without modifying the driver). The V4 record also allow setting the value of multiple asyn parameters in a single atomic operation.

Mark was unable to participate this this meeting. He sent the following status report:
* Tim Mooney has produced autoconverted opi files for EDM, CSS boy, and caQtDM from all of the medm files in areaDetector.  These are in a subdirectory,  opi/edl/autoconvert, for example.  If there are manually tweaked files they will be in op/edl.
* Everything is ready for R2-0 tag except ADPointGrey.  I am having some problems with using their GigE cameras on Linux.  I'd like to get that resolved before R2-0, but if I can't get it resolved this week I'll tag and release everything else. **ACTION:** Mark to tag the release 2-0.

Next meeting is to be scheduled for Wednesday 23 April in the usual timeslot. **ACTION**: Ulrik to organise hangout event and send out agenda.

Matt asked about licensing in his recent added plugin NDAttributesPlugin. DLS agreed that it is OK to remove the license comment from the top of the source file. areaDetector should probably specify a global license...

