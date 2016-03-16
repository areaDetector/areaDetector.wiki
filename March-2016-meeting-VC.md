Agenda
------

Minutes and discussions are noted in _italics_

**Participants:**
* APS: 
* ORNL: 
* DLS: 
* NSLS-II: 

**Previous Actions:**

* Bruno to transfer the ADEiger detector driver into the areaDetector organisation on github. Then we will review before adding it to the top-level areaDetector module.
* Bruno to take a look and draft a proposal design on how to replace the storage part of NDArrays with NTNDArrays
* Ulrik to remove ADPvAccess
 * _Done_
* Ulrik to post the ZeroMQ RFC "Collective Code Construction Contract" collaboration workflow document on the wiki and send emails around to ask for reviews/comments.

** EPICS V4 plugin**

[Pull Request areaDetector/ADCore#138](https://github.com/areaDetector/ADCore/pull/138) is still open with some unchecked points for review. In our last meeting we agreed to aim for the inclusion of this V4 code in ADCore release 2-5 (See AOB from meeting September 2015)

** Adding ADCSimDetector and new Time Series plugin **

Mark has created a couple of Pull Requests with these new features:

* [areaDetector/ADCore Added new time series plugin](https://github.com/areaDetector/ADCore/pull/148)
* [areaDetector/ADExample Add ADCSimDetector](https://github.com/areaDetector/ADExample/pull/4)

** HDF5 SWMR feature **

The new HDF5 Single Writer Multiple Reader feature is about to be released with the HDF5 library version 1.10.0 on March 31. 
For the past several months Diamond has been adding the SWMR functionality to the areaDetector HDF5 file writer as well as designing and implementing the software to take advantage of this feature to start live processing, implement "snake" scans (bi-directional raster) etc. 

Pull Request [areaDetector/ADCore HDF5 SWMR](https://github.com/areaDetector/ADCore/pull/147) include the changes to make use of SWMR in a backwards compatible way (i.e. the plugin will still work with older versions of the HDF5 library without the new SWMR functions).

DLS would like this to be part of ADCore release 2-5 along with the V4 plugin.

** Open Pull Requests **

[all areaDetector PRs](ttps://github.com/pulls?user=areaDetector)

** AOB **


