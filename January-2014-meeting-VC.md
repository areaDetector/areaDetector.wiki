Meeting held on Google Hangout on 29th of January 2014.

Present: Mark Rivers, Marty Kraimer, Dave Hickin, Nick Rees, Arthur Glowacki, Ulrik Pedersen.

Notes from the Hangout session: [Google Docs - Hangout notes](https://docs.google.com/document/d/1pwLdg7yi8GwYSfsGFT_jWpUH6qu56EH_1HdquZkRKwQ)

## Agenda:
* Development workflow using our new github repositories. Simon prepared the first draft document:https://docs.google.com/document/d/14b3ydAUG41N0rOVp7oQU3Fb-ACf0f8pqIa53ZWEtUaw/edit?usp=sharing (Simon)
* Documentation: How to generate the HTML docs for the areaDetector website (Mark and Marty)
* Documentation: Wikis and issue tracking on github (Ulrik)
* Build system in the new multiple repositories form.
* Next AD release 1-10 or 2-0 (Mark)
* EPICS V4 NTNDArray type design. David has prepared a document for discussion in the EPICS V4 working group and this working group. He will send it around.
* Organising the next meeting.
* AOB

## Minutes
Question on how to do releases. Ulrik Propose to use git tags to specify release numbers. **ACTION:** Ulrik to update workflow doc with release/tagging instructions.

Simons document has been read and the general idea of the workflows agreed, but can be expanded with specific instructions. **ACTION:** Ulrik to merge Simons workflow document in to the wiki pages.

Individual driver repositories are to be tagged with release numbers. Mark asks if we will ever get around to do the top-level areaDetector release with a full set of released drivers…

Discussion on RELEASE.local* files which are new to EPICS/areaDetector. The top-level repository contains a RELEASE file with all the distributed drivers - but it is not required to use the top-level repository as all drivers still build as individual support modules.

Mark sent an email with the details of the documentation that he and Marty has been working on. The generation of the docs happen during make  - but at the moment attempts to install the result into an external location which is where the APS areaDetector pages are served from. If this location does not exist, an error is printed.

Marty reports a broken link in the workflow document. Action: Ulrik to fix broken link when moving workflow doc to github wiki.

Mark to put a copy of the txt2html perl script in the documentation folder.

**ACTION:** Ulrik to remove areaDetector.io (github pages) repository - and move issue tickets to the areaDetector top-level repo.

**ACTION:** Nick to put the presentations from the BNL meeting in Dec 2013 on the DLS webservers and post links in the areaDetector wiki.

**ACTION:** Ulrik to email Arthur a copy of the DLS Windows build tool-chain. Nick actually sent this information to Arthur during the meeting.

Mark report trouble with building GraphicsMagic on both Windows and Linux platforms.

Mark report that he does not intend to do a 1-10 release from subversion after all. He is already using the ADCore github repositories for development and running a few things. A 2-0 release is more practical now. Mark is changing his distribution of pre-built tar files: instead of doing one tarfile per platform (win, linux) he now intend to do one per detector - with all relevant architecture pre-built inside.

David emailed a [document](http://epics-pvdata.sourceforge.net/alpha/normativeTypes/normativeTypesNDArray.html) describing the NTNDArray. Comments required from this working group. The EPICS V4 working has already started discussions. Marty, Mark and Ulrik read and reviewed Davids document.

David recap NTNDArray type design. 

Discussion on V4 timestamp type: Some cameras provide a timestamp (of various types) - and the IOC always have timestamps as well. Conclusion: do we need two timestamps? -of type epicstime? Yes, two timestamps of type epicstime. Other types (from cameras) will have to be forced into this type.

**ACTION:** Mark to email his comments to Davids document to the areaDetector mailing list. To continue the discussion on the mailing list and possibly in the next meeting.

Release 2-0 to be done from the current master branch.

Next meeting:  **25th Feb. 2014** - at the same time (15:00 London time). **ACTION:** Ulrik to schedule the Google+ Hangout event and send around an agenda.

AOB:  Nick propose a new feature in the NDPluginFile base class to allow automatically renaming a file after writing it. Nick to make the code changes in a branch or fork and changes can be reviewed then.

