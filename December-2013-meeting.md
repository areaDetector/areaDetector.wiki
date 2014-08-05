## Links to talks

http://controls.diamond.ac.uk/downloads/other/files/areaDetectorDecember2013/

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

Tickets transferred from areaDetector.github.io
-----------------------------------------------
These tickets were created as actions by Nick Rees. As we are closing down the gihub.io repository we dump the information here:

**Investigate possibility of using ZeroMQ underneath pvAccess**

This is not really an areaDetector issue, but an EPICS V4 project. We decided that the V4 team should take another look at ZeroMQ (March 2014?).

Assigning to Marty since he is a V4 person on the areaDetector project.

https://github.com/areaDetector/areaDetector.github.io/issues/8

**Clarification of areaDetector dependencies**

The goal for this issue is to develop a usable environment which has minimal EPICS dependencies. (March 2014). This will be used to:

* Develop basic unit tests for drivers.
* Allow the use of areaDetector drivers in non-EPICS environments.

Assigned to Ulrik, but may be moved to the PERCIVAL development team when they sign up.

https://github.com/areaDetector/areaDetector.github.io/issues/7

**ADDriver refactor**

Both Mark and Ulrik indicated a desire to refactor the ADDriver class at the meeting, and Jon Thompson at Diamond has some opinions on this, and there are lessons to be learned from the LIMA developments as well. We decided that this was the role of the areaDetector working group to decide this, so I have assigned the task to Ulrik in the first instance.

https://github.com/areaDetector/areaDetector.github.io/issues/6

**Development of Normative Type for NDArray**

For areaDetector development we use the NTImage that Dave Hickin demonstrated but it needs to be renamed from NTImage to NT NDArray to remove ambiguity. (Formally do this restructure by March 2014).

Later work includes:
* Extend NDArray and its associated Normative Type to have optional axis coordinate vectors as attributes. (Mark Rivers?) October 2014.
* Investigate archiving NT NDArrays (Nikolai) . (October 2014).
* Investigate Python binding to NT NDArray (Sinisa Veseli).

https://github.com/areaDetector/areaDetector.github.io/issues/5

**Network aware areaDetector data links**

This issues contains 3 sub-tasks:
* Dave to make his solution robust and release it as area detector plugins. (Targeted for March 2014)
* Integrate into current data link - search for asyn Port first, then do V4 search. (Targeted for October 2014).
 * areaDetector will now depend on pvAccess and pvData.
* Link enhancements (somewhat speculative at this stage) (Spring 2015).
 * Compression as a link property?
 * Investigate support multiple links into a plugin.

I have assigned the work to David Hickin, but Marty Kraimer is also interested in working on this. I have raised it in the github.io repository, but it could be moved to ADCore (or something else) when we decide the best way forward.


