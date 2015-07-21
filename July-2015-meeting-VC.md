Agenda
------

**Previous actions**
* DLS to get permission to re-publish PCO DLLs or remove them from repo. **DONE:** Jon removed the DLLs.
* Ulrik to merge unittest framework into ADCore on the "unittest-framework" branch. **DONE**
* Ulrik and Mark to discuss V4 plugin further and announce a decision ASAP. **DONE:** We will continue with the NSLS-II solution from Bruno.


**NDAttribute reset on alloc** (DLS query)
* We need to reset or even delete all NDAttributes when alloc'ing a new (reused) NDArray from the array pool. The issue is that 'old' NDAttributes still hang on to the NDArray and get saved to file.
* Is this related to ADCore issue #95 ? https://github.com/areaDetector/ADCore/issues/95 

**Proposed changes to Pilatus Driver** (DLS: Giles Knap, Ronaldo Mercado)
* Support rapid step-scans without waiting for file transfer between detector server and PPU between each step of the scan. DLS has developed a solution which implements a "soft-trigger" PV where caput with callback returns already after the detector (camserver) acknowledge that the image has been acquired, rather than waiting for the file to be transferred from detector to PPU.
* Alternative solution for pushing the CBF header file from PPU to detector server. Currently the CBF header file is just put into camserver by filename (and path) - but at DLS the detector servers do not mount any shared storage.
* Supporting a couple of new camserver commands. Has anyone used/implemented these?
 * Some detectors have an ultra-high-gain mode.
 * Some of the later, fast Pilatus detectors also have an ROI mode (setroi command).
 * Issue with new camserver commands: it is not possible to query camserver to see whether a certain (new) command exist or not. Also certain commands (like setroi) is not bound to a specific version of camserver - but rather to a specific model of detector rather than a specific version of camserver...

**Proposed Workflow change for preparing a new release (DLS: Ulrik)**
* When starting work to do a new release we by convention hold back from merging new features into master  until the release is complete (basically from when Mark says 'stop'). This period can sometimes last for a long time as the release preparations often require input from several people and possibly weeding out a few bugs on the way too (mostly build issues I think).
* Proposal: start the release preparation on a branch, named by the release it's targeting (like "R2-3" or "release_2-3"). Then regular development work can continue on "master" without interfering with the release prep. When the release branch is good and ready, the release is made by tagging the HEAD of this branch. Finally the tagged release branch is merged back into master.

**Xspress3 Developments** (DLS: Nick Rees; APS: Matt Newville and Matthew Moore)
* A tech-talk thread on xspress3 is growing in complexity and Nick has requested to discuss this briefly in this meeting: http://www.aps.anl.gov/epics/tech-talk/2015/msg01262.php


Minutes
-------
Participants:
* APS:
* ORNL:
* DLS:
* NSLS-II:

