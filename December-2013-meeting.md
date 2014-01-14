## Decisions
* Form areaDetector working group
  * Regular meetings:
    * Monthly Google hangout
    * Next face to face meeting proposed 12-14 March 2014 at CosyLab.
  * WG Comprises: 
    * APS: Mark Rivers
    * DLS: David Hickin, Ulrik Pedersen (Admin Chair), Jon Thompson
    * NSLS-2: Daron Chabot (Observer), Yong Hu, Marty Kraimer
    * SNS : Matt Pearson (Observer)
  * Email list to be set up hosted by EPICS V4 on Source Forge (Dave Hickin)
  * Upload talks to web
* Move code to external repository (Mark Rivers with help from NSLS-2)
  * git/github was favorite.
  * Move done at meeting and included restructure to separate binaries from code and drivers from core  (Mark’s definition of areaDetector V2).
  * Define workflow for developing areaDetector (Simon Ebner to do first draft by Jan 2014)
  * Release as 2.0 with no functional code changes (Mark Rivers - January 2014)
* NDArrayPool refactor (NSLS-2 with help from Mark Rivers)
  * Smarter pointers.
    * Targeted for v2.1  June 1 2014. 
  * Use/integrate with V4 buffer management.
    * Targeted for October  2014.
* Network aware data links (Diamond and Marty Kraimer)
  * Dave’s to make his solution robust and release it as area detector plugins.
    * Targeted for March 2014
  * Integrate into current data link - search for asyn Port first, then do V4 search.
    * Targeted for October 2014.
    * areaDetector will now depend on pvAccess and pvData.
  * Link enhancements (somewhat speculative at this stage) (Spring 2015).
    * Compression as a link property?
    * Investigate support multiple links into a plugin.
* Normative Type (EPICS V4 team).
  * For areaDetector development we use the NTImage that Dave Hickin demonstrated but rename it to NT NDArray and remove NTImage.
    * Formally do this restructure by March 2014
  * Extend NDArray and its associated Normative Type to have optional axis coordinate vectors as attributes. (Mark Rivers?) 
    * October 2014.
  * Connect NT NDArray to vTypes (i.e. vImage) in pvManager. (October 2014).
  * Investigate archiving NT NDArrays (Nikolai) . (October 2014).
  * Investigate Python binding to NT NDArray (Sinisa Veseli).
* ADDriver refactor. (areaDetector working group).
  * Define additional driver helper classes
* pvAccess
  * V4 team to take another look at ZeroMQ (March 2014?).
* Clarification of areaDetector dependencies (Diamond).
  * Develop a usable environment which has minimal EPICS dependencies.
    * March 2014
  * Develop basic unit tests for drivers.
