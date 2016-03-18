Agenda
------

Minutes and discussions are noted in _italics_

**Participants:**

* APS: Mark Rivers, Pete Jemian, Kevin Peterson, Mark Engbretson
* ORNL: Matt Pearson
* DLS: Ulrik Pedersen, Alan Greer, David Hickin
* NSLS-II: apologies: Bruno Martins can't make it but has sent a report.

**Previous Actions:**

* Bruno to transfer the ADEiger detector driver into the areaDetector organisation on github. Then we will review before adding it to the top-level areaDetector module.

> _Bruno reports:_ ADEiger is ready to be merged, in my opinion. Notable missing are screens for EDM and MEDM, since there is no demand for them at NSLS-II. Zachary Brown from CHESS has been using the driver and created an .adl file that he promised to polish and send me soon. Dectris just released a new firmware version with new features that my scientists certainly will want, so I believe I will soon release a new version of the driver. Therefore, should we merge what I got now or wait for the .adl and the new version? I am fine with either.

_Agreed to transfer the ADEiger repo into the areaDetector organization._

**ACTION:** _Ulrik to create suitable github permissions for Bruno to do the transfer ADEiger into the areaDetector organization._

_A discussion was had on who produces the client screens as not all sites have all CA GUI clients available: Mark: Prefer MEDM as the most common CA client. It is helpful if the original author puts a screenshot of his screens in the docs if MEDM/EDM is not available._


* Bruno to take a look and draft a proposal design on how to replace the storage part of NDArrays with NTNDArrays
 * _Ongoing_

