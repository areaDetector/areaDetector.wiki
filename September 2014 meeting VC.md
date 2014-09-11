Agenda
------

**Previous actions**:
* Nick to put the presentations from the BNL meeting in Dec 2013 on the DLS webservers and post links in the areaDetector wiki.
* Nick and Ulrik to merge all DLS changes together and issue a pull request.
 * To be done after HDF5 XML layout branch merge as Nicks new code was developed with the LazyOpen feature
* Mark to contact Nick to discuss ideas on how to support spectroscopic detectors (XMAP, Xspress3) and how to proceed with developments.
* Mark to ask Tim to update the UI files. Tim to update the EDL, and CSS BOY screens from the medm screens.
* Mark to check out the NDAttribute file name feature to see if the Pull Request codes duplicates the feature in [Pull Request #18: Requesting storage of an NDArray via Attribute](https://github.com/areaDetector/ADCore/pull/18)
* Mark to update release notes by comparing diffs between 2-0 and master.
* Ulrik to start drawing up an agenda and start advertising the event.
* Matt to email example on how to use the info tag in databases to autoload autosave request files.

**New items**
* Organising Working Group Meeting at Diamond in October.
* AreaDetector release 2-1
* Update on [Pull Request #24: HDF5 XML Layout Definition feature](https://github.com/areaDetector/ADCore/pull/24)

Minutes
-------
Present: Mark, Marty, Ulrik, Matt and Tom Cobb

**Previous actions:**
* Nick to put the presentations from the BNL meeting in Dec 2013 on the DLS webservers and post links in the areaDetector wiki.
 * Done. This is now on the December 2013 meeting minutes, right at the top.
* Nick and Ulrik to merge all DLS changes together and issue a pull request.
 * To be done after HDF5 XML layout branch merge as Nicks new code was developed with the LazyOpen feature
 * Nothing new to report. Still need to be applied on top of the HDF5 xml layout branch. **ACTION:** Ulrik to discuss with Nick the schedule for when to do this work.
* Mark to contact Nick to discuss ideas on how to support spectroscopic detectors (XMAP, Xspress3) and how to proceed with developments.
 * No news to report. Mark will probably discuss this with Nick in October at one of the meetings.
* Mark to ask Tim to update the UI files. Tim to update the EDL, and CSS BOY screens from the medm screens.
 * Will wait until all release work is complete and do a one-time convert just before doing the release 2-1.
* Mark to check out the NDAttribute file name feature to see if the Pull Request codes duplicates the feature in [Pull Request #18: Requesting storage of an NDArray via Attribute](https://github.com/areaDetector/ADCore/pull/18)
 * Mark is having a discussion with the user who submitted the pull request. The feeling is that the same functionality can already be achieved with existing features.
* Mark to update release notes by comparing diffs between 2-0 and master.
 * All done except for the changes in the HDF5 XML branch (which has already individual release notes).
 * Agreed to merge the HDF5 XML branch into master now in order to be able to build the release 2-1. There is still one outstanding issue on this branch which Ulrik can create another bugfix branch to address.
* Ulrik to start drawing up an agenda and start advertising the event.
 * Advertising done on areaDetector and EPICS V4 mailing lists.
 * Marty mention that he will be joining the workshop.
 * Ulrik to send a link to accommodation information (done by time of writing up minutes).
* Matt to email example on how to use the info tag in databases to autoload autosave request files.
 * Done. Discussion on whether to roll this out to the entire areaDetector.
 * We don’t want to do any of this for release 2-1. Still need to decide whether or not to implement the use of info tag across areaDetector.

**aravisGigE camera driver**

Tom Cobb joined us to explain the changes to the aravisGigE camera driver and why he want to rewrite repo history. It doesn't seem to be a problem for anyone if we do this. Tom to email Arthur and Matt to explain the changes and ask if they mind to have the history re-written on this repository. Ulrik can do the merge and push back to github.

**Organising Working Group Meeting at Diamond in October:**

* Everyone please feel free to invite other areaDetector developers - forward them onto Ulrik.
* **ACTION**: Ulrik should have a draft agenda by start of next week (by 16th Sep)

**AreaDetector release 2-1**

* HDF5 XML merge to do (see pull request #24 on ADCore)
* Mark is working on the cygwin build - problem with static/dynamic build. Many changes in ASYN to fix this issue. So there will be a new ASYN 4-24 release before areaDetector 2-1.
* Update on Pull Request #24: HDF5 XML Layout Definition feature
* We agreed that we will merge Pull Request #24 into master as it is now. The remaining bug to be fixed in a new branch (only affects RGB color cameras with HDF5).
 * **ACTION:** Ulrik to do the merge into master ASAP

**AOB**

Ulrik to organise another google hangout for start of October to discuss anything related to release 2-1 and the upcoming Workshop.

