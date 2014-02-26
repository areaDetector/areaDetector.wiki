Agenda
------
* Previous actions
* Next AD release 2-0 (Mark)
 * Releases of individual camera systems vs. full global release of everything?
* EPICS V4 NTNDArray type design. 
 * David prepared a document which has been up for discussion in the EPICS V4 working group and this working group. Status on this.
* Organising the next meeting.
* AOB


Minutes
-------
Minutes generated from the [Google Hangout Notes](https://docs.google.com/document/d/1D-T_Pnqv448qsbpmWd5iyJh3sIDEzKQmdK8weMWAfuc/edit?usp=sharing)

**Actions from previous meetings**
* ACTION: Ulrik to update workflow doc with release/tagging instructions.
 * Discussion on release branch vs master branch changes. The current model is based on the svn trunk idea where development move on the master branch and a release is just a tagged revision. We will continue with this model.
 * Ulrik propose to have a "contribute" branch where pull requests from other developers can be issued. To be documented in the workflow.
 * **Action:** still on Ulrik to continue workflow document.
 * Marty described the EPICS V4 working group workflow which involve release branches - but all developers add to the master branch (at the moment). Apparently the workflow model is under debate within the group.
* ACTION: Ulrik to remove areaDetector.io (github pages) repository - and move issue tickets to the areaDetector top-level repo.
 * Done. The issue tickets were copy'n pasted on to the areaDetector wiki page from the BNL/NSLS-II meeting in December 2013: https://github.com/areaDetector/areaDetector/wiki/December-2013-meeting
* ACTION: Nick to put the presentations from the BNL meeting in Dec 2013 on the DLS webservers and post links in the areaDetector wiki.
 * We don't think this has been done. Ulrik to prod Nick on this.
* ACTION: Ulrik to email Arthur a copy of the DLS Windows build tool-chain. Nick actually sent this information to Arthur during the meeting.
 * Done.
* ACTION: Mark to email his comments to Davids document to the areaDetector mailing list. To continue the discussion on the mailing list and possibly in the next meeting.
 * Done. Discussions continue on the V4 mailing list about internal design decisions about arrays of structs vs. stucts with arrays...

**Next AD release**
* Discussion regarding releases of individual camera systems vs. full global release of everything? Individual detector drivers will be released (tagged) and the top-level repo modified to point to the tagged drivers. Then a top-level release can be made.
* Mark has been working on converting all camera drivers to the new layout.  Only 2 left to do, ADADSC, ADURL.
* Mark has written a new Point grey firewire/usb3/gigE camera driver.
* Mark added new driver for PixiRad detector.
* Before a full release: documentation and release notes required for each detector where before it was one global document. Proposal: create a RELEASE_NOTES.md file in each driver repo - and link to that from the main areaDetector documentation. **Action:** Ulrik to create an example RELEASE_NOTES.md file. We do not want to move the existing release notes into this format as that would require splitting it into many pieces - we will start with a blank page for all drivers on github.
* Mark has added README.md files to each driver repo with brief descriptions and links to EPICS and areaDetector. Ulrik did the same for the firewireDCAM driver - and added build and usage instructions there.
* No real code changes planned before making a release. All are encouraged to build and test the current state of the repositories - feedback any comments and tweaks.
* **Action:** Ulrik to discuss with Tom Cobb how/when to create github repositories for ffmpegServer and aravisGigE driver.

**EPICS V4 NTNDArray type design**
* David reported on the NTNDArray type document and the EPICS V4 discussions on this topic. So far it mostly evolve around debates regarding the merits of arrays of structures vs. structures with arrays. David will prototype and see what works.
* EPICS V4 working group meeting in March at Cosylab. David will attend. One day is allocated for areaDetector and NTNDArray discussions.

**Next working group meeting**
* Next meeting scheduled in a month time: 25th of March at the usual time (15:00 London) and place: google hangout.
* **Action:** Ulrik to create the google hangout event, invite people and provide an agenda.

**AOB**
* Marty ask about VxWorsk/RTEMS support in areaDetector. Some drivers exist and have to continue to be supported.
* Question about the CSS/EDM screens. CSS done by Tim Mooney, EDM done by DLS  - neither are complete as we  don’t all use all detectors. Sites which develops screens for their own display-clients are encouraged to contribute these screens upstream.
* Discussion about changes to EDM screeens - these are hard to merge and will most likely have to be done by hand. 
* Mark propose that autoconverted MEDM-> EDM screens contain the word ‘auto’ in the filename.

