Agenda/Minutes
---------------

Minutes and discussions are noted in _italics_

**Participants:**

* APS: Mark Rivers
* ORNL: Matt Pearson
* DLS: Ulrik Pedersen, Alan Greer
* NSLS-II: Bruno Martins

**Previous Actions:**

* Proposed changes to Pilatus Driver:
 * DLS (Ronaldo Mercado) to issue Pull Requests with the new features.
 * _**Done:** see ADPilatus PR #3, #4, #5_
* Mark to do his current outstanding commits for 2-3 and create a 2-3 release branch
 * _**Done:** since then there has also been a release 2-4_
* Xspress3 Developments:
 * Arvinder to send a db which demonstrate the unexpected behaviour of asyn time series waveform processing when passive...
 * _**Done:** this was discussed and resolved..._
 * Nick Rees to move xspress3 repo somewhere more central: dls-controls, areaDetector or epics-modules.
 * _**Done:** now transferred to epics-modules/xspress3 and it did not break peoples forks._

**Release 2-4**

The 2-4 release of ADCore is out and has split the simDetector and example IOCs off into the new ADExample repository.

_There were some debates about where to put the common makefiles and example XML files. They were moved back into ADCore and users are happy with the state now._

_Mark has worked with Andrew Johnson on the Jenkins CI build system for allowing building detectors which don't require 3rd party drivers installed._

_Ulrik has also looked at CI for windows using appveyor as a free 3rd party CI service. Unfortunately it was not possible to make the build work on any of the available combinations of MSVC tools._

**Dectris Eiger**

Bruno reports that he has an Eiger areaDetector driver in https://github.com/brunoseivam/ADEiger - should we adopt this in areaDetector? Who else has an Eiger?

_BNL has at least 5 Eigers and PSI has at least one - all of which use Brunos driver_

_**ACTION:** Bruno to transfer the ADEiger detector driver into the areaDetector organisation on github. Then we will review before adding it to the top-level areaDetector module._

**V4 Integration**

Bruno has updated his v4-plugin branch and Pull Request [#138](https://github.com/areaDetector/ADCore/pull/138) has been opened to review and eventually merge this into master. It contains a list of features/requirements that we can just tick off as we review and find them to be complete.

_Everyone, please take a look and review the code, build system and docs in PR #138. Tick the boxes please..._

Are anyone interested (and have some time) to look at implementing use of V4 NTNDArrays instead of NDArrays? (areaDetector 3 feature...)

_Bruno has already taken a look at it - ask whether we should extend the existing NDArray type with NTNDArray instead of replacing the NDArrays._

_**ACTION:** Bruno to take a look and draft a proposal design on how to replace the storage part of NDArrays with NTNDArrays_

_Matt reports that he would like to replace the use of the stdArray plugin with the V4 plugin - but is currently missing a CSS widget to display the V4 PV images. Bruno mention that he uses a CSS widget to display V4 Image PVs and their attributes._

_Mark mentions that he would like to see a V4 ImageJ plugin as well - we have no volunteers yet._

**Removal of ADPvAccess?**

Dave Hickin has asked if we should remove the ADPvAccess repo as the V4 plugin/driver is now being built directly into ADCore. Any objections to removing this repo from the areaDetector github organisation (Dave will retain a copy/fork)?

_No objections. **ACTION:** Ulrik to remove ADPvAccess_

**Proposed Standards for the Working Group**

We have had some discussions about proposing standards for contributing to the areaDetector code-base. New contributors often ask about workflows and coding standards - or issue Pull Requests with code that require some additional efforts to bring up to usual standards... 

Previously Mark has referred to the google C++ coding standard (as a guide) when asked. Should we document this practice on our wiki pages - including description of where we break from these rules?

We have also discussed adopting a more formal description of the organisation of the working group as it has turned out in the last year or so. There is a useful and relatively short (as standards go) document from the makers of zeromq which we could consider adopting: http://rfc.zeromq.org/spec:22 

_Discussion around this topic, and no objections. Current workflow practice is not to change. **ACTION:** Ulrik to post these standard documents on the wiki and send emails around to ask for reviews/comments._

_Mark mention that we should also incorporate the existing notes on how to add a new detector to the top-level module._

**AOB**

_The 2-5 release: lets do that after the V4-plugin has been merged in._

_DLS (mostly Alan) has been working on enabling SWMR support on the HDF5 file writer. The development work is complete but needs further testing which is scheduled on DLS beamlines in the next couple of months._
