Agenda
------

**Participants:**

* APS: 
* ORNL:
* DLS: 
* NSLS-II: 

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

**Dectris Eiger**

Bruno reports that he has an Eiger areaDetector driver in https://github.com/brunoseivam/ADEiger - should we adopt this in areaDetector? Who else has an Eiger?

**V4 Integration**

Bruno has updated his v4-plugin branch and Pull Request [#138](https://github.com/areaDetector/ADCore/pull/138) has been opened to review and eventually merge this into master. It contains a list of features/requirements that we can just tick off as we review and find them to be complete.

Are anyone interested (and have some time) to look at implementing use of V4 NTNDArrays instead of NDArrays? (areaDetector 3 feature...)

**Removal of ADPvAccess?**

Dave Hickin has asked if we should remove the ADPvAccess repo as the V4 plugin/driver is now being built directly into ADCore. Any objections to removing this repo from the areaDetector github organisation (Dave will retain a copy/fork)?

**Proposed Standards for the Working Group**

We have had some discussions about proposing standards for contributing to the areaDetector code-base. New contributors often ask about workflows and coding standards - or issue Pull Requests with code that require some additional efforts to bring up to usual standards... 

Previously Mark has referred to the google C++ coding standard (as a guide) when asked. Should we document this practice on our wiki pages - including description of where we break from these rules?

We have also discussed adopting a more formal description of the organisation of the working group as it has turned out in the last year or so. There is a useful and relatively short (as standards go) document from the makers of zeromq which we could consider adopting: http://rfc.zeromq.org/spec:22 

