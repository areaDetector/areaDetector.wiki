Agenda
------
* Previous actions:
 * Ulrik to upload ffmpegServer when the current rush of development has stabilised.
 * Nick to put the presentations from the BNL meeting in Dec 2013 on the DLS webservers and post links in the areaDetector wiki.
 * Nick and Ulrik to merge all DLS changes together and issue a pull request.
* Design proposal to better support spectroscopic detectors (Xspress3, XMAP) (Nick)
* Overlay plugin changes (Matt)
* HDF5 XML layout feature branch merge status (Ulrik)
* Version 2-1 (ADCore)
 * Release schedule, new features and missing parts
* Organising a new face 2 face meeting or workshop
* Organising the next meeting.
* AOB

Minutes
-------
Present: Arthur, Mark, Marty, Matt, Ulrik

### Previous actions:
* Ulrik to upload ffmpegServer when the current rush of development has stabilised.
 - Done: https://github.com/areaDetector/ffmpegServer and https://github.com/areaDetector/ffmpegViewer 
* Nick to put the presentations from the BNL meeting in Dec 2013 on the DLS webservers and post links in the areaDetector wiki.
* Nick and Ulrik to merge all DLS changes together and issue a pull request.
 * To be done after HDF5 XML layout branch merge as Nicks new code was developed with the LazyOpen feature (although it does not specifically require it).
* Design proposal to better support spectroscopic detectors (Xspress3, XMAP) (Nick)
 * Nick couldn't make it to this meeting. Mark has ideas too and will contact Nick directly to discuss.
 * **ACTION:** Mark to contact Nick to discuss ideas and how to proceed.
* Overlay plugin changes (Matt)
 * Added a X/Y width parameter which works for the crosshair and rectangle. Fixes the problem of lines disappearing when only 1 pixel wide. 
 * Mark updated the ADL screens. **ACTION:** Mark to ask Tim to update the UI files.
 * Matt updated the docs to reflect his addition
 * Mark has previously added a feature to allow printing text on the image.
* HDF5 XML layout feature branch merge status (Ulrik)
 * Pull Request: [ HDF5 XML Layout Definition feature #24](https://github.com/areaDetector/ADCore/pull/24)
 * Arthur reports on his bug hunt. There is still one outstanding bug which causes heap corruption on Windows.
* Version 2-1 (ADCore)
 * Release schedule, new features and missing parts
 * Mark reports a Pull Request from another developer [ Requesting storage of an NDArray via Attribute #18](https://github.com/areaDetector/ADCore/pull/18) which may possibly be supported by an existing feature which allow defining filenames by specially named NDAttributes. **ACTION:** Mark to check out the NDAttribute file name feature to see if the Pull Request codes duplicates the feature.
 * We want HDF5 XML layout feature debugged before merging. This feature is required before making a 2-1 release.
 * **ACTION:** Mark to update release notes by comparing diffs between 2-0 and master.
 * **ACTION:** Tim to update the EDL, and CSS BOY screens from the medm screens.
 * For information: DLS is investing in CSS now - and may create some new OPI screens.
* Organising a new face 2 face meeting or workshop
 * We have a meeting room booked at Diamond from 27th to 31st October. This is the week, following the EPICS meeting in Saclay, Paris.
 * Discussion about the duration of a meeting - perhaps a 3 day meeting is enough to cover the topics.
 * **ACTION:** Ulrik to start drawing up an agenda and start advertising the event.
 * Mark requested that new design/development ideas be written down and sent out prior to the meeting in order to allow for some preparation for the discussions.
* Organising the next meeting.
 * **ACTION:** Ulrik to organise the next google hangout meeting in a months time (around August 27th)
* AOB
 * Matt propse to use the info tag in databases to autoload autosave request files instead of having static files in the sources. **ACTION:** Matt to email example.
 * Ulrik putting forward a DLS query: whether DLS ‘tags’ in templates can be pushed to ADCore? (autosave tags, gda tags, archive etc). Mark comment that separate DLS specific template files only need to contain the record name and the tag. Matt suggest using the info tags.
