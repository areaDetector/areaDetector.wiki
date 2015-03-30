
This concerns the discussion on how to implement an areaDetector plugin which 
allow publishing an EPICS V4 record with a stream of NDArrays. This has been an 
ongoing discussion for a while and is considered to be a viable option for the
short/mid term. 

In the longer term (possibly if/when EPICS V4 is adopted into
EPICS base) it is desirable to develop a more tightly integrated solution which
can replace the current use of passing (pointers to) NDArrays between drivers 
and plugins. This however, is a more invasive change and would require a fairly
extensive development (testing, etc).

For the plugin approach there are now two solutions which have to be considered:

* Dave Hickin has been working on one for a long time which has been demoed at various occasions.
 * The code has not yet been published, but a repo was prepared for it at our last meeting back in October: https://github.com/areaDetector/ADPvAccess
 * Dave mentions that he will upload his code to the ADPvAccess repo now.
* Bruno Martins (NSLS-II) has now also implemented a V4 plugin that transmits NDArrays via PVAccess.
 * He has issued [Pull Request #93](https://github.com/areaDetector/ADCore/pull/93) to have this merged into ADCore

Degree of integration
---------------------

The code base for the two solutions have been integrated with areaDetector in
different ways: Daves solution is a separate repository (a separate module) where
as Brunos is built into ADCore. The former is a good idea when developing a new
feature which is not likely to be immediately excepted into ADCore - or if it has
a set of exotic external requirements which we do not wish to make ADCore depend
on.

In the case of an EPICS V4 plugin there is an argument for (eventually) including
the plugin in ADCore as it is (or will be?) a set of core EPICS features.

Requirements
------------

The following list reflect the requirements from the areaDetector working group
as discussed on various occasions. We accept that in some cases they may not be
valid or technically feasible, but this may simply be due to our inexperience
in using the EPICS V4 libraries.

build system related and in aid of developers
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

An EPICS V4 plugin should:

* support building into ADCore.
* include suitable documentation in the areaDetector conventional form:
 * End-user documentation in HTML form.
 * Developer notes in README.md form (how to build/install/maintain external dependencies and what special build/link flags are used and why).
* adhere to the conventions of the areaDetector build system.
* limit external library dependencies to an absolute minimum.
* support optional (at build time) inclusion or exclusion of external dependencies.
 * Basically an on/off configuration switch in the build system (see for example graphics magick)
* support building the feature on all areaDetector target platforms
 * Linux 32/64, Darwin, Windows 32/64, VxWorks(?)
 * If this is not possible then the build-system must prevent attempts to build on non-supported platforms.

In terms of features
^^^^^^^^^^^^^^^^^^^^^

An EPICS V4 plugins should:

* use the appropriate normative type NTNDArray
 * convert incoming NDArrays to this type
 * ideally implemented in a de-coupled fashion so that other plugins could potentially be extended to convert to and use (and publish?) NTNDArrays
* transfer all NDArray data including the list of NTAttributes which are attached to NDArrays
* support detection of dropped frames (for example by using blocking transfer calls and using the areaDetector mechanism for measuring overflow of the plugin input queue)
* minimise copy of payload data (ideally zero-copy if at all possible)
* perform efficiently: ideally be able to saturate a 10gbps Ethernet link on a modern server (i.e. not CPU bound)
* include a "V4 ADDriver" which can act as a receiver or monitor of an NTNDArray V4 PV and convert it into a stream of NDArrays to be passed into an areaDetector chain of plugins

A nice-to-have but not (yet) required feature is for the transfer mechanism to support on-the-fly compression (as usual with external deps to be enabled/disabled at build time).