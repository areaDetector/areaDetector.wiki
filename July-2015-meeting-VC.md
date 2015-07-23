Agenda/Minutes
--------------

Minutes are _in italics._

**Participants:**

* APS: Mark Rivers, Matthew Newville
* ORNL:
* DLS: Ronaldo Mercado, Alan Greer, Nick Rees, Ulrik Pedersen, Arvinder Palaha
* NSLS-II: Bruno Martins, Diego Omitto

**Previous actions**
* DLS to get permission to re-publish PCO DLLs or remove them from repo. **DONE:** Jon removed the DLLs.
* Ulrik to merge unittest framework into ADCore on the "unittest-framework" branch. **DONE**
* Ulrik and Mark to discuss V4 plugin further and announce a decision ASAP. **DONE:** We will continue with the NSLS-II solution from Bruno.


***

**NDAttribute reset on alloc** (DLS query)
* We need to reset or even delete all NDAttributes when alloc'ing a new (reused) NDArray from the array pool. The issue is that 'old' NDAttributes still hang on to the NDArray and get saved to file.
* Is this related to ADCore issue #95 ? https://github.com/areaDetector/ADCore/issues/95 

_Mark: this depends on a global flag which can be set so that NDAttributes can be cleared when allocated from the NDArrayPool. This is configured as a global ioc-shell variable. This is related to how we manage allocation of NDArrays and NDAttributes and how they are related - we are looking at re-designing this system either in areaDetector 3 or when switching to use V4 datatypes._

_Alan: In the DLS example we are *not* making a copy of the NDArray which is really required for adding NDAttributes._

_The proposed solution in issue #95 would solve this. The V4 NTNDArray may already support this functionality for attributes. We need to find some volunteer with time to look at replacing NDArrays with V4 NTNDArrays. Any volunteers? (silence)_

***

**Proposed changes to Pilatus Driver** (DLS: Giles Knap, Ronaldo Mercado)
* Support rapid step-scans without waiting for file transfer between detector server and PPU between each step of the scan. DLS has developed a solution which implements a "soft-trigger" PV where caput with callback returns already after the detector (camserver) acknowledge that the image has been acquired, rather than waiting for the file to be transferred from detector to PPU.

_**ACTION:** Giles Knap to issue a Pull Request with his new feature._

* Alternative solution for pushing the CBF header file from PPU to detector server. Currently the CBF header file is just put into camserver by filename (and path) - but at DLS the detector servers do not mount any shared storage.

_Ronaldo: this is requested by DLS beamline I02._

_The CBF template file is a fixed header file which gets embedded in each CBF output file._

_**ACTION:** DLS to develop this feature and issue a Pull Request._

* Supporting a couple of new camserver commands. Has anyone used/implemented these?
 * Some detectors have an ultra-high-gain mode.
 * Some of the later, fast Pilatus detectors also have an ROI mode (setroi command).
 * Issue with new camserver commands: it is not possible to query camserver to see whether a certain (new) command exist or not. Also certain commands (like setroi) is not bound to a specific version of camserver - but rather to a specific model of detector...

_For low energy there is a ultra-high-gain mode._
_To work around with the issue of not knowing whether the commands are available: startup script command to enable the particular feature._

_Mark asks: is there a corresponding 'get' command to the 'set'? - we are not sure._

_**ACTION:** Ronaldo to implement support for these new commands. Issue Pull request..._

***

**Proposed Workflow change for preparing a new release (DLS: Ulrik)**
* When starting work to do a new release we by convention hold back from merging new features into master  until the release is complete (basically from when Mark says 'stop'). This period can sometimes last for a long time as the release preparations often require input from several people and possibly weeding out a few bugs on the way too (mostly build issues I think).
* Proposal: start the release preparation on a branch, named by the release it's targeting (like "R2-3" or "release_2-3"). Then regular development work can continue on "master" without interfering with the release prep. When the release branch is good and ready, the release is made by tagging the HEAD of this branch. Finally the tagged release branch is merged back into master.

_Mark asks what about bug fixes applied to the release branch? The release branch can be regularly merged into master to keep master in synch. However, the master branch should *never* be merged into the release branch as it would get polluted with new features from master._

_**ACTION:** Mark to do his current outstanding commits for 2-3 and create a 2-3 release branch._

***

**Xspress3 Developments** (DLS: Nick Rees; APS: Matt Newville and Matthew Moore)
* A tech-talk thread on xspress3 is growing in complexity and Nick has requested to discuss this briefly in this meeting: http://www.aps.anl.gov/epics/tech-talk/2015/msg01262.php

_Matt Newville reports that he has an xspress3 server/ioc which was delivered with DLS-specific configurations (configure/RELEASE). Area Detector now has a concept of using configure/RELEASE.local for site-specific configurations - this file is not under version control in the main repositories (it's in .gitignore)._

_Nick and Mark: discussion on time-series waveforms, when and how often they get processed._

_**ACTION:** Arvinder to send a db which demonstrate the unexpected behaviour of asyn time series waveform processing when passive..._

_**ACTION:** Nick/Adam to update the DLS xspress3 repo to be more in line with usual ADCore configuration conventions._

_**ACTION:** Nick to move xspress3 repo somewhere more central: [dls-controls](https://github.com/dls-controls), [areaDetector](https://github.com/areaDetector) or [epics-modules](https://github.com/epics-modules). **WARNING**: this will break peoples git 'remotes' or forks as the URL to the repo will change._

***

**AOB**

_NSLS-II (Bruno) reports that they are working on the devloping areaDetector support for the Dectris Eiger. For the moment the detector only produce files, but don't do live streaming of data._

_Mark reports on 2-3: almost done. Tweaking builds so that there is more flexibility in external dependencies._