> _Report from Bruno:_ I wrote a (very simple and incomplete) new NDArray (which I'll call NDArray2 now for simplicity) implementation so I could test some ideas. It has an underlying NTNDArray and an interface as close as possible to the current NDArray. I looked at how current code interact with NDArray and have some thoughts:
>
> * NT* structures are cumbersome to work with directly, so I think wrappers around them are also needed (like NDDimension2 and NDAttribute2).
>
> * Users of NDArray access its members directly, like pArray->pData. Maybe it is better to have methods, like getData(). This kind of change will cause a lot of breakage, though, but are necessary to avoid using NT* structures directly.
>
> * In the last case what exactly should be returned? The underlying NTNDArray or ITS underlying vector (which normally contains a vector allocated by new[] instead of malloc)? Same for, say, the dimensions array. Should it be a vector of NDDimension2?
>
> * Use of smart pointers like it is done in v4 code would be very beneficial to areaDetector. However, I am not sure if passing smart pointers as raw pointers in doCallbacksGenericPointer calls would defeat their purpose.
> 
> There are many other points/questions, but the fact is that I am very early in this study process. I believe a formal proposal would have to touch on some more general points, like replacing all direct accesses with methods (->pData) and how the NDArray pool should behave. I think this is an interesting thing to do, so I maintain my desire to do it, unless there is urgency in this enterprise. I wish I had more time in the past months.

_All: This is fairly complex to discuss in a video conference. We need a face 2 face meeting to develop this further and create a roadmap. A face2face could possibly be arranged in the autumn 2016 EPICS meeting (ORNL)._

_Many thanks to Bruno for the effort and the report. Please do continue to investigate this topic and develop a proposal which outlines the required work, choices for design and implications to existing drivers/plugins._ 

* Ulrik to remove ADPvAccess
 * _Done_
* Ulrik to post the ZeroMQ RFC "Collective Code Construction Contract" collaboration workflow document on the wiki and send emails around to ask for reviews/comments.
 * _Was posted on the areaDetector mailing list with no comments. Ulrik still to add this to the wiki. General agreement that it is a good idea to have the collaboration practice documented like this._

**EPICS V4 plugin**

[Pull Request areaDetector/ADCore#138](https://github.com/areaDetector/ADCore/pull/138) is still open with some unchecked points for review. In our last meeting we agreed to aim for the inclusion of this V4 code in ADCore release 2-5 (See AOB from meeting September 2015)

> _Bruno reports:_ Regarding the v4 plugin, as you surely know, Dave seems to have been using it and corrected a few bugs on my repo. Therefore those changes should be pulled into ADCore/v4-plugin before merging. As for the checklist, I believe all of the items can be ticked, except again for EDM and MEDM screens. It's been some time since I used the plugin since my focus has been getting the low level controls for the beamlines working. I will pull/rebase all my changes to be in sync with ADCore master and re-verify all the requirements in the checklist. Of course, it would be great if other people could also check if the requirements are met.

_Mark would like to get out 2-5 shortly because of the Time Series Plugin (next point on the agenda). If we work on the V4 Pull Request and check it through the next couple of weeks then we should be able to merge it before releasing 2-5. The default should be to not enable the build of the V4 driver/plugin - which is the case now._

_DLS reports that some testing has taken place: Performance on Windows with 10gbps is not as good as on Linux (Dave Hickin investigate). The plugin/driver is in use on a couple of DLS beamlines with relatively low data-rates (<80MB/s) and appears to work._

**Adding ADCSimDetector and new Time Series plugin**

Mark has created a couple of Pull Requests with these new features:

* [areaDetector/ADCore Added new time series plugin](https://github.com/areaDetector/ADCore/pull/148)
* [areaDetector/ADExample Add ADCSimDetector](https://github.com/areaDetector/ADExample/pull/4)

_Mark: this is done to support the QuadEM modules which are collecting time-series data. The previous software was in MCA: drvfastsweep. These new driver/plugins implements a similar functionality in areaDetector without a dependency on MCA._

_Mark: NDADCSimDetector is a simulation driver which generates time-series (multiple channels of 1D data) for testing the NDFFT and time series plugins._

_Question regarding the future of MCA: MCA and drvfastsweep are used for other devices and not going away._

**HDF5 SWMR feature**

The new HDF5 Single Writer Multiple Reader feature is about to be released with the HDF5 library version 1.10.0 on March 31. 
For the past several months Diamond has been adding the SWMR functionality to the areaDetector HDF5 file writer as well as designing and implementing the software to take advantage of this feature to start live processing, implement "snake" scans (bi-directional raster) etc. 

Pull Request [areaDetector/ADCore HDF5 SWMR](https://github.com/areaDetector/ADCore/pull/147) include the changes to make use of SWMR in a backwards compatible way (i.e. the plugin will still work with older versions of the HDF5 library without the new SWMR functions).

DLS would like this to be part of ADCore release 2-5 along with the V4 plugin.

_DLS report on the features of the modified HDF5 File Writer Plugin. These changes have been through significant testing at DLS and is used on 2 beamlines now. We would like more sites to test it as well._

_Mark: HDF5 Plugin is missing MEDM screens for the advanced features._

**ACTION:** _Alan Greer to add EDM screenshots to the HDF5 plugin docs._

_Discussion on what CA client GUI requirements to impose on contributions to drivers and plugins - not everyone has MEDM/EDM available. The minimum requirement: put a screenshot of the contributed client screen in the HTML documentation._

**Open Pull Requests**

Please note that you need to be logged into your github account in your browser session in order for this URL to work: [all areaDetector PRs](https://github.com/pulls?user=areaDetector)

**ACTION:** _Mark & Ulrik to review old Pull Requests - ones that haven't seen any changes for over a year can probably be closed with a polite notice to the original author_

**AOB**

* Github new permission scheme requires opt-in: Github has made a new and more flexible team/member/permission scheme for organizations. In order to allow individuals to transfer repos into areaDetector (for example Brunos ADEiger) we need to opt-in to this scheme. Existing members should retain their current permission levels. Can we go ahead and do this? https://github.com/blog/2020-improved-organization-permissions

_Working Group agreement to opt-in to the new github permission scheme._

**ACTION:** _Ulrik to opt-in the areaDetector github organization to the new github permission scheme and send out appropriate notifications to the mailing list before and after._



