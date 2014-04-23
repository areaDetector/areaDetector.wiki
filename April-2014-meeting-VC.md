Agenda
------
* Previous actions:
 * Ulrik to upload ffmpegServer when the current rush of development has stabilised.
 * Mark to tag the release 2-0.
 * Nick to put the presentations from the BNL meeting in Dec 2013 on the DLS webservers and post links in the areaDetector wiki.
* areaDetector 2-0 release
 * Any developer or user feedback on the new system
* New features and fixes after 2-0
 * We have a few fixes and features in branches that were waiting for the 2-0 release. How should we go about reviewing and possibly merging now?
* Organising the next meeting.
* AOB

Minutes
-------
Present: Arthur Glowacki, Matt Pearson, Jon Thompson, Ulrik Pedersen

This was a relatively short meeting. Not much to report just after the 2-0 release.

Reports on actions:
 * Mark did his action to release 2-0. No-one in the meeting had got around to test the new release.
 * Ulrik reported that ffmpegServer still under development. Will push it to github once it's released.

Mark reported by email that he was continuing work (fixes and tweaks) on various drivers. He is happy for us to start issuing pull requests for backwards compatible changes and asks that documentation is included in the pull requests:
> Agreed.  Please make sure that the release notes (ADCore/RELEASE.md) are updated for each change.  Also, please update the documentation (ADCore/documentation/areaDetectorDoc.html) for anything that needs to be documented.

Brief discussion on ADCore branches that we would like to merge:
 * dls_plugin_fixes: Ulrik plan to issue pull request shortly.
 * hdf_xml: not quite ready for master. Arthur and Ulrik to build and test.
 * Matt has been testing his recent change to the tiff file saving plugin.
 * Nick has made a change to the file saving base class which automatically renames a file once it has been written - this is useful when using rsync to transfer data files to central storage. **ACTION:** Nick to create a branch on github with his changes and issue a pull request.

Next meeting: **ACTION:** Ulrik to organise another VC meeting in about a months time.
